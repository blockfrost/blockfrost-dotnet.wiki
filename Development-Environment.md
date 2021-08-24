All developers should have [tools](./01-tools) mentioned here installed on their machine.

## Environment Variables

Make sure the following environment variables are configured on your local machine

|Key|Supported values|
|-|-|
|`NETCORE_ENVIRONMENT`|`development`, `staging`, `production`||
|`BFCLI_API_KEY`| <https://blockfrost.io/dashboard> |
|`BFCLI_NETWORK`|`mainnet`, `testnet` `ipfs` |

## Git setup

### Git command-line configuration

Make sure you have configured your user with Git. This information will be used by Git.

```
git config --global user.name "Your Fullname"
git config --global user.email "Your  Email"
```

If you are not well-versed with Git then you can read the [tutorial](https://github.com/shekhargulati/git-the-missing-tutorial).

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

> <sub>__As the contributor was writing this, still feeling dizzy from looking at _all_ the emojis he inserted in this wiki today, he realised that it would be a good idea to disable Integration Testing on all environments by default.__</sub>
