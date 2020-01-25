# Resource Management with an IServiceProvider

Like many other [WPF](https://docs.microsoft.com/en-us/visualstudio/designers/getting-started-with-wpf) applications, the client tries to keep only the needed things in its memory. To achieve this goal is relies heavily on the [dependency injection framework](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection) of [.NET Core](https://dotnet.microsoft.com/). In particular, this is used within the [MainViewModel](https://github.com/doklem/chatterbox/blob/master/Chatterbox.Client/ViewModels/MainViewModel.cs) of the [application window](https://github.com/doklem/chatterbox/blob/master/Chatterbox.Client/Views/MainWindow.xaml). Its content does switch between the [Login-](https://github.com/doklem/chatterbox/blob/master/Chatterbox.Client/Views/LoginControl.xaml) and [Chat-Control](https://github.com/doklem/chatterbox/blob/master/Chatterbox.Client/Views/ChatControl.xaml) depending on the current user's authentication state. Therefore, the [LoginViewModel](https://github.com/doklem/chatterbox/blob/master/Chatterbox.Client/ViewModels/LoginViewModel.cs) and [ChatViewModel](https://github.com/doklem/chatterbox/blob/master/Chatterbox.Client/ViewModels/ChatViewModel.cs) are registered as scoped on the [IServiceCollection](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.iservicecollection) during the start-up phase of the application.

```c#
        private static IServiceCollection ConfigureServices(this IServiceCollection services, IHostEnvironment environment, IConfiguration configuration)
        {
            return services
                    .Configure<AppSettings>(configuration)
                    .AddAutoMapper(typeof(HubConnectionStateProfile))
                    .AddTransient<IAsyncCommand, AsyncCommand>()
                    .AddSingleton(provider =>
                    {
                        var hubConnectionBuilder = new HubConnectionBuilder()
                            .ConfigureLogging(builder => builder.AddConfiguration(configuration.GetSection(LoggingSectionName)));
                        if (environment.IsDevelopment())
                        {
                            hubConnectionBuilder = hubConnectionBuilder.ConfigureLogging(builder => builder.AddDebug());
                        }
                        return hubConnectionBuilder;
                    })
                    .AddSingleton<ChatClient>()
                    .AddSingleton<IHostedService>(provider => provider.GetRequiredService<ChatClient>())
                    .AddSingleton<IChatClient>(provider => provider.GetRequiredService<ChatClient>())
                    .AddSingleton<IDispatcher, DispatcherAdapter>()
                    .AddSingleton<IUserSession, UserSession>()
                    .AddSingleton<MainViewModel>()
                    .AddSingleton<MainWindow>()
                    // The following types need to be scoped. Like this they will dispose correctly during view changes.
                    .AddScoped<LoginViewModel>()
                    .AddScoped<LoginControl>()
                    .AddScoped<ChatViewModel>()
                    .AddScoped<ChatControl>();
        }

```

_[ConfigureServices of HostBuilderExtensions.cs](https://github.com/doklem/chatterbox/blob/master/Chatterbox.Client/DependencyInjection/HostBuilderExtensions.cs)_

Instead of directly injecting the two instances of the view models into the [MainViewModel](https://github.com/doklem/chatterbox/blob/master/Chatterbox.Client/ViewModels/MainViewModel.cs), the root [IServiceProvider](https://docs.microsoft.com/en-us/dotnet/api/system.iserviceprovider) is requested by the constructor of the [MainViewModel](https://github.com/doklem/chatterbox/blob/master/Chatterbox.Client/ViewModels/MainViewModel.cs). With it, a new [IServiceScope](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.iservicescope) is created. Since this happens usually during the application start, while the user is not authenticated yet, we need a [LoginViewModel](https://github.com/doklem/chatterbox/blob/master/Chatterbox.Client/ViewModels/LoginViewModel.cs) here. It is obtained through the [IServiceScope](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.iservicescope).

```c#
        public MainViewModel(ILogger<MainViewModel> logger, IAsyncCommand logoutCommand, IServiceProvider provider, IUserSession session)
        {
            this.logger = logger ?? throw new ArgumentNullException(nameof(logger));
            rootProvider = provider ?? throw new ArgumentNullException(nameof(provider));
            this.session = session ?? throw new ArgumentNullException(nameof(session));
            contentViewModelScope = rootProvider.CreateScope();
            ContentViewModel = this.session.IsAuthenticated 
                ? contentViewModelScope.ServiceProvider.GetRequiredService<ChatViewModel>()
                : contentViewModelScope.ServiceProvider.GetRequiredService<LoginViewModel>() as ViewModelBase;
```

_[Constructor of MainViewModel.cs](https://github.com/doklem/chatterbox/blob/master/Chatterbox.Client/ViewModels/MainViewModel.cs)_

Later on, when the authentication state of the current user does change, this [IServiceScope](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.iservicescope) is used to dispose the current content of the [MainViewModel](https://github.com/doklem/chatterbox/blob/master/Chatterbox.Client/ViewModels/MainViewModel.cs). A new [IServiceScope](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.iservicescope) is created with the root [IServiceProvider](https://docs.microsoft.com/en-us/dotnet/api/system.iserviceprovider) and the according content view model is generated with it.

```c#

            // Why this cast? See https://github.com/aspnet/Extensions/issues/426
            await (contentViewModelScope as IAsyncDisposable).DisposeAsync().ConfigureAwait(false);
            contentViewModelScope = rootProvider.CreateScope();
            // If the user is authenticated show the chat or else the login.
            if (session.IsAuthenticated)
            {
                logger.LogDebug("Switching to the chat view");
                ContentViewModel = contentViewModelScope.ServiceProvider.GetRequiredService<ChatViewModel>();
            }
            else
            {
                logger.LogDebug("Switching to the login view");
                ContentViewModel = contentViewModelScope.ServiceProvider.GetRequiredService<LoginViewModel>();
            }

```

_[OnIsAuthenticatedChangedAsync of MainViewModel.cs](https://github.com/doklem/chatterbox/blob/master/Chatterbox.Client/ViewModels/MainViewModel.cs)_
