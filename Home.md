Welcome to the docker-compose-ui wiki!

### 動作確認

```shell
git clone https://github.com/nsano-rururu/docker-compose-ui.git
cd docker-compose-ui
docker build -t rururukenken/docker-compose-ui .
cd ..
git clone https://github.com/mariadb-corporation/maxscale-docker.git
cd maxscale-docker
cd maxscale
docker-compose up -d

docker run \
--name docker-compose-ui \
-v $(pwd):$(pwd) \
-w $(dirname $(pwd)) \
-p 5000:5000 \
-v /var/run/docker.sock:/var/run/docker.sock \
rururukenken/docker-compose-ui
```

### Dockerイメージを作成してDockerHubに登録

```shell
docker build . -t rururukenken/docker-compose-ui
docker tag rururukenken/docker-compose-ui:latest rururukenken/docker-compose-ui:<version>
docker push rururukenken/docker-compose-ui:<version>
```