## Deploy Azure Self‐hosted agent using Dockerfile

### STEP 1: Create and Generate a Personal Access Token (PAT)
* Click on your profile picture in the top-right corner.

![image](https://github.com/user-attachments/assets/2865d989-6ffd-48ed-9df8-9ca37cf702b1)
* Under Personal Access Tokens, click on New Token.
* Provide a name for the token, Click Create.

![image](https://github.com/user-attachments/assets/663ff781-3254-4d86-ae3b-b5073cc7d6d7)
* Copy the token and save it on notepad,it will be used later in steps.

![image](https://github.com/user-attachments/assets/70402f57-ad9d-4a1a-bf97-cffa3f234faf)
### STEP 2: Create a Dockerfile
* Create a agent folder and open on VScode,in that folder create dockerfile and start.sh file.
* Reference - https://learn.microsoft.com/enus/azure/devops/pipelines/agents/docker?view=azure-devops

![image](https://github.com/user-attachments/assets/b690d430-1e4a-4639-abc5-f0ba1409836b)
![image](https://github.com/user-attachments/assets/4786f128-6d1a-45e1-82e6-d7e607b13834)
### STEP 3: Build the Docker Image
* Open a terminal in the directory where your Dockerfile is located and run docker build -t azure-agent . command.
* This will create a Docker image name azure-agent.

![image](https://github.com/user-attachments/assets/39b63126-0568-4012-9de1-9c8e18a3e598)
### STEP 4: Run the Docker Container
*     docker run -e AZP_URL=”https://dev.azure.com/kritishjangir777/”
      -e AZP_TOKEN="v5hmol7p5tp3raarts5e3cjpg3va6tpcla3yzsago36qpl3phcga"
      -e AZP_POOL="Demo-agent"
      -e AZP_AGENT_NAME="Demo-agent77"
      --name "Demo-agent-container" azure-agent command.
* Provide configuration Details:
  1. Server URL -> AZP_URL
  1. Personal access token -> AZP_TOKEN
  1. Agent pool name -> AZP_POOL
  1. Agent name -> AZP_AGENT_NAME
* This will start the Docker container and automatically run the self-hosted agent in azure develops.

![image](https://github.com/user-attachments/assets/38770b70-d99f-4b64-99a8-e9d16f8f674e)
![image](https://github.com/user-attachments/assets/c74a4ed8-e2a3-4e98-9fbf-6d88ada1f0f0)
### STEP 5: Verify Agent in Azure Deveops
* Azure DevOps → Organization Settings → Agent Pools
* Select your agent pool (Demo-agent)
* Demo-agent77 is created and online , availabe to run pipeline.

![image](https://github.com/user-attachments/assets/e0cd8991-3c32-423d-a402-33b621c514ab)
