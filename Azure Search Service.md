- Azure Search supports two modes [push and pull](https://docs.microsoft.com/en-us/azure/search/search-what-is-data-import):
    - The push model, while flexible, does not allow for external processing (or enrichment).
    - Only pull model indexers supports enrichment.
- When we import data via the portal, it analyzes the storage blob and creates it own index. The index created by the `manager` cannot be used.
- Adding a new `Skill` using the `Skillsets` requires that we did the import via the portal
- There is something wrong with the CSV parsing! It is not understanding the Collection...very unfortunate. I posted an issue in [SFO](https://stackoverflow.com/questions/67688233/how-to-import-from-csv-into-a-collection-of-strings)...no answer.
- Due to the above issues, I opted to create the search index programatically and use the push method to create documents

