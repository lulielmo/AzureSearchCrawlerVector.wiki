Open up your Azure OpenAI service in Azure AI Foundry Portal.

Navigate to Shared Resources --> Deployments and in the blue drop down control select Distribute base model.
![{9FC42E21-BDC5-43E2-A145-AAB69577525D}](https://github.com/user-attachments/assets/d5e46cd8-6c15-4a51-ade8-823104a7aaec)

![{1344BED2-CCF8-42C8-80F4-5626040B91F1}](https://github.com/user-attachments/assets/482e645c-8d82-4e1f-bb07-c6cafc9cc30f)


Search for text-embedding and select one of the models shown. At the time of writing I'm using the model text-embedding-3-large
![{A46F40EB-1482-433C-ACD7-A330C758E1A3}](https://github.com/user-attachments/assets/7a660454-6a55-4d5c-8711-81163cf11210)

Click Confirm to lauch the deployment settings dialog.

Enter a name for the deplyment. I usually leave the default name but append a reference to the usage schenario to the end. In this example _**text-embedding-3-large-custservicebot**_

I usually go with these settings:

![{0BF31B5E-0138-44EC-9BCC-6C29A4F6F289}](https://github.com/user-attachments/assets/7b1e7a7b-c8bd-4512-a7ca-e23dc54c9587)

Press the deploy button to finish.