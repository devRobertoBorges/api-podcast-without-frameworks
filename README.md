# PODCAST GERENCIATOR

### DESCRICAO
Um app no estilo netflix onde posso separar episodios por categorias

### DOMINIO 
Podcasts feitos em vídeo

### FEATURES
 - Listar os episódios de podcasts em sessões de categorias

    - [saúde, bodybuilder, mentlaidade, humor]

 - Filtrar episódios por nome de podcasts

## Como

#### FEATURE
 Listar os episodios de podcasts em categorias.

### Como vou implementar:

GET: Retorna lista de episódios.

RESPONSE: 
    Vou retornar em uma api rest (json) o nome do podcast, o nome do episódio, a imagem de capa e o link.

    ``` js
    [
        {
            podcastName: "flow",
            episode: "CBUM - Flow #319",
            videoId: "pQSuQmUfS30",
            cover: "https://i.ytimg.com/vi/pQSuQmUfS30/maxresdefault.jpg",
            link: "https://www.youtube.com/watch?v=pQSuQmUfS30&pp=ygUbY2J1bSBmbG93IG1lbGhvcmVzIG1vbWVudG9z0gcJCToLAYcqIYzv",
            category: ["saúde", "bodybuilder"],
        },
        {
            podcastName: "flow",
            episode: "RUBENS BARRICHELLO - Flow #339",
            videoId: "4KDGTdiOV4I",
            cover: "https://i.ytimg.com/vi/4KDGTdiOV4I/maxresdefault.jpg",
            link: "https://www.youtube.com/watch?v=4KDGTdiOV4I",
            category: ["esporte", "corrida"],
        }
    ];
    ```

GET: Retorna lista de episódios baseado em um parametro enviado pelo cliente do nome do podcast
