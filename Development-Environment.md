All developers should have [tools](Tools) mentioned here installed on their machine.

## Environment Variables

Make sure the following environment variables are configured on your local machine

|Key|Supported values|
|-|-|
|`NETCORE_ENVIRONMENT`|`development`, `staging`, `production`||
|`BFCLI_API_KEY`| <https://blockfrost.io/dashboard> |
|`BFCLI_NETWORK`|`mainnet`, `testnet` `ipfs` |

## Git setup

In case you have never worked with Git before you may want to read [Getting Started - First-Time Git Setup](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup) in the Pro Git book. 

If you need a refresh you are not well-versed with Git then you can read the [tutorial](https://github.com/shekhargulati/git-the-missing-tutorial).

### TL;DR

#### Git user configuration

Make sure you have configured your user with Git. 

```
git config --global user.name "Your Fullname"
git config --global user.email "Your  Email"
```
> <sub>This is important because Git will use this information in every commit. Making an immutable record of code changes that will live forever on the blockfrost-dotnet repository... Sounds familiar?</sub>

#### Git editor configuration

You can tell Git which editor you like to use when it needs you to type in a message.

```
git config --global core.editor <your_favourite_editor>
```
> <sub>[How to configure your_favourite_editor](https://git-scm.com/book/en/v2/Appendix-C%3A-Git-Commands-Setup-and-Config#ch_core_editor)</sub>

### Connecting to Github using SSH

Refer to this [link](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/connecting-to-github-with-ssh) to setup SSH for your Github account.

### Clone the application

[Fork the repository](https://github.com/blockfrost/blockfrost-dotnet/fork) and clone it using the following command.

```
git clone git@github.com:<your-github-user>/blockfrost-dotnet.git
cd blockfrost-dotnet/
git status
```

## dotnet CLI

### Check your dotnet version

```sh
$ dotnet --version
5.0.400
```

Verify the output meets the [requirements](https://github.com/blockfrost/blockfrost-dotnet/wiki/Tools)

### Build and test

You can `build` and `test` the codebase using the following commands. 

```
dotnet build
dotnet test --no-build --filter FullyQualifiedName!~Integration
```

The `--filter` option **excludes the integration tests**. 

Running the integration tests is only advisable if
* You are a 🤖 
* You are a 🦄 
* You like it when numbers go 📈 

> __<sub>We should disable `Integration Tests` and trigger them on a special CI pipeline... You can open an issue if you read this.</sub>__
