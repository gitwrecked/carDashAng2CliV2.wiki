https://scotch.io/tutorials/create-a-mean-app-with-angular-2-and-docker-compose  
http://paislee.io/the-ultimate-nodejs-development-setup-with-docker/

touch .dockerignore
touch Dockerfile  

docker build -t cardash-server:dev .  
docker build -t cardash-client:dev .  

docker run -d --name cardash-client -p 4200:4200 cardash-client:dev  
docker run -d --name cardash-server -p 3001:3001 cardash-server:dev  

docker stop cardash-client:dev  
docker stop cardash-server:dev  

docker run cardash-client:dev  
docker run cardash-server:dev  

docker logs cardash-client  
docker logs cardash-server  

docker inspect cardash-client  
docker inspect cardash-server  

boot2docker up; export DOCKER_TLS_VERIFY=1; export DOCKER_HOST=tcp://192.168.59.103:2376; export DOCKER_CERT_PATH=/Users/avarghese/.boot2docker/certs/boot2docker-vm

DockerCompose:  
docker-compose up --build  

docker rmi $(docker images --filter "dangling=false" -q --no-trunc)

docker build -t gitwrecked/cardashang2cliv2_express:latest server/  
docker build -t gitwrecked/cardashang2cliv2_express:latest client/  

CLIENT  

FROM node:6

MAINTAINER GitWrecked

RUN mkdir -p /carDash/client

WORKDIR /carDash/client

COPY package.json /carDash/client

RUN npm install

COPY . /carDash/client

EXPOSE 4200

ENTRYPOINT ["npm", "start"]


SERVER  

FROM node:6

MAINTAINER GitWrecked

ENV NODE_ENV=production
ENV PORT=3001
ENV MONGO_URI=mongodb://database/test

RUN npm install pm2 -g

RUN mkdir -p /carDash/server

WORKDIR /carDash/server

COPY package.json /carDash/server

RUN npm install

COPY . /carDash/server

EXPOSE $PORT 

ENTRYPOINT ["pm2-docker", "server.js"]


Port Forwarding  
https://jlordiales.me/2015/04/02/boot2docker-port-forward/  
VBoxManage controlvm "boot2docker-vm" natpf1 "tcp-port3001,tcp,,3001,,3001";  
VBoxManage controlvm "boot2docker-vm" natpf1 "tcp-port4200,tcp,,4200,,4200";  
VBoxManage controlvm boot2docker-vm natpf1 "cardash-server,tcp,127.0.0.1,3001,,3001"  
VBoxManage controlvm boot2docker-vm natpf1 "cardash-client,tcp,127.0.0.1,4200,,4200"  
VBoxManage controlvm boot2docker-vm natpf1 delete "nginx"  


