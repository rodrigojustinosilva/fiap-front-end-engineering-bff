# 🚀 BFF Vocabulary Builder

Backend For Frontend desenvolvido para auxiliar no aprendizado de inglês através da exposição contextualizada de palavras com descrições e casos de uso práticos.

## 📋 Sobre o Projeto

Este BFF (Backend For Frontend) integra-se com a API da OpenAI para gerar vocabulário personalizado em inglês. O sistema retorna palavras acompanhadas de explicações detalhadas e exemplos de uso, facilitando o processo de aprendizagem e expansão vocabular.

## 🎯 Funcionalidades

- Geração de palavras em inglês via OpenAI
- Descrições contextualizadas para cada palavra
- Casos de uso práticos (use cases) para melhor compreensão
- API RESTful pronta para consumo por aplicações frontend

## 🛠️ Stack Tecnológica

- **Runtime:** Node.js
- **Framework:** Express.js
- **Integração:** OpenAI API
- **Deploy:** Render
- **Controle de Versão:** Git/GitHub

## 📦 Estrutura de Resposta da API

A API retorna um array de objetos no seguinte formato:

```json
[
  {
    "word": "Palavra em inglês",
    "description": "Explicação detalhada sobre a palavra",
    "useCase": "Exemplo prático de uso da palavra em contexto"
  }
]
```

## 🔧 Como Executar Localmente

### Pré-requisitos

- Node.js (versão 16 ou superior)
- npm ou yarn
- Chave de API da OpenAI

### Passo a passo

1. Clone o repositório:
```bash
git clone https://github.com/rodrigojustinosilva/fiap-front-end-engineering-bff
cd fiap-front-end-engineering-bff
```

2. Instale as dependências:
```bash
npm install
```

3. Configure as variáveis de ambiente:
Crie um arquivo `.env` na raiz do projeto:
```env
OPENAI_API_KEY=sua_chave_api_aqui
PORT=3000
```

4. Inicie o servidor:
```bash
npm start
```

5. Acesse a API:
```
http://localhost:3000/ask
```

## 🌐 Deploy

### Deploy no Render

1. Crie uma conta no [Render](https://render.com)
2. Conecte seu repositório GitHub
3. Configure as variáveis de ambiente:
   - `OPENAI_API_KEY`: sua chave da OpenAI
4. Defina o comando de build: `npm install`
5. Defina o comando de start: `npm start`
6. Clique em "Create Web Service"

### Deploy em outras plataformas

O projeto é compatível com diversas plataformas de cloud:
- **Vercel:** Ideal para aplicações Node.js
- **Railway:** Configuração simplificada
- **Heroku:** Suporte robusto para Node.js

## 📡 Endpoints

### GET /ask

Retorna um array de palavras com descrições e casos de uso.

**Exemplo de requisição:**
```bash
curl https://fiap-front-end-engineering-bff.onrender.com/ask
```

**Exemplo de resposta:**
```json
[
  {
    "word": "Serendipity",
    "description": "The occurrence of events by chance in a happy or beneficial way",
    "useCase": "Finding this book was pure serendipity - it's exactly what I needed for my research"
  }
]
```

## 👥 Integrantes do Projeto

- Rodrigo Justino da Silva

## 🔗 Links Úteis

- **Repositório Base:** https://github.com/rodrigojustinosilva/fiap-front-end-engineering-bff
- **API em Produção:** https://fiap-front-end-engineering-bff.onrender.com/ask
- **Documentação OpenAI:** https://platform.openai.com/docs
