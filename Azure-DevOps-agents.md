## Agents

In Azure DevOps, an agent is a piece of software that runs jobs in your pipeline. Agents are responsible for executing the steps defined in the pipeline, such as compiling code, running tests, deploying applications.These agents allows you to implement continuous integration (CI) and continuous delivery (CD).

## Types Of Agents
There are two types of agents in Azure DevOps:

* Microsoft-Hosted Agents:
 Managed by Microsoft, with no need to set up anything. They come ready with many tools, and you just run your tasks on them.
* Self-Hosted Agents:
 You manage these on your own servers or cloud. You can install any special tools you need and have more control.

## How Do we Deploy Azure Self-hosted Agents
### STEP 1: Create and Generate a Personal Access Token (PAT)
* Click on your profile picture in the top-right corner.

![image](https://github.com/user-attachments/assets/e916f728-0ec8-4655-829c-e28b8fa6a30b)
* Under Personal Access Tokens, click on New Token.
* Provide a name for the token, Click Create.

![image](https://github.com/user-attachments/assets/f1b6164c-5954-4bd1-94d8-51345cf3c79e)
* Copy the token and save it on notepad,it will be used later in steps.

![image](https://github.com/user-attachments/assets/1fd3fab7-6637-4e86-ae13-5387e3a6c895)
### STEP 2: Create an Agent Pool
* Go to the Azure DevOps portal, in the bottom-left corner, click on organization Settings.

![image](https://github.com/user-attachments/assets/4174f3eb-3316-4bd8-89e9-13ce0cd2f835)
* In the left-hand menu, under Pipelines, click on Agent Pools.
* Click on Add Pool.

![image](https://github.com/user-attachments/assets/4332c197-e529-4f2a-8453-c019b836bc25)
![image](https://github.com/user-attachments/assets/b8df4ce1-21a1-4f99-852e-ec5d24eb3a26)
* Provide a name for the agent pool.
* Click Create.

![image](https://github.com/user-attachments/assets/5f030585-275e-48ba-9c90-fbbad6ef4eab)
### STEP 3: Download and Configure the Agent
* Select the agent pool you created.
* Click New Agent.
* Choose your operating system (Windows, macOS, or Linux).

![image](https://github.com/user-attachments/assets/791ebfee-7eb6-4641-bc15-132d09067923)
* Download the agent package.

![image](https://github.com/user-attachments/assets/3251f28c-93ae-42d1-a741-0559675a3934)
* Extract the downloaded agent files to a directory ( c:/agent on Windows).

![image](https://github.com/user-attachments/assets/9a51c7ad-a67f-4b84-84e1-b3b0a1e78b3e)
### STEP 4: Configure the Agent
* Open a command prompt (Windows) and navigate to the directory where the agent files were extracted.
* Run
*     .\config.cmd

![image](https://github.com/user-attachments/assets/7749fe94-c6f9-4c91-add3-ff52c703b3e3)
* Provide configuration Details:
1. Server URL
1. Personal Access Token
1. Agent pool name that we created earlier(Demo-agent)
1. Agent name
* At last run 
*     .\run.cmd 

![image](https://github.com/user-attachments/assets/e7e9786a-5858-4be5-9709-292b2b35bb28)
### STEP 5: Verify the Agent
* Azure DevOps → Organization Settings → Agent Pools
* Select your agent pool (Demo-agent).

![image](https://github.com/user-attachments/assets/fc33c093-3cfb-47bd-99b5-50d9d3c7e4c6)

