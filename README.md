# 🎙️ Podcast Manager

Uma API REST desenvolvida com Node.js e TypeScript para gerenciar episódios de podcasts em vídeo, permitindo a organização por categorias e a filtragem por nome do podcast.

## 📖 Sobre o Projeto

O Podcast Manager é inspirado em plataformas de streaming como a Netflix, onde os conteúdos são organizados em categorias para facilitar a navegação dos usuários.

A aplicação fornece endpoints para listar episódios e realizar filtros por podcast.

## 🚀 Funcionalidades

* Listar episódios de podcasts
* Organizar episódios por categorias
* Filtrar episódios pelo nome do podcast
* Retornar dados em formato JSON

### Categorias

* Saúde
* Bodybuilder
* Mentalidade
* Humor
* Esporte
* Corrida

---

## 🛠️ Tecnologias Utilizadas

* Node.js
* TypeScript
* Express.js
* REST API

---

## 📂 Estrutura do Projeto

```text
src
├── controllers
├── services
├── repositories
├── models
├── routes
├── utils
└── app.ts
```

---

## 📡 Endpoints

### Listar todos os episódios

```http
GET /episodes
```

### Exemplo de resposta

```json
[
  {
    "podcastName": "flow",
    "episode": "CBUM - Flow #319",
    "videoId": "pQSuQmUfS30",
    "cover": "https://i.ytimg.com/vi/pQSuQmUfS30/maxresdefault.jpg",
    "link": "https://www.youtube.com/watch?v=pQSuQmUfS30",
    "category": ["saúde", "bodybuilder"]
  },
  {
    "podcastName": "flow",
    "episode": "RUBENS BARRICHELLO - Flow #339",
    "videoId": "4KDGTdiOV4I",
    "cover": "https://i.ytimg.com/vi/4KDGTdiOV4I/maxresdefault.jpg",
    "link": "https://www.youtube.com/watch?v=4KDGTdiOV4I",
    "category": ["esporte", "corrida"]
  }
]
```

---

### Filtrar episódios por podcast

```http
GET /episodes?podcastName=flow
```

### Exemplo de resposta

```json
[
  {
    "podcastName": "flow",
    "episode": "CBUM - Flow #319",
    "videoId": "pQSuQmUfS30",
    "cover": "https://i.ytimg.com/vi/pQSuQmUfS30/maxresdefault.jpg",
    "link": "https://www.youtube.com/watch?v=pQSuQmUfS30",
    "category": ["saúde", "bodybuilder"]
  }
]
```

---

## ▶️ Como Executar o Projeto

### Clone o repositório

```bash
git clone https://github.com/seu-usuario/podcast-manager.git
```

### Acesse a pasta do projeto

```bash
cd podcast-manager
```

### Instale as dependências

```bash
npm install
```

### Execute em modo desenvolvimento

```bash
npm run dev
```

### Build do projeto

```bash
npm run build
```

---

## 📚 Objetivo do Projeto

Este projeto foi desenvolvido com o objetivo de praticar conceitos de:

* Node.js
* TypeScript
* Arquitetura em camadas
* APIs REST
* Organização de código
* Manipulação de dados JSON

---

## 👨‍💻 Autor

Desenvolvido por Roberto durante seus estudos de desenvolvimento backend com Node.js e TypeScript.
