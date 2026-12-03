# clone-tabnews-ia

Implementação do projeto **clone-tabnews** (projeto do curso.dev, de Filipe Deschamps, que recria o TabNews — site de conteúdos e notícias para programadores) utilizando agentes de IA.

## Stack

- **Node.js** (versão definida em `.nvmrc`)
- **Next.js** com App Router
- **React**
- JavaScript (sem TypeScript)

## Estrutura

O código da aplicação fica em `app/`, seguindo as convenções do App Router do Next.js.

## Comandos

```bash
nvm use          # usa a versão do Node definida em .nvmrc
npm install      # instala dependências
npm run dev      # servidor de desenvolvimento
npm run build    # build de produção
npm run start    # roda o build de produção
npm run lint     # verifica o código com ESLint
npm run format   # formata os arquivos com Prettier
npm run format:check  # verifica a formatação sem alterar arquivos
```

## Qualidade de código

- **ESLint** configurado em `eslint.config.mjs` com `eslint-config-next/core-web-vitals`, seguindo a documentação oficial do Next.js. O `eslint-config-prettier` desativa as regras de estilo que conflitam com o Prettier.
- **Prettier** com a configuração padrão (`.prettierrc` vazio). Arquivos ignorados ficam em `.prettierignore`.
- **Husky** + **lint-staged** rodam um hook de `pre-commit` (`.husky/pre-commit`) sobre os arquivos em stage: `eslint` seguido de `prettier --write` nos arquivos JS, e `prettier --write --ignore-unknown` nos demais. A configuração do lint-staged fica no `package.json`. O hook é instalado pelo script `prepare` ao rodar `npm install`.
- O workflow `.github/workflows/linting.yml` roda `npm run lint` e `npm run format:check` em jobs separados a cada pull request.
- Ao terminar uma alteração, rode `npm run lint` e `npm run format:check`; os dois devem passar sem erros.
- Não formate `.agents/` nem `.claude/`: são skills de terceiros controladas pelo `skills-lock.json`.
- O `eslint-config-next` deve ter a mesma versão do `next`. O ESLint está na versão 9 porque o ESLint 10 só é suportado a partir do `eslint-config-next` 16.4.
