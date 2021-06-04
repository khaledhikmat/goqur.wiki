## .NET 5

*Custom handlers are a thing in Functions. This source code has an [example](golang/server.go) in Go. But obviously it makes more sense to use C# for this purpose since the client SDKs are much richer.*

- Experiment with custom handlers using Go in Azure Functions to expose  `goqur` REST endpoints.
- Investigate these existing Quran APIs [https://quran.api-docs.io/v3/verses](https://quran.api-docs.io/v3/verses), [https://alquran.cloud/api](https://alquran.cloud/api) and [http://docs.globalquran.com/Tutorials](http://docs.globalquran.com/Tutorials).
- Azure Search supports two modes [push and pull](https://docs.microsoft.com/en-us/azure/search/search-what-is-data-import):
    - The push model, while flexible, does not allow for external processing (or enrichment).
    - Only pull model indexers supports enrichment. 
- A parser triggers on the blob storage file to parse the CSV and update the index.
- Enrich manually using 3rd party translation API
- When we import data via the portal, it analyzes the storage blob and creates it own index. The index created by the `manager` cannot be used.
- Adding a new `Skill` using the `Skillsets` requires that we did the import via the portal
- There is something wrong with the CSV parsing! It is not understanding the Collection...very unfortunate. I posted an issue in [SFO](https://stackoverflow.com/questions/67688233/how-to-import-from-csv-into-a-collection-of-strings)...no answer.
- The CSV file that is saved from Excel does not contain double-quotes on every field.
- Remember to disable the function app function to debug locally so it will not listen in the same blob storage
- .NET5 is not supported in all bindings and definitely it does not work with duarable functions. This is a sample out-of-process function app that shows how to inject [https://github.com/Azure/azure-functions-dotnet-worker/tree/main/samples/FunctionApp](https://github.com/Azure/azure-functions-dotnet-worker/tree/main/samples/FunctionApp). Here is what the documentation says anout .NET 5 support:

> A .NET 5 function app runs in an isolated worker process. Instead of building a .NET library loaded by our host, you build a .> NET console app that references a worker SDK.

> This brings immediate benefits: you have full control over the application’s startup and the dependencies it consumes. The new programming model also adds support for custom middleware which has been a frequently requested feature.

> While this isolated model for .NET brings the above benefits, it's worth worth noting there are some features you may have utilized in previous versions that aren't yet supported.

> While the .NET isolated model supports most Azure Functions triggers and bindings, Durable Functions and rich types support are currently unavailable. Take a blob trigger for example, you are limited to passing blob content using data types that are supported in the out-of-process language worker model, which today are string, byte[] and POCO. You can still use Azure SDK types like CloudBlockBlob, you you'll need to instantiate the SDK in your function process.  

