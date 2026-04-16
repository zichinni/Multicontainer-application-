# Docker Multi-Container Project

This project contains:

- React frontend
- Node / Express backend
- MongoDB database

## Features

- Add goals
- Delete goals
- Persistent MongoDB storage
- Docker networks
- Named, bind, and anonymous volumes

## Containers

- Frontend runs on port 3000
- Backend runs on port 80
- MongoDB runs in a separate container

## Run Commands

### Create network
docker network create goals-net

### Run MongoDB
docker run -d \
  --name mongodb \
  --network goals-net \
  -v data:/data/db \
  -e MONGO_INITDB_ROOT_USERNAME=john \
  -e MONGO_INITDB_ROOT_PASSWORD=secretpassword \
  mongo

### Run Backend
docker run ...

### Run Frontend
docker run ...