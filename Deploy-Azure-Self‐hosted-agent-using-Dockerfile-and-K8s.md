## To Deploy Agent we use Minikube and Docker Hub (Container Registry)

### What is Docker Hub?
Docker Hub is a cloud-based repository service where developers can store, share, and manage Docker container images. It serves as a centralized platform for distributing and collaborating on Docker images, much like a code repository but specifically for containerized applications.

### Docker Hub Commands:

1. Login to Docker Hub: To push or pull private images, you need to log in to Docker Hub using the CLI
*        docker login

1. Pull an Image: You can download (pull) images from Docker Hub to your local machine using the Docker CLI. For example:
*        docker pull nginx


1. Tagging Images: Before pushing, you need to tag the image with your Docker Hub username and repository name:
*       docker tag <local-image> <username>/<repository>:<tag>


1. Push an Image: You can push images to Docker Hub, making them available for others (or for your own use across machines):
*        docker push <username>/<image-name>



### What is minikube?
Minikube is a tool that sets up a local, single-node Kubernetes cluster on your computer. It allows you to run a Kubernetes environment for development, testing.

### Why Do We Use Minikube?
We use Minikube because it provides a lightweight, easy-to-use Kubernetes environment for local development.

* Minikube is easy to install and set up. You can spin up a Kubernetes cluster on your local machine with a single command: minikube start.
* Minikube allows you to allocate resources (CPU, memory) according to your local machine's capacity, making it a lightweight.
* You can use Minikube to test your CI/CD pipeline configurations and deployment.

Minikube Installation - https://minikube.sigs.k8s.io/docs/start/?arch=%2Fwindows%2Fx86-64%2Fstable%2F.exe+download

### Minikube Commands

1. Starting a cluster:
*        minikube start

1. Deploying Applications: You can use regular kubectl commands with Minikube. For example:
*        kubectl apply -f my-app.yaml

1. List Pods:To list all pods in the default namespace:
*        kubectl get pods

1. To list all pods in a specific namespace:
*        kubectl get pods -n <namespace>

## How Do we Deploy Azure Self‐hosted agent using Dockerfile and K8s:

### STEP 1: Create and Generate a Personal Access Token (PAT)
* Click on your profile picture in the top-right corner

![image](https://github.com/user-attachments/assets/ffd9bc0c-8c3a-4446-b21d-1e60e28e6852)
* Under Personal Access Tokens, click on New Token.
* Provide a name for the token, Click Create.

![image](https://github.com/user-attachments/assets/72f44830-2b46-48d9-a012-0d2139df2bd6)
* Copy the token and save it on notepad,it will be used later in steps.

![image](https://github.com/user-attachments/assets/7aa5ec12-f41d-4698-8047-e3fcbe648872)
### STEP 2: Create a Dockerfile
* Create a agent folder and open on VScode,in that folder create dockerfile and start.sh file.
* Reference - https://learn.microsoft.com/enus/azure/devops/pipelines/agents/docker?view=azure-devops

![image](https://github.com/user-attachments/assets/d0e06611-80f6-4925-bbf3-c8c133b78d32)
![image](https://github.com/user-attachments/assets/8803026a-4ee4-4f03-bad5-599a56a4b4f2)
### STEP 3: Build the Docker Image
* Open a terminal in the directory where your Dockerfile is located and run 
*        docker build -t azure-agent .
* This will create a Docker image name azure-agent.

![image](https://github.com/user-attachments/assets/36f6ca03-7ac6-4eba-a4e2-57ab2cc69479)
### STEP 4: Push the Docker Image to a Container Registry
* Login to docker hub
* Run Command
*        docker login
* Run Command
*        docker image tag azure-agent kritish7777/azure-agent
* Run Command
*        docker push kritish7777/azure-agent

![image](https://github.com/user-attachments/assets/80c6621e-4ea3-421c-a6ab-ade76f4ee702)
### STEP 5: Create a Kubernetes Deployment for the Self-Hosted Agent
* Create agents.yaml file

![image](https://github.com/user-attachments/assets/b4aa57aa-ea6f-486b-8d99-74c5c3179675)
### STEP 6: Deploy the Azure DevOps Agent on Kubernetes
* Run Command
*       kubectl apply -f agents.yaml

![image](https://github.com/user-attachments/assets/61c4cbd8-fd94-4742-9377-963c2cbef001)
### STEP 7: Verify the Deployment
* Check if the pod is running
* Run Command
*       kubectl get pods –n demo-agent
### STEP 8: Verify Agent in Azure Deveops
* Azure DevOps → Organization Settings → Agent Pools
* Select your agent pool (Demo-agent)
* Demo-agent777 is created and online

![image](https://github.com/user-attachments/assets/84320d6c-461f-43e0-b3d8-b1ac0b5680ed)
