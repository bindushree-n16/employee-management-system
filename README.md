# Employee Management System

A backend Employee Management System developed using **Java, Spring Boot, and MySQL**, with containerization and deployment using **Docker and Kubernetes**. The project also demonstrates CI/CD automation using **Jenkins and GitHub Actions**.

## 1. Project Overview

The Employee Management System is a REST API-based application designed to manage employee records in an organized way.

It allows users or other applications to perform the following operations:

- Create new employee records.
- Retrieve employee information.
- Update existing employee details.
- Delete employee records.

The application uses Spring Boot to implement the backend logic and MySQL to store employee information.

The application is containerized using Docker and deployed to a Kubernetes cluster using Minikube.

## 2. Problem Statement

Managing employee information manually can make it difficult to maintain, retrieve, and update records consistently.

This project provides a centralized backend application for managing employee records through REST APIs. It also demonstrates how modern DevOps tools can be used to build, test, containerize, and deploy an application.

## 3. Project Objectives

- Develop a REST API using Java and Spring Boot.
- Implement CRUD operations for employee records.
- Integrate the application with a MySQL database.
- Containerize the application using Docker.
- Use Docker Compose to manage application and database containers.
- Automate build and test activities using Jenkins and GitHub Actions.
- Publish the Docker image to Docker Hub.
- Deploy the application and database using Kubernetes.
- Configure Kubernetes Services, Secrets, and persistent storage.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Java 21 | Programming language |
| Spring Boot | Backend application development |
| Spring Data JPA | Database interaction |
| MySQL 8 | Database management |
| Maven | Build and dependency management |
| Git | Version control |
| GitHub | Source code hosting |
| Docker | Application containerization |
| Docker Compose | Managing multiple containers |
| Jenkins | CI/CD pipeline automation |
| GitHub Actions | Automated build and test workflow |
| Docker Hub | Docker image registry |
| Kubernetes | Container orchestration |
| Minikube | Local Kubernetes environment |
| kubectl | Kubernetes command-line management |

## 5. Application Architecture

The application follows a layered architecture.

```text
             Client / API Tester
                     |
                     |
                HTTP Request
                     |
                     v
             Employee Controller
                     |
                     v
               Employee Service
                     |
                     v
             Employee Repository
                     |
                     v
                MySQL Database
```

### Explanation of the layers

**Controller Layer**

- Receives HTTP requests.
- Defines REST API endpoints.
- Sends responses back to the client.

**Service Layer**

- Contains the business logic.
- Handles operations between the controller and repository.

**Repository Layer**

- Communicates with the MySQL database.
- Performs database operations using Spring Data JPA.

**Entity Layer**

- Represents the employee data structure.
- Maps application data to database records.

## 6. CRUD Operations

The application supports four basic operations.

| Operation | HTTP Method | Description |
|---|---|---|
| Create | POST | Add a new employee |
| Read | GET | Retrieve employee records |
| Update | PUT | Update employee details |
| Delete | DELETE | Remove an employee |

### API Base URL

```text
/api/employees
```

The API supports retrieving all employee records and working with individual employee records.

Requests and responses use JSON.

## 7. Docker Implementation

Docker is used to package the Spring Boot application into a container image.

The project uses:

- A Dockerfile to build the application image.
- Docker Compose to define the application and MySQL services.
- Separate containers for the Spring Boot application and MySQL database.
- Container networking to allow the application to communicate with MySQL.

### Docker Commands

Build the application image:

```bash
docker build -t employee-management-system:1.0 .
```

Start the containers:

```bash
docker compose up -d
```

Check running containers:

```bash
docker ps
```

View container logs:

```bash
docker logs employee-app
```

Stop the containers:

```bash
docker compose down
```

## 8. CI/CD Implementation

The project demonstrates pipeline automation using Jenkins and GitHub Actions.

### Jenkins Pipeline

The Jenkins pipeline includes the following stages:

1. Checkout – retrieves source code from GitHub.
2. Build – builds the Spring Boot application using Maven.
3. Test – executes application tests.
4. Docker Build – builds the Docker image.

### GitHub Actions

GitHub Actions automates the configured workflow jobs:

- Build the application.
- Run tests.
- Publish the Docker image to Docker Hub.

### Docker Hub

The application image is published to Docker Hub.

Docker image:

