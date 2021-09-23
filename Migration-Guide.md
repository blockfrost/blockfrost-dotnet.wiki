## Migrating to v0.1

**Updating to `v0.1` might break existing code.**

[PR #50](https://github.com/blockfrost/blockfrost-dotnet/pull/50) introduced important changes to the API. Two new services `IHealthService` and `IMetricsService` have been added and related methods on `IBlockfrostService` have been extracted into these interfaces. See [Appendix A](#appendix-a) for an overview of the affected methods.

### Add Migration Extensions

Add the migration extensions to resolve the most common migration issues.

```cs
using Blockfrost.Api.Migrate.Extensions;
```

Your code will work again after adding this, but you will still have to migrate to the new API.

### Migrate to the new API

A new interface `IMigrationService<T>` has been introduced to help transitioning to V1.

```cs
public interface IServiceMigration<TNewService> : IBlockfrostService where TNewService : IBlockfrostService
{
    TNewService V1 { get; set; }
}
```

Every *old* service uses this interface to provide a reference to it's *new* implementation via the `V1` property.

```cs
IAddressService _service;

// old
var health = _service.HealthAsync();

// new
var health = _service.V1.Health.GetHealthAsync();
```

> Note that all methods on the new services have a `Get` or `Post` prefix, depending on their HTTP method.

### Minor changes

#### Service Naming Conventions

To reflect the blockfrost.io OpenApi Specification more closely, a new set of Model classes, Service classes and Service interfaces has been introduced.

##### Pluralized Service Name

```cs
// old
public partial class AccountService : IAccountService { }

// new 
public partial class AccountsService : IAccountsService { 
    public IHealthService Health { get; set; }
    public IMetricsService Metrics { get; set; }
}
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

Please update your code accordingly.

### Appendix A

#### Old IBlockfrostService

> Methods with cancellation support (`CancellationToken`) are not listed for brevity. They too have moved to the new interfaces. 

```cs
public partial interface IBlockfrostService
{
    string Network { get; }

    Task<InfoResponse> GetInfoAsync(); 
    Task<ClockResponse> GetClockAsync();
    Task<HealthResponse> GetHealthAsync();
    Task<ICollection<MetricResponse>> GetMetricsAsync();
    Task<ICollection<MetricsEndpointResponse>> EndpointsAsync();
}
```

#### New interfaces in V1

```cs
interface IHealthService
{
    Task<ApiInfoResponse> GetApiInfoAsync(); 
    Task<HealthResponse> GetHealthAsync();
    Task<HealthClockResponse> GetHealthClockAsync();
}

interface IMetricsService
{
    Task<MetricsResponseCollection> GetMetricsAsync();
    Task<MetricsEndpointsResponseCollection> GetEndpointsAsync();
}

interface IBlockfrostService
{
    string Network { get; set; }
    string BaseUrl { get; set; }
    bool ReadResponseAsString { get; set; }
}
```
