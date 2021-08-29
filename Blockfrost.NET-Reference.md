API Reference: [blockfrost/openapi](https://github.com/blockfrost/openapi)

Current Version: `v0.1.26`
Conventions: [Appendix C](#appendix-c)
## Appendix C: Conventions

```yaml
paths:
  /epochs/{number}/next:
    get:
      tags:
        - Cardano » Epochs
      summary: Listing of next epochs
      description: Return the list of epochs following a specific epoch.
      parameters:
        - in: path
          name: number
          required: true
          schema:
            type: integer
          description: Number of the requested epoch.
          example: 225
        - in: query
          name: count
          required: false
          schema:
            type: integer
            maximum: 100
            default: 100
          description: The number of results displayed on one page.
        - in: query
          name: page
          required: false
          schema:
            type: integer
            default: 1
          description: The page number for listing the results.
```


# Common

## Root
```txt
/
```
| Resource | Method | Service Method | Parameters |
|-|-|-|-|
|`/`|`GET`|`GetRootAsync`|`none`|

## Health

### Type

#### Interfaces

##### A
```cs
namespace Blockfrost.Api.Services.{GroupName]
{
    public partial interface I{SingularTagName}Service 
    {
      // ...
    }
}
```

##### B

```cs
namespace Blockfrost.Api.Services.{GroupName].{TagName}
{
    public partial interface IBlockfrostApiService : I{SingularTagName]Service
    {
      // ...
    }
}
```

### Usage

#### Register

##### Extension Method

#### Resolve

##### A

```cs
using Blockfrost.Api.Services.{GroupName};

private IServiceProvider _provider;

var service = proider.GetRequiredService<I{SingularName}Service>();
```

##### B

```cs
using Blockfrost.Api.Services.{GroupName}.{TagName};

private IServiceCollection _serviceCollection;
private IServiceProvider _serviceProvider;

var service = proider.GetRequiredService<IBlockfrostApiService>();
```

```txt
/health
/health/clock
/metrics/
/metrics/endpoints
/network
```

# Cardano

## Blocks

### Type

#### Interfaces

##### A
```cs
namespace Blockfrost.Api.Services.{GroupName]
{
    public partial interface I{SingularTagName}Service 
    {
      // ...
    }
}
```

##### B

```cs
namespace Blockfrost.Api.Services.{GroupName].{TagName}
{
    public partial interface IBlockfrostApiService : I{SingularTagName]Service
    {
      // ...
    }
}
```

### Usage

#### Register

##### Extension Method

#### Resolve

##### A

```cs
using Blockfrost.Api.Services.{GroupName};

private IServiceProvider _provider;

var service = proider.GetRequiredService<I{SingularName}Service>();
```

##### B

```cs
using Blockfrost.Api.Services.{GroupName}.{TagName};

private IServiceCollection _serviceCollection;
private IServiceProvider _serviceProvider;

var service = proider.GetRequiredService<IBlockfrostApiService>();
```

```txt

/blocks/latest
/blocks/latest/txs
/blocks/{hash_or_number}
/blocks/slot/{slot_number}
/blocks/epoch/{epoch_number}/slot/{slot_number}
/blocks/{hash_or_number}/next
/blocks/{hash_or_number}/previous
/blocks/{hash_or_number}/txs
```
## Network

### Type

#### Interfaces

##### A
```cs
namespace Blockfrost.Api.Services.{GroupName]
{
    public partial interface I{SingularTagName}Service 
    {
      // ...
    }
}
```

##### B

```cs
namespace Blockfrost.Api.Services.{GroupName].{TagName}
{
    public partial interface IBlockfrostApiService : I{SingularTagName]Service
    {
      // ...
    }
}
```

### Usage

#### Register

##### Extension Method

#### Resolve

##### A

```cs
using Blockfrost.Api.Services.{GroupName};

private IServiceProvider _provider;

var service = proider.GetRequiredService<I{SingularName}Service>();
```

##### B

```cs
using Blockfrost.Api.Services.{GroupName}.{TagName};

private IServiceCollection _serviceCollection;
private IServiceProvider _serviceProvider;

var service = proider.GetRequiredService<IBlockfrostApiService>();
```

```txt
/genesis
```
## Epochs

### Type

#### Interfaces

##### A
```cs
namespace Blockfrost.Api.Services.{GroupName]
{
    public partial interface I{SingularTagName}Service 
    {
      // ...
    }
}
```

##### B

```cs
namespace Blockfrost.Api.Services.{GroupName].{TagName}
{
    public partial interface IBlockfrostApiService : I{SingularTagName]Service
    {
      // ...
    }
}
```

### Usage

#### Register

##### Extension Method

#### Resolve

##### A

```cs
using Blockfrost.Api.Services.{GroupName};

private IServiceProvider _provider;

var service = proider.GetRequiredService<I{SingularName}Service>();
```

##### B

```cs
using Blockfrost.Api.Services.{GroupName}.{TagName};

private IServiceCollection _serviceCollection;
private IServiceProvider _serviceProvider;

var service = proider.GetRequiredService<IBlockfrostApiService>();
```

```txt

/epochs/latest
/epochs/latest/parameters
/epochs/{number}
/epochs/{number}/next
/epochs/{number}/previous
/epochs/{number}/stakes
/epochs/{number}/stakes/{pool_id}
/epochs/{number}/blocks
/epochs/{number}/blocks/{pool_id}
/epochs/{number}/parameters
```

## Transactions

### Type

#### Interfaces

##### A
```cs
namespace Blockfrost.Api.Services.{GroupName]
{
    public partial interface I{SingularTagName}Service 
    {
      // ...
    }
}
```

##### B

```cs
namespace Blockfrost.Api.Services.{GroupName].{TagName}
{
    public partial interface IBlockfrostApiService : I{SingularTagName]Service
    {
      // ...
    }
}
```

### Usage

#### Register

##### Extension Method

#### Resolve

##### A

```cs
using Blockfrost.Api.Services.{GroupName};

private IServiceProvider _provider;

var service = proider.GetRequiredService<I{SingularName}Service>();
```

##### B

```cs
using Blockfrost.Api.Services.{GroupName}.{TagName};

private IServiceCollection _serviceCollection;
private IServiceProvider _serviceProvider;

var service = proider.GetRequiredService<IBlockfrostApiService>();
```

```txt

/txs/{hash}
/txs/{hash}/utxos
/txs/{hash}/stakes
/txs/{hash}/delegations
/txs/{hash}/withdrawals
/txs/{hash}/mirs
/txs/{hash}/pool_updates
/txs/{hash}/pool_retires
/txs/{hash}/metadata
/txs/{hash}/metadata/cbor
/tx/submit
```

## Accounts

### Type

#### Interfaces

##### A
```cs
namespace Blockfrost.Api.Services.{GroupName]
{
    public partial interface I{SingularTagName}Service 
    {
      // ...
    }
}
```

##### B

```cs
namespace Blockfrost.Api.Services.{GroupName].{TagName}
{
    public partial interface IBlockfrostApiService : I{SingularTagName]Service
    {
      // ...
    }
}
```

### Usage

#### Register

##### Extension Method

#### Resolve

##### A

```cs
using Blockfrost.Api.Services.{GroupName};

private IServiceProvider _provider;

var service = proider.GetRequiredService<I{SingularName}Service>();
```

##### B

```cs
using Blockfrost.Api.Services.{GroupName}.{TagName};

private IServiceCollection _serviceCollection;
private IServiceProvider _serviceProvider;

var service = proider.GetRequiredService<IBlockfrostApiService>();
```

```txt
/accounts/{stake_address}
/accounts/{stake_address}/rewards
/accounts/{stake_address}/history
/accounts/{stake_address}/delegations
/accounts/{stake_address}/registrations
/accounts/{stake_address}/withdrawals
/accounts/{stake_address}/mirs
/accounts/{stake_address}/addresses
/accounts/{stake_address}/addresses/assets
```

## Metadata

### Type

#### Interfaces

##### A
```cs
namespace Blockfrost.Api.Services.{GroupName]
{
    public partial interface I{SingularTagName}Service 
    {
      // ...
    }
}
```

##### B

```cs
namespace Blockfrost.Api.Services.{GroupName].{TagName}
{
    public partial interface IBlockfrostApiService : I{SingularTagName]Service
    {
      // ...
    }
}
```

### Usage

#### Register

##### Extension Method

#### Resolve

##### A

```cs
using Blockfrost.Api.Services.{GroupName};

private IServiceProvider _provider;

var service = proider.GetRequiredService<I{SingularName}Service>();
```

##### B

```cs
using Blockfrost.Api.Services.{GroupName}.{TagName};

private IServiceCollection _serviceCollection;
private IServiceProvider _serviceProvider;

var service = proider.GetRequiredService<IBlockfrostApiService>();
```


### Paths
```txt
/metadata/txs/labels
/metadata/txs/labels/{label}
/metadata/txs/labels/{label}/cbor
```

## Addresses

### Type

#### Interfaces

##### A
```cs
namespace Blockfrost.Api.Services.{GroupName]
{
    public partial interface I{SingularTagName}Service 
    {
      // ...
    }
}
```

##### B

```cs
namespace Blockfrost.Api.Services.{GroupName].{TagName}
{
    public partial interface IBlockfrostApiService : I{SingularTagName]Service
    {
      // ...
    }
}
```

### Usage

#### Register

##### Extension Method

#### Resolve

##### A

```cs
using Blockfrost.Api.Services.{GroupName};

private IServiceProvider _provider;

var service = proider.GetRequiredService<I{SingularName}Service>();
```

##### B

```cs
using Blockfrost.Api.Services.{GroupName}.{TagName};

private IServiceCollection _serviceCollection;
private IServiceProvider _serviceProvider;

var service = proider.GetRequiredService<IBlockfrostApiService>();
```

### Paths
```txt
/addresses/{address}
/addresses/{address}/total
/addresses/{address}/utxos
/addresses/{address}/txs
/addresses/{address}/transactions
```

## Pools


### Type

#### Interfaces

##### A
```cs
namespace Blockfrost.Api.Services.{GroupName]
{
    public partial interface I{SingularTagName}Service 
    {
      // ...
    }
}
```

##### B

```cs
namespace Blockfrost.Api.Services.{GroupName].{TagName}
{
    public partial interface IBlockfrostApiService : I{SingularTagName]Service
    {
      // ...
    }
}
```

### Usage

#### Register

##### Extension Method

#### Resolve

##### A

```cs
using Blockfrost.Api.Services.{GroupName};

private IServiceProvider _provider;

var service = proider.GetRequiredService<I{SingularName}Service>();
```

##### B

```cs
using Blockfrost.Api.Services.{GroupName}.{TagName};

private IServiceCollection _serviceCollection;
private IServiceProvider _serviceProvider;

var service = proider.GetRequiredService<IBlockfrostApiService>();
```


```txt
/pools
/pools/retired
/pools/retiring
/pools/{pool_id}
/pools/{pool_id}/history
/pools/{pool_id}/metadata
/pools/{pool_id}/relays
/pools/{pool_id}/delegators
/pools/{pool_id}/blocks
/pools/{pool_id}/updates
```

## Assets

### Type

#### Interfaces

##### A
```cs
namespace Blockfrost.Api.Services.{GroupName]
{
    public partial interface I{SingularTagName}Service 
    {
      // ...
    }
}
```

##### B

```cs
namespace Blockfrost.Api.Services.{GroupName].{TagName}
{
    public partial interface IBlockfrostApiService : I{SingularTagName]Service
    {
      // ...
    }
}
```

### Usage

#### Register

##### Extension Method

#### Resolve

##### A

```cs
using Blockfrost.Api.Services.{GroupName};

private IServiceProvider _provider;

var service = proider.GetRequiredService<I{SingularName}Service>();
```

##### B

```cs
using Blockfrost.Api.Services.{GroupName}.{TagName};

private IServiceCollection _serviceCollection;
private IServiceProvider _serviceProvider;

var service = proider.GetRequiredService<IBlockfrostApiService>();
```

```txt
/assets
/assets/{asset}
/assets/{asset}/history
/assets/{asset}/txs
/assets/{asset}/transactions
/assets/{asset}/addresses
/assets/policy/{policy_id}
```

# IPFS
```txt
/ipfs/add
/ipfs/gateway/{IPFS_path}
/ipfs/pin/add/{IPFS_path}
/ipfs/pin/list/
/ipfs/pin/list/{IPFS_path}
/ipfs/pin/remove/{IPFS_path}
```

# Nutlink

```txt
/nutlink/{address}
/nutlink/{address}/tickers
/nutlink/{address}/tickers/{ticker}
/nutlink/tickers/{ticker}
```


## Appendix A: All paths in a list

```txt
/
/health
/health/clock
/blocks/latest
/blocks/latest/txs
/blocks/{hash_or_number}
/blocks/slot/{slot_number}
/blocks/epoch/{epoch_number}/slot/{slot_number}
/blocks/{hash_or_number}/next
/blocks/{hash_or_number}/previous
/blocks/{hash_or_number}/txs
/genesis
/epochs/latest
/epochs/latest/parameters
/epochs/{number}
/epochs/{number}/next
/epochs/{number}/previous
/epochs/{number}/stakes
/epochs/{number}/stakes/{pool_id}
/epochs/{number}/blocks
/epochs/{number}/blocks/{pool_id}
/epochs/{number}/parameters
/txs/{hash}
/txs/{hash}/utxos
/txs/{hash}/stakes
/txs/{hash}/delegations
/txs/{hash}/withdrawals
/txs/{hash}/mirs
/txs/{hash}/pool_updates
/txs/{hash}/pool_retires
/txs/{hash}/metadata
/txs/{hash}/metadata/cbor
/tx/submit
/accounts/{stake_address}
/accounts/{stake_address}/rewards
/accounts/{stake_address}/history
/accounts/{stake_address}/delegations
/accounts/{stake_address}/registrations
/accounts/{stake_address}/withdrawals
/accounts/{stake_address}/mirs
/accounts/{stake_address}/addresses
/accounts/{stake_address}/addresses/assets
/metadata/txs/labels
/metadata/txs/labels/{label}
/metadata/txs/labels/{label}/cbor
/addresses/{address}
/addresses/{address}/total
/addresses/{address}/utxos
/addresses/{address}/txs
/addresses/{address}/transactions
/pools
/pools/retired
/pools/retiring
/pools/{pool_id}
/pools/{pool_id}/history
/pools/{pool_id}/metadata
/pools/{pool_id}/relays
/pools/{pool_id}/delegators
/pools/{pool_id}/blocks
/pools/{pool_id}/updates
/assets
/assets/{asset}
/assets/{asset}/history
/assets/{asset}/txs
/assets/{asset}/transactions
/assets/{asset}/addresses
/assets/policy/{policy_id}
/ipfs/add
/ipfs/gateway/{IPFS_path}
/ipfs/pin/add/{IPFS_path}
/ipfs/pin/list/
/ipfs/pin/list/{IPFS_path}
/ipfs/pin/remove/{IPFS_path}
/metrics/
/metrics/endpoints
/network
/nutlink/{address}
/nutlink/{address}/tickers
/nutlink/{address}/tickers/{ticker}
/nutlink/tickers/{ticker}
```


## Appendix C: Conventions [#appemdix-c]

```yaml
paths:
  /epochs/{number}/next:
    get:
      tags:
        - Cardano » Epochs
      summary: Listing of next epochs
      description: Return the list of epochs following a specific epoch.
      parameters:
        - in: path
          name: number
          required: true
          schema:
            type: integer
          description: Number of the requested epoch.
          example: 225
        - in: query
          name: count
          required: false
          schema:
            type: integer
            maximum: 100
            default: 100
          description: The number of results displayed on one page.
        - in: query
          name: page
          required: false
          schema:
            type: integer
            default: 1
          description: The page number for listing the results.
```
