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

Criação de um cluster para executar a imagem:
```
$ gcloud container clusters create raspagem-cluster --num-nodes=3
```

Deploy da aplicação na porta 8000 através da criação de um deployment (chamado aqui de _raspagem-demo-web_) no cluster recém-criado:
```
$ kubectl run raspagem-demo-web --image=gcr.io/raspagem-demo/raspagem-demo:v1 --port 8000
```

Para ver o Pod criado pelo deployment:
```
$ kubectl get pods
NAME                                 READY     STATUS    RESTARTS   AGE
raspagem-demo-web-2741713721-gpdcv   1/1       Running   0          9m
```

Por padrão, o container executado no Google Container Engine não pode ser acessado através da internet, pois ele ainda não possui um IP externo. Para expor a aplicação na internet, execute:
```
$ kubectl expose deployment raspagem-demo-web --type=LoadBalancer --port 80 --target-port 8000
```

Para verificar o IP externo da aplicação, execute:
```
$ kubectl get service
```

Copie o endereço IP e cole na barra do navegador para conferir a aplicação disponível.

Para realizar o deploy de uma versão atualizada da aplicação:
- Construa a imagem para a versão atualizada:
```
$ docker build -t gcr.io/raspagem-demo/raspagem-demo:v2 .
```

- Faça o push para o Google Container Registry:
```
gcloud docker -- push gcr.io/raspagem-demo/raspagem-demo:v2
```

- Atualize a implantação atual:

```
$ kubectl set image deployment/raspagem-demo-web raspagem-demo-web=gcr.io/raspagem-demo/raspagem-demo:v2
```

Accesse a página utilizando o IP externo para verificar as alterações.

Para remover o serviço e o cluster criado:
- Faça a remoção do serviço
```
$ kubectl delete service hello-web
```

- Aguarde até que o Load Balancer seja removido. Confira em:
```
$ gcloud compute forwarding-rules list
```

- Faça a remoção do cluster
```
$ gcloud container clusters delete raspagem-cluster
```

_Estas instruções são disponibilizadas pelo Google no tutorial [hello app](https://cloud.google.com/container-engine/docs/tutorials/hello-app)._