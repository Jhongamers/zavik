# Design — publicação nos registries (npm + crates.io)

Status: **executado (31/12/2026)** — `zavik@0.1.4` no ar nos dois
registries. Este doc fixa o fluxo real de publicação, as idas e vindas que
custaram tempo e o que precisa mudar na próxima release. Desenho do pacote
npm em `docs/design-npm.md`; direção comercial em `docs/design-pricing.md`.

## 1. Estado final (v0.1.4)

- **npm**: `zavik@0.1.4`, dist-tag `latest` → `0.1.4`. O placeholder
  público `0.0.0-stage` permanece visível no registry (artefato do fluxo
  staged — não afeta installs, `latest` aponta pro `0.1.4`).
- **crates.io**: os 7 crates na ordem de dependência — `zavik-shared` →
  `zavik-events` → `zavik-sdk` → `zavik-core` → `zavik-kernel` →
  `zavik-plugins` → `zavik` — todos `v0.1.4`.
- **E2E dos dois caminhos verificado**: install limpo do npm → primeira
  execução baixa o binário oficial (sha256) → `zavik 0.1.4`;
  `cargo install zavik` a partir do registry → `zavik 0.1.4`.

## 2. npm: o que aconteceu de verdade

- Conta nova + 2FA `auth-and-writes`. **O npm aposentou a configuração de
  TOTP (app autenticador/QR) para contas novas** (comunicado em set/2025) —
  o 2FA local vira **passkey/WebAuthn** (no desktop do fundador) +
  recovery codes como plano B. Consequência direta: `npm publish --otp=…`
  **não existe** pra essa conta (não há TOTP pra gerar).
- O token criado antes de ativar o 2FA passou a valer `401` — token é
  recriado sempre que o 2FA muda de estado.
- Caminho escolhido: **granular access token com `bypass_2fa: true`**
  (Write, all packages, 90 dias, expira 31/03/2027). É o único jeito de
  publicar via CLI sem OTP hoje. Sem o checkbox marcado o publish cai em
  `EOTP` — conferir com `npm token list --json` (campo `bypass_2fa`)
  **antes** de tentar publicar.
- O primeiro `npm publish` caiu na **fila staged**: o registry publica um
  placeholder `0.0.0-stage` e esconde a versão real até a **aprovação no
  web** (passkey). Bypass de 2FA **não isenta** a aprovação, e o
  `npm stage approve` via CLI exige OTP (indisponível aqui) — a rota é a
  aba **Staged Packages** no npmjs.com → Approve → passkey. Enquanto o
  scan de malware roda, o botão fica desabilitado (refresh manual).
- Aprovado em 31/12/2026; `latest` passou a apontar pra `0.1.4`.

## 3. Calendário npm — ação obrigatória até 28/02/2027

- **28/02/2027**: o npm encerra a publicação direta com tokens bypass
  (todos expiram automaticamente). Publicação com 2FA interativo continua
  existindo — só o atalho de token morre.
- Migração até lá: **trusted publishing (OIDC)** no `release.yml`
  (recomendado — sem token armazenado) ou staged + aprovação humana.
  Candidato a automatizar no Paddle week (`docs/design-npm.md` §6).
- Pré-requisito local pros comandos `npm stage`: **node ≥ 22.14 + npm ≥
  11.15** (a máquina atual roda node 20 / npm 10 — upgrade antes da
  migração).

## 4. crates.io

- Token com escopos `publish-new` + `publish-update`, expira **30/03/2027**
  (renovar junto com o npm).
- **Email verificado é obrigatório** pra publicar — a primeira tentativa
  falhou com `400` até confirmar o link no inbox.
- **Rate-limit de crate novo** (`429` com `retry-after`): rajada inicial
  e depois ~1 crate novo a cada 10 minutos. Estratégia que funcionou:
  publicar no automático com retry calculado no horário do `retry-after`.
  Release futura (versões novas em todos os 7) não deve reencontrar o
  limite — ele protege criação de crate, não bump de versão.
- `cargo publish --workspace` **aborta no primeiro crate já publicado**
  ("already exists"). Na dúvida, publicar crate a crate na ordem de
  dependência: `cargo publish -p <crate>`.

## 5. Checklist da próxima release

1. Bump dos 8 pins + tag `vX.Y.Z` → `release.yml` publica os binários
   (detalhe em `docs/design-npm.md` §5).
2. `cargo publish --workspace` (ou `-p` na ordem se algum já existir).
3. `cd npm && npm publish` (GAT bypass) — se entrar em staged, aprovar
   na aba Staged Packages com passkey.
4. E2E limpo dos dois caminhos: install + `--version` = versão nova.
5. Renovar os 2 tokens antes de 30/03/2027.

## 6. Fora de escopo

- Preços e monetização: `docs/design-pricing.md` (nada de preço aqui).
- winget/brew/scoop: porta F3 (`docs/design-npm.md` §6).
