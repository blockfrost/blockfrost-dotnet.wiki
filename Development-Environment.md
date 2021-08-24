All developers should have [tools](./01-tools) mentioned here installed on their machine.

## Environment Variables

Make sure the following environment variables are configured on your local machine

|Key|Supported values|
|-|-|
|`NETCORE_ENVIRONMENT`|`development`, `staging`, `production`||
|`BFCLI_API_KEY`| <https://blockfrost.io/dashboard> |
|`BFCLI_NETWORK`|`mainnet`, `testnet` `ipfs` |

## Git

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

```sh
git clone git@github.com:<your-github-user>/blockfrost-dotnet.git
```

## Building the application

Build the application using the following command.

```sh
dotnet build
```

## Testing the application

Test the application using the following command.

```sh
dotnet test
```
