# Kaiburr Assessment - Task 2: Kubernetes Deployment

This repository contains the code and configuration files for deploying the Java REST API (from Task 1) and MongoDB into a Kubernetes cluster. The application's "execute" endpoint has been modified to programmatically create Kubernetes pods to run the specified shell commands.

---

## How to Run

### Prerequisites
* Docker Desktop installed with Kubernetes enabled.
* `kubectl` command-line tool configured to connect to your local cluster (Docker Desktop does this automatically).
* Java JDK and Maven (for building the image locally if needed).

### Steps

1.  **Build the Docker Image:**
    Navigate to the project's root directory (where the `Dockerfile` is) in your terminal and run:
    ```bash
    docker build -t task-api-app .
    ```

2.  **Deploy to Kubernetes:**
    Apply the Kubernetes manifests in the following order:
    ```bash
    # Deploy MongoDB (StatefulSet, Service, PersistentVolumeClaim)
    kubectl apply -f mongo-deployment.yaml

    # Deploy RBAC rules (ServiceAccount, Role, RoleBinding)
    kubectl apply -f rbac.yaml

    # Deploy the Java Application (Deployment, Service)
    kubectl apply -f task-api-deployment.yaml
    ```

3.  **Check Pod Status:**
    Wait for both the MongoDB and the application pods to be in the `Running` state:
    ```bash
    kubectl get pods -w
    ```
    Press `Ctrl + C` once both pods are running.

4.  **Access the Application:**
    The application service is exposed using a `NodePort`. You can access the API at:
    `http://localhost:30001`

---

## Screenshots

**Note:** All screenshots include my device name ("Bhavesh-Dell-G15") and the system date/time, as required.

### 1. Kubernetes Pods Running
This screenshot shows the output of `kubectl get pods`, confirming that both the `mongo-deployment` and `task-api-deployment` pods are running successfully.

*(Drag and drop your `kubectl get pods` screenshot here)*

### 2. Application Endpoint Test (Execute Command via Pod)
This screenshot shows a `PUT` request to the `/tasks/{id}/execute` endpoint using Postman. The `200 OK` response includes the output `"Hello from inside a Kubernetes pod!\n"`, demonstrating that the application successfully created a pod, ran the command, and retrieved the logs.

# Kaiburr Assessment - Task 2: Kubernetes Deployment

This repository contains the code and configuration files for deploying the Java REST API (from Task 1) and MongoDB into a Kubernetes cluster. The application's "execute" endpoint has been modified to programmatically create Kubernetes pods to run the specified shell commands.

---

## How to Run

### Prerequisites
* Docker Desktop installed with Kubernetes enabled.
* `kubectl` command-line tool configured to connect to your local cluster (Docker Desktop does this automatically).
* Java JDK and Maven (for building the image locally if needed).

### Steps

1.  **Build the Docker Image:**
    Navigate to the project's root directory (where the `Dockerfile` is) in your terminal and run:
    ```bash
    docker build -t task-api-app .
    ```

2.  **Deploy to Kubernetes:**
    Apply the Kubernetes manifests in the following order:
    ```bash
    # Deploy MongoDB (StatefulSet, Service, PersistentVolumeClaim)
    kubectl apply -f mongo-deployment.yaml

    # Deploy RBAC rules (ServiceAccount, Role, RoleBinding)
    kubectl apply -f rbac.yaml

    # Deploy the Java Application (Deployment, Service)
    kubectl apply -f task-api-deployment.yaml
    ```

3.  **Check Pod Status:**
    Wait for both the MongoDB and the application pods to be in the `Running` state:
    ```bash
    kubectl get pods -w
    ```
    Press `Ctrl + C` once both pods are running.

4.  **Access the Application:**
    The application service is exposed using a `NodePort`. You can access the API at:
    `http://localhost:30001`

---

## Screenshots

**Note:** All screenshots include my device name ("Bhavesh-Dell-G15") and the system date/time, as required.

### 1. Kubernetes Pods Running
This screenshot shows the output of `kubectl get pods`, confirming that both the `mongo-deployment` and `task-api-deployment` pods are running successfully.

<img width="1918" height="1078" alt="4" src="https://github.com/user-attachments/assets/be0bea5d-feea-491f-b5dc-6a652942eeac" />

### 2. Application Endpoint Test (Execute Command via Pod)
This screenshot shows a `PUT` request to the `/tasks/{id}/execute` endpoint using Postman. The `200 OK` response includes the output `"Hello from inside a Kubernetes pod!\n"`, demonstrating that the application successfully created a pod, ran the command, and retrieved the logs.

<img width="1918" height="1078" alt="1" src="https://github.com/user-attachments/assets/761ce3ba-1bb6-4f29-ba40-41300652a78e" />
<img width="1918" height="1078" alt="3" src="https://github.com/user-attachments/assets/275b7561-e3b6-460b-97a4-5625a76d965f" />

