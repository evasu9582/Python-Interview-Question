Based on your resume, you have mentioned Microsoft Azure and Azure Key Vault, and deployed FastAPI and Streamlit microservices on Azure using Docker.&#x20;

Emme_Vasu_GenAI_and_AgenticAI (1) (1).pdf



Here is a list of Azure services you can prepare for Python Developer interviews.

## 1. Azure cloud services

| Azure service                  | Purpose                                   |
| ------------------------------ | ----------------------------------------- |
| Azure App Service              | Host Python web applications and APIs     |
| Azure Virtual Machines         | Run applications on virtual servers       |
| Azure Blob Storage             | Store documents, PDFs and files           |
| Azure Key Vault                | Store secrets, passwords and API keys     |
| Azure Functions                | Run serverless Python functions           |
| Azure Container Registry (ACR) | Store Docker images                       |
| Azure Container Apps           | Deploy containerized applications         |
| Azure Kubernetes Service (AKS) | Manage containerized applications         |
| Azure SQL Database             | Managed relational database               |
| Azure Monitor                  | Monitor application performance           |
| Application Insights           | Track errors, logs and API performance    |
| Azure DevOps                   | CI/CD pipelines and deployment automation |
| Azure API Management           | Manage and secure REST APIs               |
| Microsoft Entra ID             | Identity and access management            |

## 2. Azure services relevant to your GenAI project

| Azure service        | Purpose                               |
| -------------------- | ------------------------------------- |
| Azure OpenAI Service | Access GPT models                     |
| Azure AI Search      | Search and retrieve documents for RAG |
| Azure Blob Storage   | Store policy documents and PDFs       |
| Azure Key Vault      | Secure API keys                       |
| Azure Container Apps | Deploy FastAPI and Streamlit services |
| Azure Monitor        | Monitor application health            |

These are relevant services to learn, not all confirmed as services you used in your project.

## 3. Interview answer: Which Azure services have you used?

You can say:

"I have worked with Microsoft Azure for deploying Python-based applications. I used Azure Key Vault for securely managing secrets and API keys. I deployed FastAPI and Streamlit microservices using Docker containers on Azure. I also worked with cloud-based application deployment and CI/CD concepts."

Only mention Azure services you actually worked with.

## 4. Important interview questions

### Azure Interview Questions – Simple Answers

#### 1. What is Microsoft Azure?
Microsoft Azure is a cloud computing platform provided by Microsoft. It offers services for hosting applications, storage, databases, networking and AI.

#### 2. What is Azure App Service?
Azure App Service is a Platform as a Service (PaaS) used to host web applications and REST APIs without managing servers.

#### 3. What is Azure Blob Storage?
Azure Blob Storage is an object storage service used to store unstructured data such as PDFs, images, videos and documents.

#### 4. What is Azure Key Vault?
Azure Key Vault is used to securely store and manage secrets, passwords, API keys, certificates and encryption keys.

#### 5. What is Azure Functions?
Azure Functions is a serverless computing service used to execute code based on events without managing infrastructure.

#### 6. What is Azure Container Registry?
Azure Container Registry (ACR) is a private Docker image registry used to store and manage container images.

#### 7. What is the difference between Azure App Service and Azure Virtual Machines?
Azure App Service is a managed platform where Microsoft handles the infrastructure. Azure Virtual Machines provide more control over the operating system and server configuration.

#### 8. How do you deploy a FastAPI application on Azure?
First, I containerize the FastAPI application using Docker, push the image to Azure Container Registry, and deploy it using Azure App Service or Azure Container Apps.

#### 9. How do you store environment variables and secrets in Azure?
I use App Service application settings for environment variables and Azure Key Vault for sensitive information such as passwords and API keys.

#### 10. How do you monitor an application deployed on Azure?
I use Azure Monitor and Application Insights to track application logs, errors, performance and request response times.

My recommendation: Prepare Azure App Service, Blob Storage, Key Vault, Docker, Azure Container Registry and CI/CD first. These are particularly relevant to your Python backend and cloud deployment experience.


--------------------------------------------------------------------------------------------
## GCP ## GCP CLOUD ## GCP ## GCP ## GCP ## GCP ## GCP ## GCP ## GCP ## GCP ## GCP
--------------------------------------------------------------------------------------------

For Generative AI applications using Google Cloud Platform (GCP), these are the important services to know for Python Developer and GenAI Engineer interviews.

## 1. Important GCP services for GenAI

