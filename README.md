Absolutely. Since this is a public ECR image and you’ve deployed it through **ECS + Fargate/containers + Application Load Balancer + domain + Auto Scaling**, the README should document both the image and the architecture.

# Mercury App — AWS ECS Deployment

A containerized **Mercury Java/Tomcat application** deployed on AWS using Amazon ECR, Amazon ECS, an Application Load Balancer, and Auto Scaling.

## 🚀 Architecture

```text
                         Internet
                             │
                             ▼
                  ┌─────────────────────┐
                  │   Custom Domain     │
                  │     CloudBridge     │
                  └──────────┬──────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │ Application Load    │
                  │      Balancer       │
                  └──────────┬──────────┘
                             │
                  ┌──────────┴──────────┐
                  │                     │
                  ▼                     ▼
             ┌─────────┐           ┌─────────┐
             │Container│           │Container│
             │    1    │           │    2    │
             └─────────┘           └─────────┘
                     \               /
                      \             /
                       ▼           ▼
                       ┌─────────┐
                       │Container│
                       │    3    │
                       └─────────┘
                             
                    ECS Cluster
                         │
                         ▼
                  Auto Scaling
```

## 🐳 Docker Image

The application is packaged as a Docker image and stored in **Amazon Elastic Container Registry (ECR)**.

**Public ECR Image:**

`public.ecr.aws/x7n9v6j2/mercury-app-public`

Pull the image:

```bash
docker pull public.ecr.aws/x7n9v6j2/mercury-app-public
```

Run locally:

```bash
docker run -d -p 8080:8080 \
  --name mercury-app \
  public.ecr.aws/x7n9v6j2/mercury-app-public
```

The application listens on:

```text
8080
```

## ☁️ AWS Services Used

This deployment demonstrates the following AWS services:

* **Amazon ECR** — Stores the public Docker image
* **Amazon ECS** — Runs and manages the containers
* **ECS Cluster** — Provides the environment for the application
* **ECS Task Definition** — Defines how the container runs
* **Application Load Balancer (ALB)** — Distributes incoming traffic
* **Target Group** — Registers and performs health checks on containers
* **Auto Scaling** — Maintains the required number of running containers and can scale based on configured policies
* **Route 53 / DNS** — Used for domain routing
* **Amazon VPC** — Provides the underlying networking
* **Security Groups** — Control inbound and outbound traffic

## 📦 Container Configuration

The ECS service is configured to run:

```text
Desired Containers: 3
```

The three running containers provide application availability and allow the Application Load Balancer to distribute requests across multiple container instances.

Example:

```text
                    Application Load Balancer
                              │
             ┌────────────────┼────────────────┐
             │                │                │
             ▼                ▼                ▼
        Container 1      Container 2      Container 3
          Port 8080        Port 8080        Port 8080
```

## 🔄 Auto Scaling

Auto Scaling is configured for the ECS service.

The purpose of Auto Scaling is to automatically adjust the number of running containers according to the configured scaling policies.

For example:

```text
Normal Load
    │
    ▼
3 Containers
```

When demand increases:

```text
Higher Traffic
      │
      ▼
Auto Scaling
      │
      ▼
More Containers
```

When demand decreases:

```text
Lower Traffic
      │
      ▼
Auto Scaling
      │
      ▼
Fewer Containers
```

The exact minimum, maximum, and scaling thresholds depend on the ECS service configuration.

## ⚖️ Application Load Balancer

The Application Load Balancer sits in front of the ECS containers.

Traffic flow:

```text
User
 │
 ▼
Domain
 │
 ▼
Application Load Balancer
 │
 ├──► Container 1
 │
 ├──► Container 2
 │
 └──► Container 3
```

The ALB performs health checks on the target containers and routes requests to healthy targets.

## 🌐 Domain

A custom domain has been configured to point users toward the application through the load balancer.

The intended request flow is:

```text
Custom Domain
      │
      ▼
     DNS
      │
      ▼
Application Load Balancer
      │
      ▼
ECS Service
      │
      ▼
Mercury Application
```

## 🏗️ Deployment Flow

The overall deployment process is:

```text
Application
     │
     ▼
Dockerfile
     │
     ▼
Docker Image
     │
     ▼
Amazon ECR
     │
     ▼
ECS Task Definition
     │
     ▼
ECS Service
     │
     ▼
Application Load Balancer
     │
     ▼
Custom Domain
```

