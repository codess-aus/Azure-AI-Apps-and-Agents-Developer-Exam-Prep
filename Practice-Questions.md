You are deploying an Azure OpenAl in Foundry Models service. 
You plan to use your own data in the models you will deploy. 
You need to ensure that the model can index your data sources. 
Which additional Azure service should you deploy? 

A. Azure Al Search 
e This answer is correct 
O 
B. Content Moderator 
O This answer is incorrect 
C) C Language 
O This answer is incorrect 
O 
D. Personalizer 
O This answer is incorrect 
Azure OpenAl on your data enables developers to use supported Al chat models that can reference specific sources of information 
to ground the response. Adding this information allows the model to reference both the specific data provided and its pretrained 
knowledge to provide more effective responses. Azure OpenAl on your data utilizes the search ability of Azure Al Search to add the 
relevant data chunks to a prompt. 
Azure OpenAl on your data still uses a stateless API to connect to the model, which removes the requirement of training a custom 
model with your data and simplifies the interaction with the Al model. Cognitive Search first finds the useful information to answer 
the prompt, and Azure OpenAl forms the response based on that information. 
Develop a RAG-based solution with your own data using Azure Al Foundry - Training_l Microsoft Learn 
What are Azure Al services? - Azure Al services I Microsoft Learn 

You are building a mobile app that will enable users to scan street signs and will read out the text on the sign. 
You need to recommend a service to use. The solution must minimize development effort. 
Which service should you recommend? 
A. Azure Vision in Foundry Tools 
e This answer is correct 
O 
B. Azure Al Custom Vision 
O This answer is incorrect 
O 
C. Azure Face in Foundry Tools service 
O This answer is incorrect 
O 
D. Azure Document Intelligence in Foundry Tools 
'This answer is incorrect 
Azure Vision in Foundry Tools is the only service which can achieve the desired result. 
Azure Al Custom Vision and Azure Al Face do not offer OCR. Azure Document Intelligence in Foundry Tools is designed for 
documents, but not images. 
OCR - Optical Character Recognition - Azure Cognitive Services I Microsoft Learn 
Read Text in Images and Documents with the Computer Vision Service - Training_l Microsoft Learn 

You have a Microsoft Foundry project that is associated with a Foundry resource named Resourcel in the East US Azure region. 
You plan to deploy the gpt-40 model with a deployment name of Deploymentl. An application will call the deployment by using an 
OpenAl VI -compatible API. 
You need to configure the deployment type, model version policy, and application request to meet the following requirements: 
• Use pay-as-you-go throughput, and allow inference data to be processed in any Azure region. 
• Automatically move to the platform's new default model version when it is released, and ensure the application request 
targets the deployment. 
How should you configure the deployment and request? To answer, select the appropriate options in the answer area. 
NOTE: Each correct selection is worth one point. 
Answer Area 
Deployment type: 
Version policy and request parameter: 
Global Standard 
Upgrade once the new default version becomes available; model: Deployment1


Rationale: 
Global Standard is correct because it provides pay-as-you-go throughput and allows inference data to be processed in any Azure 
region. The version policy must upgrade once the new default version becomes available, and the OpenAl v I-compatible request 
must use the deployment name, Deployment 1, in the model parameter. Global Batch is for asynchronous batch processing rather 
than standard inference requests, Regional Provisioned uses reserved capacity, and Standard keeps processing in the deployment 
region. The other version policy and request parameter combinations either do not upgrade when the new default version is 
released or target the model name, resource name, or a manual upgrade workflow instead of the deployment. 

you have a retrieval-augmented generation (RAG) application that answers product support questions. 
the retrieval pipeline ingests PDF and HTML files, chunks the content, stores the chunks with metadata, and updates Azure Al 
search indexes. A labeled retrieval evaluation set runs after each pipeline release. 
you need to create a monitoring dashboard for the retrieval pipeline. The dashboard must track the following: 
• Data ingestion quality. 
• Relevance performance. 
which signals should you add to each dashboard section?? To answer, drag the appropriate signals to the correct dashboard 
sections. Each signal may be used once, more than once, or not at all. You may need to drag the split bar between panes or scroll to 
view content. 
Signals 
Chunk overlap token count 
Source availability by index 
• Pipeline update success status 
• Embedding vector dimension count 
Validation failure rate over time 
:• Routing classifier confidence score 
Retrieval evaluation score on a labeled query set 
Answer Area 
Data ingestion quality: 
Relevance performance: 
validation failure rate over time 
Retrieval evaluation score on a labeled query set 

