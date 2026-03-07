# Lab 3 – Deployment Commands

## Build the Maven Project
```
mvn package
```

## Build the Docker Image
```
docker build -t <repo-path>/binarycalculator .
```

## Push the Image to Artifact Registry
```
docker push <repo-path>/binarycalculator
```

## Deploy the Binary Calculator Application
```
kubectl create deployment binarycalculator-deployment --image <repo-path>/binarycalculator --port=8080
```

## Expose the Application
```
kubectl expose deployment binarycalculator-deployment --type=LoadBalancer --name=binarycalculator-service
```

## Check Deployment Status
```
kubectl get deployments
```

## Check Running Pods
```
kubectl get pods
```

## Check Services and Get External IP
```
kubectl get service
```

# MySQL Deployment Using YAML

```
cd ~/SOFE3980U-Lab3-Part1/MySQL
```

## Deploy MySQL
```
kubectl create -f mysql-deploy.yaml
```

## Create the MySQL Service
```
kubectl create -f mysql-service.yaml
```

## Check Deployment and Pods
```
kubectl get deployment
kubectl get pods
```

## Check Services
```
kubectl get service
```

# Cleanup Commands (Stop Using Credits)
```
kubectl delete -f mysql-deploy.yaml
kubectl delete -f mysql-service.yaml
kubectl delete deployment binarycalculator-deployment
kubectl delete service binarycalculator-service
gcloud container clusters delete sofe3980u --zone us-central1-a
```
