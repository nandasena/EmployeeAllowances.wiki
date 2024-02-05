Welcome to the EmployeeAllowances wiki!

**Deployment Plan**

I am planning to use the Azure Docker service to deploy the API. Please find below the action  points to complete the deployment 

* I create the Docker file with VS Docker support.
* I use Azure Cloud Shell to create the Docker image by cloning the git repo code base.
* From the Azure portal I create the container registry with the relevant resource group.
* Need to build the image by following the code
 > `Az acr build –image EmployeeAllowance/api:V1  --registry  EmployeeAllowance.azure.io  –file  EmployeeAllowance.API/Dockerfile`

After building this in azure cli  then image is available in the container registry 

Try to access the containter registry from pc CLI
Az acr login -n EmployeeAllowanceregistry
Now  pull the image to local 
Docker pull EmployeeAllowance.azure.io/ EmployeeAllowance/api:V1  
To run this image locally
Docker run -p 8080:80  EmployeeAllowance.azure.io/ EmployeeAllowance/api:V1     -e “connection string”
Create the azure  app service  to publish as docker container 
Enable the identity to access the which we created  container to access

Now need to configure the deployment  from the web app created from the app services

To keep the production SQL server connection  string I  use Azure key vault to keep connection details safe

Using the key vault configure the SQL connection string  in app service  configuration
