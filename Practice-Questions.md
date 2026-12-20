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

