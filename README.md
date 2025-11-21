# Shefcraft

A declarative and deterministic framework for deploying and upgrading Cairo smart contracts on Starknet. Shefcraft simplifies the process of managing upgradeable contracts through a JSON-based configuration system, built on top of the Ape framework.

## Overview

Shefcraft provides a streamlined approach to deploying and managing upgradeable smart contracts on Starknet. By using a declarative JSON configuration, you can define your contracts once and deploy them consistently across different networks without manual intervention.

## Features

- **Declarative Deployment**: Define contracts using simple JSON configuration files
- **Upgradeable Contracts**: Built-in support for proxy-based upgradeable contracts
- **ERC20 Support**: Deploy standard and upgradeable ERC20 tokens
- **Network Flexibility**: Deploy to local, testnet, or mainnet Starknet networks
- **Ape Integration**: Leverages the Ape framework for Starknet contract management
- **OpenZeppelin Contracts**: Uses battle-tested OpenZeppelin Cairo contracts

## Requirements

- Python 3.9
- Poetry (for dependency management)
- Ape Starknet plugin

## Installation

### Install Project Dependencies

```bash
poetry install
```

### Install Ape for Starknet

```bash
pip install ape-starknet
ape plugins install cairo starknet
```

## Quick Start

### 1. Verify Installation

Check that Shefcraft is installed correctly:

```bash
shefcraft --help
```

### 2. Create a Deployment Configuration

Create a JSON file (e.g., `deploy/project.json`) that defines your contracts:

```json
{
    "options": {
        "projectName": "My ERC20 Project"
    },
    "contracts": [
        {
            "name": "MY_TOKEN",
            "type": "erc20Upgradeable",
            "variables": {
                "symbol": "MYT",
                "decimals": 18,
                "totalSupply": 1000
            }
        }
    ]
}
```

### 3. Deploy Your Contracts

Deploy your defined contracts to Starknet:

```bash
shefcraft deploy deploy/project.json --network starknet:testnet
```

## Configuration

### Deployment File Structure

The deployment configuration file uses the following structure:

```json
{
    "options": {
        "projectName": "Your Project Name"
    },
    "contracts": [
        {
            "name": "CONTRACT_NAME",
            "type": "erc20Upgradeable",
            "variables": {
                "symbol": "SYMBOL",
                "decimals": 18,
                "totalSupply": 1000
            }
        }
    ]
}
```

### Contract Types

Currently supported contract types:

- `erc20`: Standard ERC20 token
- `erc20Upgradeable`: Upgradeable ERC20 token with proxy pattern

### Contract Variables

For ERC20 contracts, the following variables are required:

- `symbol`: Token symbol (string)
- `decimals`: Number of decimals (integer)
- `totalSupply`: Initial total supply (integer)

## Usage

### Deploy Command

Deploy contracts defined in a configuration file:

```bash
shefcraft deploy <file> [OPTIONS]
```

Options:
- `--account`: Account alias to deploy from (default: `shefcraft-demo`)
- `--network`: Network to deploy to (default: `starknet:testnet`)

Example:

```bash
shefcraft deploy deploy/project.json --account my-account --network starknet:testnet
```

### Check Command

Check deployed proxy contracts:

```bash
shefcraft check
```

## Project Structure

```
shefcraft/
├── contracts/              # Cairo smart contracts
│   ├── proxy.cairo        # Proxy contract
│   └── token/             # Token contracts
│       ├── erc20.cairo
│       └── erc20Upgradeable.cairo
├── deploy/                # Deployment configurations
│   └── project.json
├── shefcraft/             # Python package
│   ├── backend/          # Backend deployment logic
│   │   └── ape.py
│   ├── core/             # Core functionality
│   │   └── enums.py
│   └── main.py           # CLI entry point
└── tests/                # Test files
```

## How It Works

Shefcraft uses the proxy upgrade pattern to enable contract upgrades:

1. **Declaration**: The implementation contract (e.g., ERC20) is declared on Starknet
2. **Proxy Deployment**: A proxy contract is deployed that points to the implementation
3. **Initialization**: The proxy is initialized with contract-specific parameters
4. **Upgrade Path**: The proxy can be upgraded to point to new implementations while maintaining the same address