```text
bindushreen16/employee-management-system:latest
```

Pull the image:

```bash
docker pull bindushreen16/employee-management-system:latest
```

## 9. Kubernetes Deployment

The application is deployed to a local Kubernetes cluster using Minikube.

The Kubernetes deployment includes the following resources:

| Kubernetes Resource | Purpose |
|---|---|
| Namespace | Separates project resources |
| Deployment | Manages application and MySQL Pods |
| Pod | Runs the application or database container |
| Service | Provides network access to Pods |
| Secret | Stores database password configuration |
| PersistentVolumeClaim | Requests persistent storage for MySQL |

### Kubernetes Architecture

```text
                 Minikube Cluster
                        |
                        |
                employee-system
                        |
              ---------------------
              |                   |
              v                   v
       Employee App Pod        MySQL Pod
              |                   |
              |                   |
              v                   v
       NodePort Service      ClusterIP Service
              |                   |
              |                   |
              -----------         |
                       |           |
                       v           v
                  Spring Boot ---> MySQL
                                  Database
```

### Kubernetes Deployment Commands

Check Minikube status:

```bash
minikube status
```

Check cluster nodes:

```bash
kubectl get nodes
```

Check project namespace:

```bash
kubectl get namespaces
```

Check Pods:

```bash
kubectl get pods -n employee-system
```

Check Deployments:

```bash
kubectl get deployments -n employee-system
```

Check Services:

```bash
kubectl get services -n employee-system
```

Check PersistentVolumeClaims:

```bash
kubectl get pvc -n employee-system
```

Check application logs:

```bash
kubectl logs deployment/employee-app -n employee-system
```

Access the application through Minikube:

```bash
minikube service employee-app-service -n employee-system --url
```

Append `/api/employees` to the returned URL to access the employee API.

## 10. Testing

The application was tested using its REST API endpoints.

The following operations were verified:

- Creating employee records using POST.
- Retrieving employee records using GET.
- Updating employee records using PUT.
- Deleting employee records using DELETE.

The application was also tested in its containerized environment and Kubernetes deployment.

The Kubernetes deployment was checked using `kubectl` to verify the application and MySQL Pods, Deployments, and Services.

## 11. Challenges Faced and Troubleshooting

During development and deployment, several configuration and environment-related issues were encountered. These issues were resolved through debugging and troubleshooting.

### 1. Database Connection Error

**Error:** Spring Boot failed to start because the datasource URL was missing.

**Cause:** Database connection properties were not configured correctly.

**Solution:**

- Checked `application.properties`.
- Configured the MySQL datasource URL.
- Verified database username and password.
- Checked whether the MySQL container was running.

Useful command:

```bash
docker ps
```

### 2. Port Already in Use

**Error:** Spring Boot could not start because port 8080 was already occupied.

**Cause:** Another application, including Jenkins, was already using that port.

**Solution:**

- Identified the port conflict.
- Configured the Spring Boot application to use another port.
- Verified that the application started successfully.

### 3. Package and Class Structure Issues

**Error:** Java compilation or application startup failed because of package mismatches.

**Cause:** Java classes were not placed under the correct package structure.

**Solution:**

- Verified package declarations.
- Checked the project directory structure.
- Ensured that controller, entity, repository, and service classes used the correct package names.

### 4. Jenkins Test Failure

**Error:** The Jenkins pipeline failed during the `contextLoads` test.

**Cause:** The Spring application context could not load correctly during testing, particularly because of datasource configuration.

**Solution:**

- Checked the test logs.
- Reviewed the application test configuration.
- Added appropriate test-resource configuration so the context test could run without depending on the unavailable external database.
- Reran the Jenkins pipeline and verified the result.

### 5. GitHub Actions Workflow Push Error

**Error:** Git rejected the workflow file push because the Personal Access Token did not have the required workflow permission.

**Cause:** The token did not have sufficient permissions to update GitHub Actions workflow files.

**Solution:**

- Reviewed the GitHub token permissions.
- Created/configured a token with the required workflow access.
- Used the updated authentication to push the workflow file.

**Security note:** Access tokens and passwords must never be committed to the repository.

### 6. Docker Hub Authentication Error

**Error:** Docker Hub authentication failed with a malformed HTTP Authorization header.

**Cause:** The authentication configuration or credentials supplied to the workflow were incorrect.

**Solution:**

