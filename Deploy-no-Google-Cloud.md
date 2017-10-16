Construção da imagem da aplicação com a tag voltada para o [Google Container Engine](https://cloud.google.com/container-registry) utilizando o _Dockerfile_ do diretório corrente:
```
$ docker build -t gcr.io/raspagem-demo/raspagem-demo:v1 .
```

Para verificar a imagem recém-criada:
```
$ docker images
REPOSITORY                              TAG                 IMAGE ID            CREATED             SIZE
gcr.io/raspagem-demo/raspagem-demo      v1                  5490649e753a        10 secs ago         2.36 GB
```

Upload da imagem para o Container Registry:
```
$ gcloud docker -- push gcr.io/raspagem-demo/raspagem-demo:v1
```

É possível testar a execução da imagem, rodando o container localmente:
```
$ docker run --rm -p 8080:8000 gcr.io/raspagem-demo/raspagem-demo:v1
```
Neste caso, a porta do container (8000) foi mapeada para a porta 8080 do host. Desta forma, é possível acessar a aplicação utilizando o endereço http://localhost:8080.