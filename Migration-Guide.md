## Migrating to v1

[PR #??](#) introduced major changes to the API breaking existing implementations. Below is a list of changes and the associated steps to take to resolve them.

### Major changes

#### Introducing IHealthService and IMetricsService 

Two new service interfaces `IHealthService` and `IMetricsService` have been added and related methods on `IBlockfrostService` have been extracted into these interfaces. 

##### Old IBlockfrostService

```cs
public partial interface IBlockfrostService
{
    string Network { get; }

    // extracted to IHealthService.GetApiInfoAsync()
    Task<InfoResponse> GetInfoAsync(); 
    Task<InfoResponse> GetInfoAsync(CancellationToken cancellationToken);

    // extracted to IHealthService.GetHealthClockAsync()
    Task<ClockResponse> GetClockAsync();
    Task<ClockResponse> GetClockAsync(CancellationToken cancellationToken);

    // extracted to IHealthService.GetHealthAsync()
    Task<HealthResponse> GetHealthAsync();
    Task<HealthResponse> GetHealthAsync(CancellationToken cancellationToken);

    // extracted to IMetricsService.GetMetricsAsync()
    Task<ICollection<MetricResponse>> GetMetricsAsync();
    Task<ICollection<MetricResponse>> GetMetricsAsync(CancellationToken cancellationToken);
    
    // extracted to IMetricsService.GetEndpointsAsync()
    Task<ICollection<MetricsEndpointResponse>> EndpointsAsync();
    Task<ICollection<MetricsEndpointResponse>> EndpointsAsync();
}
```

##### New interfaces in V1

```cs
public partial interface IHealthService
{
    // pulled from IBlockfrostService.GetInfoAsync()
    Task<ApiInfoResponse> GetApiInfoAsync(); 
    Task<ApiInfoResponse> GetApiInfoAsync(CancellationToken cancellationToken);

    // pulled from IBlockfrostService.GetClock()
    Task<HealthClockResponse> GetHealthClockAsync();
    Task<HealthClockResponse> GetHealthClockAsync(CancellationToken cancellationToken);

    // extracted to IHealthService.GetHealthAsync()
    Task<HealthResponse> GetHealthAsync();
    Task<HealthResponse> GetHealthAsync(CancellationToken cancellationToken);
}

public partial interface IMetricsService
{
    // pulled in from IBlockfrostService.GetMetricsAsync()
    Task<MetricsResponseCollection> GetMetricsAsync();
    Task<MetricsResponseCollection> GetMetricsAsync(CancellationToken cancellationToken);
    
    Task<MetricsEndpointsResponseCollection> GetEndpointsAsync();
    Task<MetricsEndpointsResponseCollection> GetEndpointsAsync(CancellationToken cancellationToken);
}

public partial interface IBlockfrostService
{
    string Network { get; }

    // pulled up from ABlockfrostService
    string BaseUrl { get; set; }

    // pulled up from ABlockfrostService
    bool ReadResponseAsString { get; set; }
}
```

### Minor changes

#### Service Naming Conventions

To reflect the blockfrost.io OpenApi Specification more closely, a new set of Model classes, Service classes and Service interfaces has been introduced.

##### Pluralized Service Name

```cs
// old
public partial class AccountService : IAccountService { }

// new 
public partial class AccountsService : IAccountsService { }
```

##### Clearer Method Signatures

Method signatures on the old services have been inferred from the API operations return types, leading to ambiguity (i.e. `IAccountService.Delegations2Async`):
Method signatures on the new services are inferred from the API endpoint's **path**:

```cs
// Endpoint: /accounts/{stake_address}/addresses 

// old 
Task<ICollection<StakeAddressesAddressesResponse>> AddressesAllAsync(string stake_address, int? count, int? page, ESortOrder? order);

// new 
Task<AccountAddressesContentResponseCollection> GetAddressesAsync(string stake_address, int? count, int? page, ESortOrder? order);

// the return type derives Collection>T> of the response content's item schema
public partial class AccountAddressesContentResponseCollection : Collection<AccountAddressesContentResponse> { }
```


#### IMigrationService interface

A new interface `IMigrationService<T>` has been introduced to help transitioning to V1. 

```cs
public interface IServiceMigration<TNewService> : IBlockfrostService where TNewService : IBlockfrostService
{
    public TNewService V1 { get; set; }
}
```

Every *old* service uses this interface to provide a reference to it's *new* implementation via the `V1` property.

```cs
// get new service from old service
ITransactionService transactionService = _services.GetRequiredService<ITransactionService>();
ITransactionsService transactionsService = ((IMigrationService<ITransactionsService>)transactionService).V1;
var txs = await transactionsService.GetTxsAsync(hash);
```

#### Obsolete Services and a way to transition

The old Service Interfaces have a new property `V1` pointing to the new service interface: 

```cs
public partial interface IAccountService : IBlockfrostService
{
    IAccountsService V1 { get; set; }
}
```





####