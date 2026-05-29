# Docker Apache Project

## Objective
Run Apache web server inside Ubuntu Docker container.

## Steps

### Pull Ubuntu Image
docker pull ubuntu


### Run Container
docker run -it -d -p 8080:80 --name apache-container ubuntu


### Enter Container
docker exec -it apache-container bash

### Install Apache
apt update
apt install apache2 -y

### Start Apache
service apache2 start

### Create Test Page
echo "<h1>Apache Running Inside Docker Container</h1>" > /var/www/html/index.html

### Access in Browser
http://localhost:8080

# Architecture Diagram

```text
+----------------------+
|  Windows Browser     |
|  http://localhost    |
+----------+-----------+
           |
           | Port 8080
           |
+----------v-----------+
|     WSL2 Ubuntu      |
|    Docker Engine     |
+----------+-----------+
           |
           | Docker Port Mapping
           | 8080 ---> 80
           |
+----------v-----------+
|   Ubuntu Container   |
|                      |
|   Apache Server      |
|      Port 80         |
+----------------------+
```
