# Connection Handling with an IHostedService

Following the [multitier architecture](https://en.wikipedia.org/wiki/Multitier_architecture), the usage of [SignalR](https://dotnet.microsoft.com/apps/aspnet/signalr) is only known within the data access layer. Establishing contact with the server and keeping it is the responsibility of the [singleton](https://en.wikipedia.org/wiki/Singleton_pattern) type [ChatClient](https://github.com/doklem/chatterbox/blob/master/Chatterbox.Client/DataAccess/Implementations/ChatClient.cs). Furthermore, it serves as a [facade](https://en.wikipedia.org/wiki/Facade_pattern) for the communication with the server. Obeying the [interface segregation principle](https://en.wikipedia.org/wiki/Interface_segregation_principle) each feature is exposed with its dedicated interface:

* [IHostedService](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.hosting.ihostedservice)
* [IChatClient](https://github.com/doklem/chatterbox/blob/master/Chatterbox.Client/DataAccess/Abstractions/IChatClient.cs)

Based on the [IHostedService](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.hosting.ihostedservice) interface, the connection lifetime management can be divided into three phases:

## Start-up Phase

A dedicated task is created, which tries to establish a connection with the server through the [IHubConnectionBuilder](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.signalr.client.ihubconnectionbuilder). This is not done on the main start-up thread, because it would block the entire application start. The asynchronous task will retry to connect every second until a connection is made or the application does shutdown. The retry delay and the server's URL are taken from the [appsettings.json](https://github.com/doklem/chatterbox/blob/master/Chatterbox.Client/appsettings.json) by using Microsoft's [configuration](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration) and [options](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options) frameworks.

```c#
        public Task StartAsync(CancellationToken cancellationToken)
        {
            logger.LogDebug("Starting");
            connection = builder.WithAutomaticReconnect()
                .WithUrl(options.CurrentValue.ConnectionString)
                .Build();
            receiveHistoryHandel = connection.On<IEnumerable<ChatMessage>>(ReceiveHistoryMethodName, OnReceiveHistory);
            receiveMessageHandel = connection.On<ChatMessage>(ReceiveMethodName, OnReceiveMessage);
            connection.Closed += OnStateChangedAsync;
            connection.Reconnected += OnStateChangedAsync;
            connection.Reconnecting += OnStateChangedAsync;

            // Don't block the application's startup by awaiting the end of the successful connection establishment.
            InitalizeConnection(cancellationToken).FireAndForgetSafeAsync(logger);
            logger.LogDebug("Started");
            return Task.CompletedTask;
        }
```

_[StartAsync of ChatClient.cs](https://github.com/doklem/chatterbox/blob/master/Chatterbox.Client/DataAccess/Implementations/ChatClient.cs)_

## Running Phase

Keeping the connection during the running phase is achieved by using the existing feature of [SignalR](https://dotnet.microsoft.com/apps/aspnet/signalr): [WithAutomaticReconnect](https://docs.microsoft.com/en-us/aspnet/core/signalr/dotnet-client?tabs=visual-studio#handle-lost-connection).

Every change in the connectivity state or any incoming message is propagated to the upper layer through events:

* [IChatClient.StateChangedAsync](https://github.com/doklem/chatterbox/blob/master/Chatterbox.Client/DataAccess/Abstractions/IChatClient.cs)
* [IChatClient.ObtainMessage](https://github.com/doklem/chatterbox/blob/master/Chatterbox.Client/DataAccess/Abstractions/IChatClient.cs)

## Stopping Phase

This phase consists of unregistering every listener from the connection and disposing it. Out of caution, all listeners on the client's own events are removed too. This is done to prevent memory leaks.

```c#
        public async Task StopAsync(CancellationToken cancellationToken)
        {
            logger.LogDebug("Stopping");
            ObtainMessage = null;
            StateChangedAsync = null;
            connection.Closed -= OnStateChangedAsync;
            connection.Reconnected -= OnStateChangedAsync;
            connection.Reconnecting -= OnStateChangedAsync;
            receiveHistoryHandel.Dispose();
            receiveMessageHandel.Dispose();
            await connection.DisposeAsync().ConfigureAwait(false);
            logger.LogDebug("Stopped");
        }
```

_[StopAsync of ChatClient.cs](https://github.com/doklem/chatterbox/blob/master/Chatterbox.Client/DataAccess/Implementations/ChatClient.cs)_
