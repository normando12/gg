# Arc governance dapp

Cópia para publicar no **GitHub** e ligar à **Vercel** (site público).

## Antes de subir

1. **Não incluas** `node_modules` nem `.next` no ZIP (esta pasta já vem sem eles; o `.gitignore` impede que entrem no Git).
2. Na raiz desta pasta (ou na Vercel após push): `npm install` e `npm run build` devem correr sem erros.

## GitHub

Cria um repositório novo e envia **o conteúdo desta pasta** como raiz do repo (ou faz `git init` aqui dentro e `git push`).

## Gestor de pacotes

Este projeto usa **`package-lock.json` (npm)** na Vercel. Não voltar a adicionar `pnpm-lock.yaml` (causa erro `ERR_PNPM_OUTDATED_LOCKFILE` no deploy).

## Vercel

1. [vercel.com](https://vercel.com) → **Add New** → **Project** → importa o repositório.
2. **Root Directory:** deixa em branco (a raiz do repo é esta app).
3. **Framework:** Next.js (detetado automaticamente).
4. **Environment variables** (opcional, em *Settings* do projeto):
   - `NEXT_PUBLIC_ARC_GOVERNANCE_ADDRESS` — só se quiseres forçar um endereço de contrato (senão usa o valor em `src/constants/arcGovernanceAddress.generated.ts`).
   - `NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID` — se usares WalletConnect.

Não coloques `PRIVATE_KEY` na Vercel (só no teu PC para deploy de contratos).

## Contrato na rede

O endereço gerado em `src/constants/arcGovernanceAddress.generated.ts` deve corresponder ao contrato na **Arc Testnet** que queres que o site use.
