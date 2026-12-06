# ADR 0022 — Implantação contínua num LXC do Proxmox

## Status
Accepted. Atualizado em 2026-12: o deploy saiu do `infra-ansible` para o `esusdata-infra`
(ver "Atualização 2026-12" no fim).

## Contexto

Até aqui o esusdata só produzia artefatos: o workflow `package` gera o `.deb` e o `.msi` e cria uma
release **draft** com o `SHA256SUMS` assinado (ADR 0021), que é publicada à mão. Nenhuma instância
rodava a partir dessas releases. O ADR 0003 deixou em aberto o caminho de rede de produção até o PEC
("rede dedicada, VPN institucional, ou solução equivalente").

A infraestrutura do município já é operada pelo `infra-ansible` (roles e o runner self-hosted
`ansible-prod` no controller) e pelo `infra-ansible-inventory` (inventário e ansible-vault). Esses
repositórios concentram o acesso à Proxmox, ao edge proxy e aos segredos. O esusdata é público e
não guarda credencial nenhuma dessa infraestrutura.

## Decisão

- **Onde roda:** no CT 170 (`esusdata-lxc`, `pve-01`, `192.168.1.145`). É um LXC não privilegiado
  dedicado, clonado do template aprovado `9400` (Debian 13), onde o `.deb` roda com a unit systemd
  endurecida do ADR 0014.
- **O que dispara:** a publicação de uma release final `vX.Y.Z`. O workflow `Deploy esusdata` do
  `infra-ansible` roda no runner `ansible-prod` a cada 15 minutos (e sob `workflow_dispatch`). Ele
  consulta a API pública do GitHub e, se a última release publicada ainda não estiver implantada,
  chama o wrapper root `esusdata-deploy`. A entrega é *pull*: nenhum token do `infra-ansible` fica
  no esusdata, e drafts e pré-releases nunca são implantados.
- **Como instala:** a role `esusdata_service` baixa `SHA256SUMS` e `SHA256SUMS.sig` e verifica a
  assinatura com `ssh-keygen -Y verify`, contra a chave `release@observatorio-aps` fixada no
  `infra-ansible`, nunca contra um arquivo baixado com a release (§1.12.8). Só então pega o checksum
  do `.deb` no manifesto verificado, baixa o pacote preso a esse checksum e instala. Depois espera
  `GET /api/v1/ready`; se falhar, reinstala a release anterior, mantida em cache, e falha o
  deploy.
- **Configuração:** o `/etc/observatorio-aps/application.yml` é gerado pela role, já que o
  `postinst` nunca o sobrescreve:
  - `server.address: 0.0.0.0` na porta 8080;
  - `observatorio.web.allowed-hosts` com `pe.esusdata.com` e `127.0.0.1:8080`;
  - `allowed-origins` com `https://pe.esusdata.com`;
  - `server.forward-headers-strategy: native`, confiando em `X-Forwarded-For`/`-Proto` só a
    partir do edge `192.168.1.139`. Com isso o cookie de sessão sai com `Secure` atrás do TLS, e
    o throttling de login vê o IP do cliente, não o do proxy.
- **Exposição:** `https://pe.esusdata.com` no nginx do edge, com certificado Let's Encrypt
  (role `esusdata_edge_route`). A porta 8080 do LXC só aceita o edge e o loopback (nftables). Na
  frente do app não há SSO: quem protege a interface é a autenticação do próprio app (ADR 0008).
- **Fonte:** o PEC de produção é lido direto pela LAN em `192.168.1.253:5433`
  (`observatorio.source.allowed-destinations`), com a credencial `esus_leitura` (ADR 0002), **sempre
  por TLS com validação de certificado** (Tech Spec §1.12.6). O `pec.env` (`esus_leitura=<senha>`)
  vem do ansible-vault do inventário e é gravado como `observatorio:observatorio 0600`. Isso fecha,
  para esta implantação, a pendência de rede do ADR 0003:
  - `observatorio.source.tls-root-cert` aponta para o PEM da CA que emitiu o certificado do
    servidor. O Java repassa o caminho no envelope (`tls_root_cert`) de `acquire` e de
    `diagnose`.
  - O execplane abre a sessão com rustls (backend `ring`, sem OpenSSL) e `sslmode=require`. Só
    aceita uma cadeia até essa raiz para o endereço exato do envelope (SAN de IP). O sinal de
    cancelamento usa o mesmo conector. Um arquivo de raiz ilegível ou vazio é erro `08001`, nunca
    queda para texto claro.
  - O app não sobe se a allowlist tiver algum endereço fora do loopback sem `tls-root-cert`. Texto
    claro continua possível só pelo loopback, com o túnel do ADR 0003.
  - `ExecPlaneTlsLiveTest` prova isso contra um PostgreSQL 9.6.13 (a versão do PEC) que só aceita
    `hostssl`: a sessão verificada conecta, um certificado de outra CA é recusado e texto claro
    não conecta.

