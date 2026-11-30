To-Do List Application

A To-Do List application deployed using Docker and Kubernetes with PostgreSQL as the database.

1. Technologies Used:

Python Flask

PostgreSQL

Docker

Kubernetes

Git & GitHub

2. Features:

Add, update and delete tasks

PostgreSQL database integration

Docker containerization

Kubernetes deployment with 2 replicas

Persistent storage using PVC

Deployment

Build Docker image: 
docker build -t shraddhawagh/todo-app:v2 .

Push image to Docker Hub: 
docker push shraddhawagh/todo-app:v2

Deploy Kubernetes resources: 
kubectl apply -f k8s/

Check Pods: 
kubectl get pods -n todo-app

Author

waghShraddha