| GCP service                    | Purpose                                            |
| ------------------------------ | -------------------------------------------------- |
| Vertex AI                      | Build, train and deploy Generative AI applications |
| Vertex AI Gemini API           | Access Gemini LLM models                           |
| Vertex AI Agent Builder        | Build AI agents and conversational applications    |
| Vertex AI Vector Search        | Store and retrieve vector embeddings               |
| Cloud Storage                  | Store PDFs, documents and files                    |
| Cloud Run                      | Deploy FastAPI and Python applications             |
| Cloud Functions                | Run event-driven serverless functions              |
| BigQuery                       | Store and analyze large datasets                   |
| Cloud SQL                      | Managed relational database                        |
| Secret Manager                 | Securely store API keys and passwords              |
| Cloud Logging                  | Collect application logs                           |
| Cloud Monitoring               | Monitor application performance                    |
| Artifact Registry              | Store Docker images                                |
| Google Kubernetes Engine (GKE) | Deploy and manage containers                       |
| Pub/Sub                        | Build asynchronous messaging pipelines             |
| Document AI                    | Extract structured information from documents      |

## 2. GCP services used in a RAG application

For example, imagine building a GenAI application that answers questions from insurance policy documents.

[Retrieval Augmented Generation (RAG) On Google Cloud | by Brett DiDonato | Zencore Engineering | Medium](https://images.openai.com/static-rsc-4/vAH0DkZ73qhlHy9F9xQuskdjhCyq65gszKxRCp5dhKhj654ZQGYTuRfBrfkfiGwjgbfmY1kebq9vAG0yZ-HOw1F92unvyfkh6e1viPLJq1bP8a4cF1s83j3E5-m2ZyjxLg6dxbNRoWAP-cISQkVEvUPL7DXW1x1MGdEFyQ0Vjs8?purpose=inline)

[medium.com](https://medium.com/zencore/retrieval-augmented-generation-rag-on-google-cloud-ba58707c7b57?utm_source=chatgpt.com)

| Step | GCP service             | Purpose                                  |
| ---- | ----------------------- | ---------------------------------------- |
| 1    | Cloud Storage           | Upload insurance PDF documents           |
| 2    | Document AI             | Extract text from documents, if needed   |
| 3    | Vertex AI Embeddings    | Convert text into vectors                |
| 4    | Vertex AI Vector Search | Retrieve relevant document chunks        |
| 5    | Vertex AI Gemini        | Generate answers using retrieved context |
| 6    | Cloud Run               | Host FastAPI REST APIs                   |
| 7    | Secret Manager          | Store API keys and secrets               |
| 8    | Cloud Logging           | Monitor errors and application logs      |

## 3. Important services to understand

[Vertex AI - Accede, entrena, implementa y gestiona modelos ML](https://images.openai.com/static-rsc-4/RMFBGDKpwmE_QDbnIQawYRL1VLK7p8mYCGFpqg5sSUWoRJISMVF9goraEBPJVhPTTTrP1ueTTgCAjTbrxlFKbgjawnfCcwQebcqltxLXRL9UXeNl-qarIljzcYxblFq8K9xmGvh7PLGVMYJPpguoBQNoq_HfxChgzyLfPTLP_ik?purpose=inline)

### 1. Vertex AI

Used to access Gemini models, embeddings, model deployment and AI development tools.

[Google Cloud Run Logo PNG Vector (SVG) Free Download](https://images.openai.com/static-rsc-4/4p3Nno3n-dxPhIuvWN9VgdAs5mRpDYjlxMLBUh-jH3VvXQKc44dIVwILwRj6nWXdlgyydfWOsyXknWb_If1NzWmqoCPE21dxIsFelO83eBzuMSXrl3nqWKKyKqTCML-f6uBrAeAOCOnMOx5_CHjSK8L_ZHyHOT8DO8xU7Rq7r8s?purpose=inline)

### 2. Cloud Run

Used to deploy Dockerized FastAPI and Flask applications without managing servers.

[What is  Google Storage Bucket? Docs, Demo and How to Deploy   | Shakudo](https://images.openai.com/static-rsc-4/ixpt4sQ78F1KBmaVlgN9mHGPJ_STDhY7RqIkKphCgILMOel_1e3W0bi85BotaSayFYYsu7ZG2vmhxC6McAQZ4kiMWOykp4v8Zg9uiREhAyEu9pEM9ipx0QPRlUA_v18-sQA6OdrwNWPHu8yfWLaXSVa1P9COIDgcFi9XtGqte58?purpose=inline)

### 3. Cloud Storage

Used to store PDFs, documents, images and other files.

[How to Store Sensitive Data on GCP: Secret Manager | by Juan Guillermo Gómez Torres | Google Developer Experts | Medium](https://images.openai.com/static-rsc-4/UFIfeQyO1H1M3XPfPsns5s0zwA_4QtJPgCF9sGX3n8tSc3FI_rB-Cwx-lQ9Nok1Evwnhy3rj2RKaF3HuTez617UcUZD4rMhHelCcENgGJkftTomcL5u0kdHYbeU3xdCSc74OdmG-aZlkXlXhADYtChDnY_oldUO2KzwZTZ44ONQ?purpose=inline)

### 4. Secret Manager

Used to securely manage API keys, credentials and passwords.

[Google Cloud Pub Sub Logo PNG Vector (SVG) Free Download](https://images.openai.com/static-rsc-4/9q0L32DkivDe5sDw5sVuZ1CeQmOhYeTfP1p9jN5ffyGjTcQcGBVAQedqJDOpxS7aeDmHiDJP0n-7DRUo5ztIoXlq4t9xhGjWPG7gpWJLbp_s8SPibviIqTHW1jJeq7YNAclVz6_oZH_FxQpbrccQ7-B4ZyLL4ibWCAdwFsgGPD4?purpose=inline)

### 5. Pub/Sub

Used for asynchronous communication between services.

## 4. Interview answer: Which GCP services are used in GenAI?

"I have knowledge of Google Cloud services used for building Generative AI applications. Vertex AI is used to access Gemini models and generate embeddings. Cloud Storage is used to store documents. Vertex AI Vector Search is used for semantic search and retrieval. Cloud Run is used to deploy Python FastAPI applications. Secret Manager is used to manage API keys securely, and Cloud Logging is used for monitoring."

Only say you have hands-on experience with services you have actually used.

## 5. Important GCP interview questions

### GCP GenAI Interview Questions – Simple Answers

#### 1. What is Vertex AI?
Vertex AI is a Google Cloud platform used to build, train, deploy and manage machine learning and Generative AI applications.

#### 2. What is the difference between Vertex AI and Gemini?
Vertex AI is the platform used to build and manage AI applications, whereas Gemini is Google's family of Generative AI models that can be accessed through Vertex AI.

#### 3. What is Cloud Run?
Cloud Run is a serverless platform used to deploy and run containerized applications such as Python FastAPI and Flask APIs without managing servers.

#### 4. What is the difference between Cloud Run and GKE?
Cloud Run is a fully managed serverless container platform, whereas GKE (Google Kubernetes Engine) is used to manage and orchestrate containers using Kubernetes.

#### 5. What is Vertex AI Vector Search?
Vertex AI Vector Search is a service used to store, index and search vector embeddings based on semantic similarity. It is useful for RAG applications.

#### 6. How do you build a RAG application using GCP?
I store documents in Cloud Storage, generate embeddings using Vertex AI, retrieve relevant chunks using Vector Search, and pass the retrieved context to Gemini to generate answers.

#### 7. How do you deploy FastAPI on Cloud Run?
First, I create a Dockerfile for the FastAPI application, build the Docker image, push it to Artifact Registry and deploy it to Cloud Run.

#### 8. What is Google Cloud Storage?
Google Cloud Storage is an object storage service used to store files such as PDFs, images, videos and documents.

#### 9. How do you manage API keys in GCP?
I use Google Cloud Secret Manager to securely store and manage API keys, passwords and other sensitive credentials.

#### 10. What is the difference between Pub/Sub and Cloud Functions?
Pub/Sub is a messaging service used for asynchronous communication between applications, whereas Cloud Functions is a serverless compute service used to execute code in response to events.

## 6. Quick revision: Azure vs GCP

| Requirement           | Azure                           | GCP                     |
| --------------------- | ------------------------------- | ----------------------- |
| GenAI platform        | Azure AI Foundry / Azure OpenAI | Vertex AI               |
| LLM                   | Azure OpenAI models             | Gemini                  |
| Vector search         | Azure AI Search                 | Vertex AI Vector Search |
| File storage          | Blob Storage                    | Cloud Storage           |
| Serverless containers | Container Apps                  | Cloud Run               |
| Secrets               | Key Vault                       | Secret Manager          |
| Container images      | Azure Container Registry        | Artifact Registry       |
| Monitoring            | Application Insights            | Cloud Monitoring        |

My recommendation: Focus first on Vertex AI, Gemini, embeddings, Vector Search, Cloud Storage and Cloud Run. These are the most relevant concepts for explaining a RAG-based insurance document processing application in a GenAI interview.