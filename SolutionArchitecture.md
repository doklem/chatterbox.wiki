# Solution Architecture

Chatterbox uses a [client-server architecture](https://en.wikipedia.org/wiki/Client–server_model) as illustrated on this picture from wikipedia.

![alt text](https://upload.wikimedia.org/wikipedia/commons/c/c9/Client-server-model.svg "Client-server architecture")

The solution validates its dependencies with a [dependency diagram](https://docs.microsoft.com/en-us/visualstudio/modeling/validate-code-with-layer-diagrams). 
This is particularly useful because the [multitier architecture](https://en.wikipedia.org/wiki/Multitier_architecture) could inadvertently be neglected during development. The following layer diagram shows the allowed connections between namespaces within the solution:

![alt text](images/layer-diagram.png "Layer diagram")

## Client

Sources | Target Framework | Relevant Technologies
--- | --- | ---
[Chatterbox.Client](https://github.com/doklem/chatterbox/tree/master/Chatterbox.Client) | [.NET Core 3.1](https://github.com/dotnet/core/tree/v3.1.0) | [Windows Presentation Foundation](https://docs.microsoft.com/en-us/visualstudio/designers/getting-started-with-wpf), [.NET Generic Host](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host) and [ASP.NET Core SignalR .NET Client](https://docs.microsoft.com/en-us/aspnet/core/signalr/dotnet-client)

The client is implemented with a [multitier architecture](https://en.wikipedia.org/wiki/Multitier_architecture) in combination with a [MVVM-pattern](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel). This is represented in its namespaces:

* [Chatterbox.Client.Cross](https://github.com/doklem/chatterbox/tree/master/Chatterbox.Client/Cross)
* [Chatterbox.Client.DataAccess](https://github.com/doklem/chatterbox/tree/master/Chatterbox.Client/DataAccess)
* [Chatterbox.Client.ViewModels](https://github.com/doklem/chatterbox/tree/master/Chatterbox.Client/ViewModels)
* [Chatterbox.Client.Views](https://github.com/doklem/chatterbox/tree/master/Chatterbox.Client/Views)

The layers do implement the [facade design pattern](https://en.wikipedia.org/wiki/Facade_pattern). Therefore, the [data access-](https://github.com/doklem/chatterbox/tree/master/Chatterbox.Client/DataAccess) and [cross-layer](https://github.com/doklem/chatterbox/tree/master/Chatterbox.Client/Cross) are splitted into two sub namespaces:

* _Abstractions_ It contains all elements, which are visible to other layers.
* _Implementations_ It contains all inner elements, which are not visible to another layer.

The diagram shows the important classes of the client. For clarity reasons they are displayed in a simplified manner.

![alt text](images/client-class-diagram.png "Client class diagram")

## Contracts

Sources | Target Framework | Relevant Technologies
--- | --- | ---
[Chatterbox.Contracts](https://github.com/doklem/chatterbox/tree/master/Chatterbox.Contracts) | [.NET Standard 1.0](https://github.com/dotnet/standard/blob/master/docs/versions/netstandard1.0.md) |

Both sides do share this library with contracts for their communication. Since it has to be shared, it targets the lowest possible .NET Standard framework.

The [ChatMessage](https://github.com/doklem/chatterbox/tree/master/Chatterbox.Contracts/Messages/ChatMessage.ch) serves the client as model for its MVVM pattern and the server as data transfer object.

## Server

Sources | Target Framework | Relevant Technologies
--- | --- | ---
[Chatterbox.Server](https://github.com/doklem/chatterbox/tree/master/Chatterbox.Server) | [.NET Core 3.1](https://github.com/dotnet/core/tree/v3.1.0) | [ASP.NET Core Web Host](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/web-host) and [Entity Framework Core](https://docs.microsoft.com/en-us/ef/core/)

As mentioned in the [project's scope](https://github.com/doklem/chatterbox#project-scope) the server did not receive mutch attention during this endeavour, therefore its design is simple. Just like the client it features a [multitier architecture](https://en.wikipedia.org/wiki/Multitier_architecture), which is represented in its namespaces:

* [Chatterbox.Server.DataAccess](https://github.com/doklem/chatterbox/tree/master/Chatterbox.Server/DataAccess)
* [Chatterbox.Server.Business](https://github.com/doklem/chatterbox/tree/master/Chatterbox.Server/Business)
* [Chatterbox.Server.Hubs](https://github.com/doklem/chatterbox/tree/master/Chatterbox.Server/Hubs)

And just like the client it follows the facade design pattern by separating the implementations from their abstractions by using sub namespaces.

The diagram shows the important classes of the server. For clarity reasons they are displayed in a simplified manner.

![alt text](images/server-class-diagram.png "Server class diagram")