## Consequências

- **Latência:** uma release publicada chega à produção em até ~15 minutos, sem passo manual. Para
  implantar uma tag específica (inclusive voltar a uma anterior), dispare `Deploy esusdata` com
  `tag=vX.Y.Z`. Uma release que falhou não é tentada de novo pelo agendamento, só por disparo
  explícito.
- **Pré-requisito no PEC** (feito em 2026-09-28, ver
  [discovery](../discovery/2026-09-28-pec-5528-tls.md)): o PostgreSQL do PEC (`192.168.1.253`,
  Windows, 9.6.13) escutava só em `localhost:5433` e não tinha TLS. Sem a mudança abaixo, o app sobe
  e responde `/ready`, mas o diagnóstico da fonte falha com `08001`.
  - Instalar `server.crt`, com SAN `IP:192.168.1.253` e emitido pela CA cujo certificado vai em
    `tls-root-cert`, e `server.key` no diretório de dados.
  - Configurar `ssl = on` e `listen_addresses` incluindo `192.168.1.253`.
  - Acrescentar ao `pg_hba.conf` uma linha `hostssl esus esus_leitura 192.168.1.145/32 md5`.
  - Abrir o firewall do Windows na 5433 só para `192.168.1.145`.
  - Reiniciar o serviço do PostgreSQL. É uma parada do PEC em produção, feita em janela
    combinada.
- **Risco aceito:** o `EnvFileSecretResolver` se descreve como resolvedor de desenvolvimento; aqui
  ele vira o de produção. O arquivo só é legível pelo usuário do serviço, num LXC dedicado, e a
  origem do segredo é o vault do inventário. Trocar para um cofre do SO continua pendente
  (§1.12.7).
- **Superfície pública:** a interface fica exposta na internet protegida só pelo login do app. Os
  controles do ADR 0008 (Argon2id, throttling progressivo, reautenticação) passam a ser a única
  barreira, e o `Secure` do cookie depende do `forward-headers-strategy` acima.
- **Onde mudar:** host, porta, proxy confiável e destinos da fonte ficam no inventário, não neste
  repositório. Para mudar o contrato de implantação, altere o `esusdata-infra` (veja a atualização
  abaixo).

## Atualização 2026-12: o deploy passa ao `esusdata-infra`

A role `esusdata_service`, o wrapper `esusdata-deploy`, o workflow `Deploy esusdata` e o inventário
de produção (`esusdata-lxc`, contrato do serviço e segredos) saíram do `infra-ansible` e do
`infra-ansible-inventory`. Agora vivem no repositório **privado** `esusdata-infra`. O que muda:

- O workflow roda num runner próprio do controller (`esusdata-prod`), registrado só nesse
  repositório. O agendamento continua o mesmo, a cada 15 minutos, e o disparo manual com `tag`
  também.
- A chave `release@observatorio-aps` passa a ser fixada no `esusdata-infra`, na role
  `esusdata_service`. Continua fora deste repositório, que é quem assina, e nunca é lida da
  release.
- O `pec.env` e o material TLS do PEC vêm do `vault.yml` do inventário do `esusdata-infra`. Esse
  arquivo fica em texto puro, nunca é versionado, e no controller pertence a root com modo `0600`.

Ficam no `infra-ansible`: a criação do CT 170 e a rota `pe.esusdata.com` do edge
(`esusdata_edge_route`).

O invariante desta decisão não muda: a entrega é *pull*, este repositório público não guarda
credencial nenhuma da infraestrutura, e drafts e pré-releases nunca são implantados.
