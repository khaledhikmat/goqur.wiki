There are several Github actions:

| ACTION | STATUS | TRIGGER | DESCRIPTION |
| :--- | :---: | :---: | :--- |
| create-az-resources | ✅ | MANUAL| Create Azure resource group, storage and search service |
| delete-az-resources | ✅ | MANUAL | Destruct Azure resources created by `create-az-resources` |
| create-release | ✅ | PUSH a TAG | Create a `goqur` release, create and publish a `goqur` Docker image to Gitlab Package Repository  |
| publish-2-docker-hub | ✅ | PUSH to a master branch  | Create and publish a `goqur` Docker image to Docker Hub |
| publish-2-github-pkg | ✅ | MANUAL  | Create and publish a `goqur` Docker image to Gitlab Package Repository |
| upload-ayahs-csv | ✅ | MANUAL  | Prepares the source Ayahs data source CSV and uploads to storage  |
