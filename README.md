# React Docker Application

## Overview

This project demonstrates how to create a React application and deploy it inside a Docker container using Nginx.

---

## Technologies Used

* React
* Docker
* Nginx
* Node.js

---

## Project Structure

react-docker-app/

├── src/

├── public/

├── Dockerfile

├── .gitignore

├── .dockerignore

├── package.json

└── README.md

---

## Installation

Install dependencies:

npm install

Start application locally:

npm start

Open browser:

http://localhost:3000

---

## Build React Application

Generate production build:

npm run build

---

## Build Docker Image

docker build -t react-docker-app .

Verify image:

docker images

---

## Run Docker Container

docker run -d -p 3000:80 --name react-container react-docker-app

Open:

http://localhost:3000

---

## Stop Container

docker stop react-container

---

## Remove Container

docker rm -f react-container

---

## Conclusion

This project successfully demonstrates deployment of a React application inside a Docker image and testing using localhost.
