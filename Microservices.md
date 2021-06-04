## Microservices

Initially, the following will be implemented:
- Several Azure Functions: 
    - `Parser`: triggers on storage blob change, read the CSV file, parses it and qneueues its content in chunks to the `Indexer` 
    - `Indexer`: triggers on storage queue to process ayah documents and indexes them in an Azure search service. Document enrichment is limited to nouns and concepts translation for now:
        - If the Arabic nouns (or concepts) collection is populated but the English one is empty, then auto-translate the Arabic entities to English
        - If the English nouns (or concepts) collection is populated and the Arabic one is empty, then auto-translate the English entities to Arabic
        - If both Arabic and English collections are populated, then do not apply any translation
    - `Explorer`: provides REST Endpoints to clients to interact with the clients
- Exploration client:
    - [Azure search generator](http://azsearchstore.azurewebsites.net/azsearchgenerator/index.html) to produce a static site to expriment with content exploration. This can be customized a little as described [here](https://jj09.net/cognitive-search-azure-search-with-ai/) 
    - wix.com
    - Azure Static Web Apps to deploy the statically generated site
    - Flutter, MAUI or Blazor
    - Etc 

