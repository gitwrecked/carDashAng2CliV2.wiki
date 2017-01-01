https://scotch.io/tutorials/create-a-mean-app-with-angular-2-and-docker-compose

touch .dockerignore
touch Dockerfile

docker build -t cardashang2cliv2:dev .
docker run -d --name cardashang2cliv2 -p 3001:3001 cardashang2cliv2:dev
docker run -d --name cardashang2cliv2-container -p 3001:3001 cardashang2cliv2:dev
docker stop cardashang2cliv2-container