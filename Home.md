Welcome to the EmployeeAllowances wiki!

### **Deployment Plan**

I am planning to use the Azure Docker service to deploy the API. Please find below the action  points to complete the deployment 

* I create the Docker file with VS Docker support.
* I use Azure Cloud Shell to create the Docker image by cloning the git repo code base.
* From the Azure portal I create the container registry with the relevant resource group.
* Need to build the image by following the code
 > `Az acr build –image EmployeeAllowance/api:V1  --registry  EmployeeAllowance.azure.io  –file  EmployeeAllowance.API/Dockerfile`

* After building this in Azure CLI the image is available in the container registry.

* Try to access the container registry from PC CLI
> `Az acr login -n EmployeeAllowanceregistry`
* Now pull the image to the local Docker desktop.
> `Docker pull EmployeeAllowance.azure.io/ EmployeeAllowance/api:V1 ` 
* To run this image locally for test purposes.
> `Docker run -p 8080:80  EmployeeAllowance.azure.io/ EmployeeAllowance/api:V1 -e _“connection string”_`
* Create the Azure app service  to publish as a docker container 
* Enable the identity access to grant the access to container to deploy in app service. 
* Need to add configuration for the deployment from the web app created from the app services _Eg:- Connection string, Upload file path_
* To keep safe the production SQL server connection string I use Azure key vault.
* Using the key vault configure the SQL connection string  in-app service  configuration

**Now good to go** 👌

**As long-term maintenance and following an agile process**

* I will implement the Azure CI/CD build pipeline and release pipeline to automate deployments.

