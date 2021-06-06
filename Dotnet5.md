*Custom handlers are a thing in .NET 5 Functions. This source code has an [example](https://github.com/khaledhikmat/goqur/tree/main/golang/functionapp) in Go. But obviously it makes more sense to use C# for this purpose since the client SDKs are much richer.*

- .NET5 is not supported in all bindings and definitely it does not work with duarable functions. This is a sample out-of-process function app that shows how to inject [https://github.com/Azure/azure-functions-dotnet-worker/tree/main/samples/FunctionApp](https://github.com/Azure/azure-functions-dotnet-worker/tree/main/samples/FunctionApp). Here is what the documentation says anout .NET 5 support:

> A .NET 5 function app runs in an isolated worker process. Instead of building a .NET library loaded by our host, you build a Dotnet console app that references a worker SDK.

> This brings immediate benefits: you have full control over the application’s startup and the dependencies it consumes. The new programming model also adds support for custom middleware which has been a frequently requested feature.

> While this isolated model for .NET brings the above benefits, it's worth worth noting there are some features you may have utilized in previous versions that aren't yet supported.

> While the .NET isolated model supports most Azure Functions triggers and bindings, Durable Functions and rich types support are currently unavailable. Take a blob trigger for example, you are limited to passing blob content using data types that are supported in the out-of-process language worker model, which today are string, byte[] and POCO. You can still use Azure SDK types like CloudBlockBlob, you you'll need to instantiate the SDK in your function process.  


- Remember to disable the function app function to debug locally so it will not listen in the same blob storage