The proxy contract uses OpenZeppelin's proxy implementation, ensuring security and compatibility with standard upgrade patterns.

## Development

### Local Development Setup

1. Clone the repository
2. Install dependencies:

```bash
poetry install
```

3. Install Ape Starknet:

```bash
pip install ape-starknet
ape plugins install cairo starknet
```

### Using Ape Console

Start a local Starknet network and interact with contracts:

```bash
ape console --network starknet:local
```

#### Example: Deploy and Interact with ERC20

```python
# Load account
account = accounts.containers["starknet"].test_accounts[0]

# Declare ERC20 contract
erc20 = account.declare(project.token.erc20)

# Deploy ERC20
erc20_instance = project.token.erc20.deploy(
    "SHEFCRAFT",
    "SHF",
    6,
    10000,
    account.address,
    sender=account
)

# Interact with contract
erc20_instance.symbol()
# Returns: SHF

erc20_instance.totalSupply()
# Returns: 10000

erc20_instance.balanceOf(account.address)
# Returns: 10000
```

#### Example: Deploy Upgradeable ERC20

```python
# Calculate initializer selector
from starkware.starknet.public.abi import get_selector_from_name
selector = get_selector_from_name('initializer')

# Declare contracts
erc20_declared = account.declare(project.token.erc20Upgradeable)
account.declare(project.proxy)

# Prepare parameters
params = [
    "SHEFCRAFT",  # name
    "SHF",        # symbol
    6,            # decimals
    10000,        # initial_supply
    0,            # recipient (0 for now)
    account.address,  # owner
    account.address,  # proxy_admin
    account.address   # recipient
]

# Deploy proxy
proxy = project.proxy.deploy(
    erc20_declared.class_hash,
    selector,
    len(params),
    params,
    sender=account
)
```

### Testing on Testnet

1. Create an account on Starknet testnet:

```bash
ape starknet accounts create <ALIAS>
```

2. Fund your account with testnet ETH

3. Access testnet console:

```bash
ape console --network starknet:testnet
```

4. Load your account:

```python
account = accounts.load("<ALIAS>")
```

5. Deploy contracts using the same patterns as local development

## Dependencies

### Core Dependencies

- `typer`: CLI framework
- `rich`: Rich text and beautiful formatting in the terminal
- `click`: Command line interface creation
- `toml`: TOML file parsing
- `requests`: HTTP library

### Development Dependencies

- `pytest`: Testing framework
- `black`: Code formatter
- `pylint`: Linter
- `mypy`: Type checker
- `pre-commit`: Git hooks

## Architecture

Shefcraft is built on top of the Ape framework, which provides:

- Account management
- Network configuration
- Contract compilation and deployment
- Transaction management

The framework abstracts away the complexity of:

- Proxy contract deployment
- Initialization parameter encoding
- Contract declaration and class hash management
- Network-specific configurations

## Roadmap

Planned features:

- Fully deterministic and idempotent deployments
- Protostar compatibility
- Nile compatibility
- Automatic contract verification on StarkScan
- Support for additional contract types
- Deployment state management
- Upgrade command for existing contracts

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License.

## Resources

### Cairo Documentation

- [Proxy Upgrade Pattern](https://docs.openzeppelin.com/upgrades-plugins/1.x/proxies)
- [OpenZeppelin Proxies Cairo](https://docs.openzeppelin.com/contracts-cairo/0.4.0b/proxies)
- [OpenZeppelin ERC20 Cairo](https://github.com/OpenZeppelin/cairo-contracts/tree/ad399728e6fcd5956a4ed347fb5e8ee731d37ec4/src/openzeppelin/token/erc20)
- [Starknet Guide - Writing upgradeable contracts](https://medium.com/@EmpiricNetwork/starknet-guide-writing-upgradable-contracts-using-a-proxy-af3f107f238b)

### Ape Framework

- [Ape Documentation](https://docs.apeworx.io/)
- [Ape Starknet Plugin](https://github.com/ApeWorX/ape-starknet)

## Support

For issues, questions, or contributions, please open an issue on the GitHub repository or contact the maintainers.
