# Desafio Técnico Medanalitics

Olá! Este repositório foi criado para o seu desafio técnico. O objetivo é testar suas habilidades em Node.js, Express e TypeScript, além de sua capacidade de resolução de problemas e de depuração.

## O Problema a Resolver

Você vai trabalhar em um backend Node.js que se integra com a API de Análise de Sentimento da **DeepAI**. O nosso código atual está falhando na autenticação e recebendo um erro **400 Bad Request**.

A mensagem de erro específica que você precisa investigar é `Invalid parameter payload.actions.0`.

Sua tarefa é encontrar e corrigir o problema no arquivo **`AnalysisService.ts`**. O erro está relacionado à forma como o array `actions` é enviado no payload da requisição.

## Documentação da API

Você pode encontrar a documentação completa da API da DeepAI neste link:
[https://deepai.org/api-doc/sentiment-analysis](https://deepai.org/api-doc/sentiment-analysis)

## Estrutura do Projeto

A estrutura do projeto está organizada da seguinte forma:

- **`src/`**: Contém todo o código-fonte da aplicação.
  - **`config/`**: Arquivos de configuração (como credenciais de API, etc.).
  - **`middleware/`**: Funções de middleware para Express.
  - **`routes/`**: Definições das rotas da API.
  - **`utils/`**: Funções utilitárias.
- **`package.json`**: Lista as dependências do projeto e scripts de execução.
- **`README.md`**: Este arquivo.

## Instalação e Execução

1. Clone o repositório.
2. Instale as dependências: `npm install`
3. Crie um arquivo `.env` na raiz do projeto com sua chave de API da DeepAI: `DEEPAI_API_KEY=sua_chave_aqui`
4. Execute o projeto em modo de desenvolvimento: `npm run dev`

---

Boa sorte! Estamos ansiosos para ver a sua solução.