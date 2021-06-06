Microsoft Azure Functions images are maintained [here](https://github.com/Azure/azure-functions-docker). 

To initialize a Docker file, use this command in the functions app project:
```
func init --help
func init --docker-only --worker-runtime dotnetIsolated
docker image build --tag goqur-functions .
```

Unfortunately the .NET 5.0 functions app environment still requires .NET 3.1 to run. So I had to install .NET 3.1 runtime in the Docker image:
```
RUN wget https://packages.microsoft.com/config/ubuntu/20.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
RUN dpkg -i packages-microsoft-prod.deb
RUN apt-get update
RUN apt-get -y install dotnet-sdk-3.1
```

Pass all the settings as env variables to the local image:
```
docker container run -it -p 8080:80 -e SEARCH_SVC_ENDPOINT=https://your-svs.search.windows.net -e SEARCH_SVC_API_KEY=your-key -e AzureWebJobsAzureWebJobsStorage="DefaultEndpointsProtocol=https;AccountName=your-name;AccountKey=your-key;EndpointSuffix=core.windows.net"  -e AzureWebJobsStorage="DefaultEndpointsProtocol=https;AccountName=your-name;AccountKey=your-key;EndpointSuffix=core.windows.net" goqur-functions
```

Pass all the settings as env variables to the Docker Hub registry image:
```
docker container run -it -p 8080:80 -e SEARCH_SVC_ENDPOINT=https://your-svs.search.windows.net -e SEARCH_SVC_API_KEY=your-key -e AzureWebJobsAzureWebJobsStorage="DefaultEndpointsProtocol=https;AccountName=your-name;AccountKey=your-key;EndpointSuffix=core.windows.net"  -e AzureWebJobsStorage="DefaultEndpointsProtocol=https;AccountName=your-name;AccountKey=your-key;EndpointSuffix=core.windows.net" khaledhikmat/goqur-functions:latest
```

Pass all the settings as env variables to the Docker Github Package registery image. To do so, you need to login using a PAT (Personal Access Token). Here is how:
- Create a an access token that you can use from your github account 
- github -> settings-> Developer Settings -> tokens -> Personal access tokens 
- Make sure the token has Read and/or Write access to github registry 
- Then login to the registry: `docker login docker.pkg.github.com --username <your_user_name> --password <generated_token_not_password>`
- Now pull/push to the registry should work 

```
docker login https://docker.pkg.github.com --username khaled.hikmat@gmail.com --password ********
docker container run -it -p 8080:80 -e SEARCH_SVC_ENDPOINT=https://your-svs.search.windows.net -e SEARCH_SVC_API_KEY=your-key -e AzureWebJobsAzureWebJobsStorage="DefaultEndpointsProtocol=https;AccountName=your-name;AccountKey=your-key;EndpointSuffix=core.windows.net"  -e AzureWebJobsStorage="DefaultEndpointsProtocol=https;AccountName=your-name;AccountKey=your-key;EndpointSuffix=core.windows.net" docker.pkg.github.com/khaledhikmat/goqur/goqur-functions:latest
```


