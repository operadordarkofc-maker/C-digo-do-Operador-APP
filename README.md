# Código do Operador — versão preparada para Netlify + OpenAI

Esta versão mantém a interface original e usa uma Netlify Function para conversar com a OpenAI. A chave fica armazenada nas variáveis privadas do Netlify, nunca no HTML ou no navegador.

## Publicar no Netlify

1. Extraia o ZIP.
2. Envie a pasta do projeto para um repositório GitHub (ou GitLab/Bitbucket).
3. No Netlify, escolha **Add new project / Import an existing project** e conecte o repositório.
4. O arquivo `netlify.toml` já configura a pasta publicada (`public`) e a função (`netlify/functions`). Não é necessário informar comando de build.
5. Depois que o projeto for criado, abra **Project configuration → Environment variables**.
6. Crie `OPENAI_API_KEY` com sua chave secreta da API OpenAI. Opcionalmente, crie `OPENAI_MODEL` com `gpt-5.5`.
7. Garanta que `OPENAI_API_KEY` esteja disponível para o escopo **Functions** e faça um novo deploy.
8. Teste `https://SEU-SITE.netlify.app/api/health`. A resposta deve mostrar `ok: true` e `configured: true`.
9. Abra o aplicativo e teste um módulo que gere conteúdo. A primeira chamada real também confirma se a chave e o faturamento da API estão funcionando.

## Rodar localmente

É possível continuar usando o servidor Express incluído:

1. Instale Node.js 20 ou superior.
2. Na pasta do projeto, execute `npm install`.
3. Copie `.env.example` para `.env` e preencha `OPENAI_API_KEY`.
4. Execute `npm start` e abra `http://localhost:3000`.

## Segurança e custos

- Nunca coloque a chave no HTML, em variáveis públicas do frontend, nem em repositório público.
- A API da OpenAI é cobrada separadamente da assinatura ChatGPT.
- O endpoint `/api/health` confirma a presença da variável, mas não verifica saldo/créditos.
- A limitação simples de chamadas dentro da função é best-effort, pois instâncias serverless podem ser diferentes. Para tráfego elevado, configure proteção/rate limiting dedicado.