## 🐳 Dockerfile

The application is packaged using Apache Tomcat with Java 17.

Example Dockerfile:

```dockerfile
FROM tomcat:9.0-jdk17-temurin

RUN rm -rf /usr/local/tomcat/webapps/*

COPY mercury.war /usr/local/tomcat/webapps/ROOT.war

EXPOSE 8080

CMD ["catalina.sh", "run"]
```

## 🔨 Build the Image

Clone the application repository and build the Docker image:

```bash
docker build -t mercury-app .
```

Check the image:

```bash
docker images
```

Run locally:

```bash
docker run -d \
  --name mercury-app \
  -p 8080:8080 \
  mercury-app
```

Test:

```text
http://localhost:8080
```

## 📤 Push to Amazon ECR

Tag the image:

```bash
docker tag mercury-app \
public.ecr.aws/x7n9v6j2/mercury-app-public:latest
```

Push the image:

```bash
docker push \
public.ecr.aws/x7n9v6j2/mercury-app-public:latest
```

## 🚀 ECS Deployment

The ECS deployment consists of:

1. ECS Cluster
2. ECS Task Definition
3. ECS Service
4. Application Load Balancer
5. Target Group
6. Security Groups
7. Auto Scaling
8. DNS/Domain configuration

The ECS task definition references:

```text
public.ecr.aws/x7n9v6j2/mercury-app-public:latest
```

The ECS service maintains the configured number of containers and registers them with the ALB target group.

## ❤️ Health Checks

The Application Load Balancer uses health checks to determine whether containers are available.

A healthy target should respond successfully on the configured application port.

Example:

```text
Protocol: HTTP
Port: 8080
Path: /
```

The actual health-check path should match the endpoint configured in the target group.

## 🔐 Security

Recommended security-group architecture:

```text
Internet
   │
   ▼
ALB Security Group
   │
   │ Port 80/443
   ▼
ECS Security Group
   │
   │ Port 8080
   ▼
Mercury Containers
```

The ECS container port should ideally be accessible **only from the ALB security group**, rather than directly from the public internet.

## 📊 Monitoring

The deployment can be monitored using:

* ECS service metrics
* ALB target health
* CloudWatch metrics
* CloudWatch Logs
* CPU utilization
* Memory utilization
* Desired task count
* Running task count
* ALB request count

Useful checks:

```bash
aws ecs describe-services \
  --cluster <cluster-name> \
  --services <service-name>
```

List running tasks:

```bash
aws ecs list-tasks \
  --cluster <cluster-name>
```

## 🧪 Local Testing

Check running containers:

```bash
docker ps
```

View application logs:

```bash
docker logs mercury-app
```

Stop the container:

```bash
docker stop mercury-app
```

Remove the container:

```bash
docker rm mercury-app
```

## 📌 Current Deployment

| Component          | Configuration                                |
| ------------------ | -------------------------------------------- |
| Application        | Mercury App                                  |
| Container Runtime  | Docker                                       |
| Base Image         | Tomcat 9 + Java 17                           |
| Container Port     | 8080                                         |
| Image Registry     | Amazon ECR Public                            |
| ECR Image          | `public.ecr.aws/x7n9v6j2/mercury-app-public` |
| Container Platform | Amazon ECS                                   |
| Load Balancer      | Application Load Balancer                    |
| Containers         | 3 running                                    |
| Scaling            | ECS Auto Scaling                             |
| DNS                | Custom domain                                |
| Networking         | Amazon VPC                                   |
| Health Checks      | ALB Target Group                             |
| Monitoring         | Amazon CloudWatch                            |

## 🎯 Project Objective

This project demonstrates a production-style container deployment on AWS using:

**Docker → ECR → ECS → ALB → Auto Scaling → DNS**

The architecture provides:

* Containerized application deployment
* Load balancing
* Multiple application replicas
* Automatic scaling
* Health checks
* High availability
* Centralized monitoring
* Public container image distribution

## 👨‍💻 Author

**Cloudbridge Technologies**

Cloud Computing / AWS Infrastructure Project

---

> **Note:** The ECR repository is public. Do not place database passwords, API keys, AWS access keys, private keys, or other secrets inside the Docker image or repository.