- Checked the Docker Hub username and access token configuration.
- Verified the GitHub Actions secrets.
- Corrected the authentication setup.
- Reran the workflow.

### 7. Kubernetes ImagePulling Issue

**Error:** The Employee application Pod remained in `ContainerCreating` while Kubernetes attempted to pull the image.

**Cause:** The image was not available in the Minikube container runtime at that time.

**Solution:**

Pulled the image locally:

```bash
docker pull bindushreen16/employee-management-system:latest
```

Loaded it into Minikube:

```bash
minikube image load bindushreen16/employee-management-system:latest
```

Updated the image pull policy to `IfNotPresent`:

```bash
kubectl patch deployment employee-app -n employee-system -p '{"spec":{"template":{"spec":{"containers":[{"name":"employee-app","imagePullPolicy":"IfNotPresent"}]}}}}'
```

Checked the Pods again:

```bash
kubectl get pods -n employee-system
```

### 8. Kubernetes Service Unreachable

**Error:** The application Service was initially unreachable.

**Cause:** The application Pod was not ready because the container image had not finished loading.

**Solution:**

- Checked the Pod status.
- Inspected the application Deployment.
- Verified the Service configuration.
- Resolved the image issue.
- Accessed the application again using the Minikube Service URL.

### 9. Kubernetes YAML Configuration Issues

**Error:** Kubernetes manifests were not applied correctly.

**Cause:** Incorrect YAML indentation and filename mismatches.

**Solution:**

- Checked the exact filename and extension.
- Corrected YAML indentation.
- Verified the resource configuration.
- Applied the manifest again.

Example:

```bash
kubectl apply -f mysql-deployment.yml
```

### 10. Kubernetes API Timeout

**Error:** Commands occasionally failed with TLS handshake timeout errors.

**Cause:** Temporary communication or performance issues between kubectl and the Kubernetes API server.

**Solution:**

- Checked Minikube status.
- Verified whether the API server was running.
- Retried the command after the cluster became responsive.

Useful commands:

```bash
minikube status
```

```bash
kubectl get nodes
```

### General Kubernetes Troubleshooting Commands

Describe a Pod:

```bash
kubectl describe pod <pod-name> -n employee-system
```

View Pod logs:

```bash
kubectl logs <pod-name> -n employee-system
```

View recent events:

```bash
kubectl get events -n employee-system --sort-by=.metadata.creationTimestamp
```

Check Deployments:

```bash
kubectl get deployments -n employee-system
```

Check Service endpoints:

```bash
kubectl get endpoints -n employee-system
```

These commands help identify image-pull problems, configuration errors, failed containers, networking issues, and resource problems.

## 12. Learning Outcomes

Through this project, I gained experience in:

- Developing backend REST APIs using Java and Spring Boot.
- Implementing CRUD operations.
- Integrating an application with MySQL.
- Building and managing Docker containers.
- Using Docker Compose for multi-container applications.
- Automating build and test activities using Jenkins and GitHub Actions.
- Publishing Docker images to Docker Hub.
- Deploying applications using Kubernetes.
- Working with Kubernetes Deployments, Pods, Services, Secrets, and PersistentVolumeClaims.
- Troubleshooting application, database, Docker, CI/CD, and Kubernetes issues.

## 13. Future Enhancements

The project can be extended with the following features:

- Develop a frontend interface for easier employee management.
- Implement user authentication and role-based access control.
- Add employee search, filtering, and pagination.
- Add employee attendance and leave management.
- Improve input validation and error handling.
- Add monitoring and centralized logging.
- Configure Kubernetes health probes and resource limits.
- Implement autoscaling and Ingress.
- Improve deployment automation with rollback support.
- Strengthen database backup and secret-management practices.

## 14. Conclusion

The Employee Management System demonstrates the development and deployment of a backend application using Java, Spring Boot, and MySQL, supported by modern DevOps tools.

The project covers the application development lifecycle, including REST API development, database integration, containerization, CI/CD automation, Docker image publishing, and Kubernetes deployment.

It provided practical experience in understanding how applications are developed, tested, packaged, deployed, and troubleshot in a DevOps environment.

---

**Project:** Employee Management System  
**GitHub:** https://github.com/bindushree-n16/employee-management-system  
**Docker Hub Image:** `bindushreen16/employee-management-system:latest`

:::
