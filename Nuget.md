## Nuget

- Needed several packages. Example:

```
dotnet add package Azure.Search.Documents --version 11.3.0-beta.2
dotnet add package Microsoft.Azure.WebJobs.Extensions.Storage
```

- Added the shared lib to the functions app project:

```
cd csharp
dotnet add functionsapp/functionsapp.csproj reference shared/shared.csproj
```

- Omni sharp needed help by selecting the project
