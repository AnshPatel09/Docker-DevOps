\# Week 4 DevOps - Docker \& Docker Compose



\## Project Overview

This project demonstrates Docker containerization by deploying a simple HTML website using Docker.



\## Technologies Used

\- Docker

\- Docker Compose

\- Nginx

\- HTML



\## Project Structure

\- Dockerfile

\- docker-compose.yml

\- index.html

\- README.md



\## Build Docker Image



```bash

docker build -t my-html-app .

```



\## Run Docker Container



```bash

docker run -d --name html-container -p 8081:80 my-html-app

```



\## Author

Ansh Patel

