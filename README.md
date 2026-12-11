![Github Actions](https://github.com/hyperledger-labs/fablo/actions/workflows/test.yml/badge.svg?branch=main)

<h1><img src="./logo.svg" alt="Fablo"/></h1>

Fablo allows you to start Hyperledger Fabric network from a single config file. It's best for local development, CI processes and experimenting with various network configurations.

Fablo supports:

* Network providers: Hyperledger Fabric (classic) and Fabric-X (microservices & namespaces)
* Environment: Docker
* RAFT, solo and BFT consensus protocols
* Multiple organizations and channels
* Smart contracts: Chaincodes for Fabric (Node, Go, Java, CCaaS) and on-chain namespaces for Fabric-X
* REST API client for CA and chaincodes ([Fablo REST](https://github.com/fablo-io/fablo-rest))
* [Blockchain Explorer](https://github.com/hyperledger/blockchain-explorer) which can be enabled for each organization

Visit [SUPPORTED_FEATURES.md](SUPPORTED_FEATURES.md) to see the full list of features supported by Fablo.

### Supported Network Providers

Fablo supports two network providers via `global.provider`:
* **Hyperledger Fabric (`fabric`, default):** The classic Fabric architecture with monolithic peers, ordering nodes, and smart contracts deployed as chaincodes.
* **Fabric-X (`fabric-x`):** The next-generation architecture featuring decoupled committer microservices, ARMA BFT consensus ordering clusters, and smart contracts governed via on-chain namespaces.

To let AI agents start and manage a network, run `fablo mcp` and see the [Fablo MCP server](mcp/README.md), powered by Jaiph.

## See it in action

[&gt;&gt;&gt; Watch the demo &lt;&lt;&lt;](https://www.youtube.com/watch?v=5yn3_g6Cybw)

## Quick start

```bash
curl fablo.io/install.sh | bash
./fablo init node rest
./fablo up
```

This will create a local Hyperledger Fabric network with a sample Node.js chaincode (using the `node` parameter) and a REST API client (using the `rest` parameter).
After a few minutes, the entire network will be set up and running.

You can check the running nodes using `docker ps` or `docker stats`. You can also query the network via the command line (`fablo chaincode invoke` or `fablo chaincode query`), use the REST API client (see [Fablo REST](https://github.com/fablo-io/fablo-rest)), or view the network topology in the `fablo-target/network-topology.mmd` Mermaid diagram.

## Installation

Fablo is distributed as a single shell script that uses a Docker image to generate the network configuration.
To install it locally in your project directory:

```bash
curl fablo.io/install.sh | bash
# OR
curl fablo.io/fablo.sh > fablo && chmod +x fablo
```

To install it globally on your system:

```bash
sudo curl fablo.io/fablo.sh -o /usr/local/bin/fablo && sudo chmod +x /usr/local/bin/fablo
```

To install a given version use:

```bash
curl https://github.com/hyperledger-labs/fablo/releases/download/<version>/fablo.sh
```

To change version of current installation:

```bash
fablo use <version>
```

Note: If you install Fablo as a local script, you call it as `./fablo <command>`.
If you install it globally, you call `fablo <command>`.
For the simplicity we will refer to it as `fablo`.

###Troubleshooting for WSL2 & Ubuntu Users 
If you are running Fablo on **Windows Subsystem for Linux (WSL2)**, you may encounter environment-specific issues. Here are the recommended fixes:

* **Docker V2 Syntax:** Ensure you use `docker compose` (with a space) instead of `docker-compose`.
* **Socket Permissions: **If you get a "permission denied" error, run:
   `sudo chmod 666 /var/run/docker.sock`

* **WSL2 Integration:** Confirm that "WSL2 Integration" is enabled in Docker Desktop settings for your specific Ubuntu distribution. 

## Basic usage

```bash
fablo up /path/to/fablo-config.json
```

The `up` command creates the initial configuration and starts the Hyperledger Fabric network on Docker.
The network configuration is saved in `$(pwd)/fablo-target`.
You can then manage the network with other commands such as `stop`, `start`, `down`, and `prune`.

The Fablo configuration file describes the network topology: root organization, other organizations, channels, and chaincodes (or namespaces for Fabric-X).
See the [samples](https://github.com/hyperledger-labs/fablo/blob/main/samples/) or [Fablo config](https://github.com/hyperledger-labs/fablo#fablo-config) section for examples.

There are two basic use cases.
You may use Fablo to start and manage the network for development purposes, test different network topologies, run it in CI environment etc.
In this case you should keep `fablo-target` directory intact and out of the version control.
Fablo will manage it locally.

On the other hand you can use Fablo to generate initial network configuration, keep it in version control and tweak for specific requirements.
In this case, however, you should use the generated `fabric-docker.sh` instead of the `fablo` script.

## Managing the network

### init

```bash
fablo init [node] [rest] [dev] [ccaas] [gateway] [--set <path>=<value> ...]
```

Creates a simple network configuration file (`fablo-config.json`) in the current directory.
This is a good starting point for your Fablo journey or to set up a quick prototype. 

The generated network configuration includes an orderer organization with two BFT orderer nodes and a peer organization with two peers.
It uses Fabric version `3.1.5` with TLS enabled.

The `fablo init` command accepts several optional parameters (order doesn't matter):
* `node` - copies a sample Node.js chaincode into `chaincodes/chaincode-kv-node` and adds it to the config
* `rest` - enables [Fablo REST](https://github.com/fablo-io/fablo-rest) for every organization in the generated config
* `dev` - when you use it together with `node`, the sample chaincode becomes a CCaaS chaincode with the source code mounted, so it reloads when you change the code
* `ccaas` - adds a sample CCaaS chaincode that runs from a prebuilt image. You cannot combine it with `node` or `dev`
* `gateway` - copies a sample Node.js gateway app into `gateway/node`. It does not change the config file

Sample command:

```bash
fablo init node dev
```

#### Fabric-X

```bash
fablo init fabric-x [--set <path>=<value> ...]
```

Creates a starter configuration for the Fabric-X provider (`global.provider: "fabric-x"`), featuring an application organization (`Org1`), a single channel `mychannel`, and a smart contract namespace `mynamespace`.
Use `--set fabricX.orderer.partyCount=4` for the four party ARMA BFT orderer profile (defaults to 1-party).
You cannot combine `fabric-x` with `node`, `rest`, `dev`, `ccaas`, or `gateway`.

**Basic Fabric-X Workflow:**

```bash
# 1. Initialize Fabric-X starter configuration
fablo init fabric-x

# 2. Validate configuration
fablo validate

# 3. Generate artifacts and launch containers
fablo up

# 4. Initialize declared namespaces on the ledger
fablo namespace init

# 5. Query active namespaces
fablo namespace list

# 6. Stop containers without destroying data
fablo stop

# 7. Reset network (wipes ledger state and restarts fresh)
fablo reset
```

Other supported Fabric-X lifecycle commands include `fablo start` (resumes stopped containers), `fablo down` (stops containers and removes data and crypto material), and `fablo prune` (removes containers and deletes the `fablo-target` directory).

#### Custom overrides

```bash
# Single override
fablo init --set global.fabricVersion=2.5.16

# Multiple overrides
fablo init --set global.tls=false --set orgs[1].peer.db=CouchDb

# With positional arguments
fablo init node --set global.fabricVersion=3.0.0 --set orgs[1].peer.instances=5

# Nested paths
fablo init --set global.monitoring.loglevel=debug --set channels[0].name=my-channel2
```

### generate

```bash
fablo generate [/path/to/fablo-config.json|yaml [/path/to/fablo/target]]
```

Generates network configuration files in the specified directory.
Default config file path is `$(pwd)/fablo-config.json` or `$(pwd)/fablo-config.yaml`, default directory is `$(pwd)/fablo-target`.
If you specify a different directory, you lose Fablo support for other commands.

If you want to use Fablo only to generate the Hyperledger Fabric network configuration, you can provide a target directory parameter or copy the generated `fablo-target` directory content to your desired directory and add it to version control.
Note that generated files may contain variables with paths on your disk and generated crypto material for Hyperledger Fabric.
Review the files before committing to version control.

### up

```bash
fablo up [/path/to/fablo-config.json|yaml]
```

Starts the Hyperledger Fabric network for the given Fablo configuration file, creates channels, and installs and deploys chaincodes (package / install / approve / commit).
If the `fablo-target` directory is missing or empty, Fablo runs the `generate` command for the given config file first.
If the network is already generated and the config file has changed since then, `up` stops with an error and prints the difference, so you have to run `prune` or `recreate` before the change takes effect.

### down, start, stop

```bash
fablo <down | start | stop>
```

Downs, starts, or stops the Hyperledger Fabric network for the configuration in the current directory.
This is similar to the down, start, and stop commands for Docker Compose.

### prune

```bash
fablo prune
```

Downs the network and removes the `fablo-target` directory.

### reset and recreate

```bash
fablo reset
fablo recreate [/path/to/fablo-config.json|yaml]
```

* `reset` - combines down and up steps. Network state is lost, but the configuration is kept intact. Useful when you want a fresh network instance without any state.
* `recreate` - prunes the network, generates new config files, and starts the network. Useful when you've edited the `fablo-config` file and want to start a newer network version in one command.    

### validate

```bash
fablo validate [/path/to/fablo-config.json|yaml]
```

Validates the network configuration against the schema and with extra checks across fields, and suggests necessary changes or additional tweaks.
It is a separate command, so `generate` and `up` do not run it for you.

### export-network-topology

```bash
fablo export-network-topology [/path/to/fablo-config.json|yaml [outputFile.mmd]]
```

- `outputFile.mmd`: (optional) Path to the output Mermaid file. Defaults to `network-topology.mmd`.

Sample command:

```bash
fablo export-network-topology fablo-config.json network-topology.mmd
```

You can visualize the output using any Mermaid-compatible tool or online editor.

### extend-config 

```bash
fablo extend-config [/path/to/fablo-config.json|yaml]
```

Reads the Fablo config file, fills in the default and computed values, and prints the extended config as JSON on standard output. It does not write any file, so it is mostly useful for debugging. 

### snapshot and restore

Fablo supports saving state snapshots (backups) of the network and restoring them.
It saves all network artifacts, certificates, and data from CA, orderer, and peer nodes.
Note that the snapshot does not contain the Fablo config file and chaincode source code, as both can be located outside the Fablo working directory.

Snapshotting is useful if you want to preserve the current state of a network for future use (testing, sharing the network state, courses, etc.).

```bash
fablo snapshot <target-snapshot-path>
```

To restore a snapshot into the current directory, run:

```bash
fablo restore <source-snapshot-path> [hook-command]
```

The optional hook command is a Bash command that Fablo runs in the restored directory before it creates the containers.

Example:

1. Assume you have a working network with some state.
2. Run `./fablo snapshot /tmp/my-snapshot`. This creates a file `/tmp/my-snapshot.fablo.tar.gz` with the network state. You don't need to stop the network before making a snapshot.
3. Run `./fablo prune` to destroy the current network. If the network is present, Fablo won't be able to restore the new one from backup.
4. Run `./fablo restore /tmp/my-snapshot` to restore the network.
5. Run `./fablo start` to start the restored network.
6. When running external chaincodes (CCAAS), run `./fablo chaincodes install` to start the CCAAS container

Typically, a snapshot of a network with little data will be less than 1 MB, making it easy to share.

### fabric-docker.sh

The `fabric-docker.sh` script is generated alongside the Docker network configuration.
It supports `up`, `down`, `start`, `stop`, `reset`, the `chaincode` and `chaincodes` commands, the `channel` commands and `snapshot`, and they work the same way as in `fablo`.
Commands such as `init`, `generate`, `validate`, `prune`, `recreate`, `restore` and `use` are handled by the `fablo` script itself.
Essentially, `fablo` forwards the remaining commands to `fabric-docker.sh`.

If you want to use Fablo for network configuration setup only, the `fabric-docker.sh` file allows you to manage the network.

## Managing chaincodes

> **Note:** Chaincode commands apply to classic Hyperledger Fabric networks (`global.provider: "fabric"`). For Fabric-X networks, smart contracts are governed as on-chain namespaces via `fablo namespace` commands; see [Managing namespaces (Fabric-X)](#managing-namespaces-fabric-x).

### chaincode(s) install

```bash
fablo chaincodes install
```
Installs all chaincodes. This might be useful if Fablo fails to install them automatically.

To install a single chaincode defined in the Fablo config file, run:

```bash
fablo chaincode install <chaincode-name> <version>
```

### chaincode upgrade

```bash
fablo chaincode upgrade <chaincode-name> <version>
```

Upgrades the chaincode with the given name on all relevant peers.
The chaincode directory is specified in the Fablo config file.

### chaincode invoke
Invokes a chaincode with the specified parameters.

```
fablo chaincode invoke <peer_domains_comma_separated> <channel_name> <chaincode_name> <command> [transient]
```

Sample command:

```
fablo chaincode invoke "peer0.org1.example.com" "my-channel1" "chaincode1" '{"Args":["KVContract:put", "name", "Willy Wonka"]}'
```

### chaincode query

Queries a chaincode on a single peer. Transient data is optional.

```
fablo chaincode query <peer_domain> <channel_name> <chaincode_name> <command> [transient]
```

Sample command:

```
fablo chaincode query "peer0.org1.example.com" "my-channel1" "chaincode1" '{"Args":["KVContract:get", "name"]}'
```

### chaincodes list

Lists the chaincodes installed on the given peer for the given channel.
The peer is given as its full domain, for example `peer0.org1.example.com`, and the channel is given by name.

```
fablo chaincodes list <peer_domain> <channel_name>
```

Sample command:

```
fablo chaincodes list peer0.org1.example.com my-channel1
```

### Achieving chaincode hot reload

Hot reload of chaincode code is a way to speed up development.
In this case, chaincodes don't need to be upgraded each time, but they are run locally.

Fablo supports two options for achieving hot code reload in chaincodes:
1. Using Hyperledger Fabric [peer dev mode](https://hyperledger-fabric.readthedocs.io/en/release-2.4/peer-chaincode-devmode.html)
2. Using CCaaS chaincode type with the chaincode process running inside the container

The peer dev mode approach is simpler but has some trade-offs.

| Peer dev mode | CCaaS |
|---------------|-------|
| You run the chaincode process locally (simpler setup) | Fablo runs the process in CCaaS container with chaincode volume mounted |
| non-TLS only | supports TLS |
| global per network | set for individual chaincodes |

#### Peer dev mode

The simplest way to try Fablo with dev mode is as follows:

1. Ensure you have `global.peerDevMode` set to `true` and `global.tls` set to `false` in `fablo-config.json`.
2. Start the network with `fablo up`.
   Because dev mode is enabled, chaincode containers don't start.
   Instead, Fablo approves and commits chaincode definitions from the Fablo config file.
3. Start the chaincode process locally.
   Note: If you have multiple peers you want to use, you need to start a separate chaincode process for each peer.

**For Node.js chaincode:**

Install npm dependencies and start the sample chaincode with:
   ```bash
   (cd chaincodes/chaincode-kv-node && nvm use && npm i && npm run start:watch)
   ```
   Now, when you update the chaincode source code, it will be automatically refreshed on the Hyperledger Fabric network.

The relevant scripts in `package.json` look like:

```json
  "scripts": {
    ...
    "start:dev": "fabric-chaincode-node start --peer.address \"127.0.0.1:8541\" --chaincode-id-name \"chaincode1:0.0.1\" --tls.enabled false",
    "start:watch": "nodemon --exec \"npm run start:dev\"",
    ...
  },
```

**For Java Chaincode:**

Build and run the Java chaincode locally. As a sample, you can use the chaincode from the Fablo source code in the `samples/chaincodes/java-chaincode` directory. Ensure a proper relative path is provided in the Fablo config.

```bash
cd samples/chaincodes/java-chaincode
./run-dev.sh
```

The `run-dev.sh` script will:
- Build the chaincode using Gradle's shadowJar task
- Read from Docker the host port mapped to port 7050 of the `peer0.org1.example.com` container
- Check that the port accepts connections, and stop with an error if it does not
- Start the chaincode with debug logging enabled and connect it to that port

For local development and review:
- The chaincode runs with the name `chaincode1:0.0.1` on channel `my-channel1`
- Debug level logging is enabled via `CORE_CHAINCODE_LOGLEVEL=debug`
- You can modify the Java code and rebuild/restart to see changes

### CCaaS to achieve chaincode hot reload

To achieve hot reload for both TLS and non-TLS setups, use the CCaaS feature in combination with `chaincodeMountPath` and `chaincodeStartCommand` parameters.
This way, you can start chaincode processes in CCaaS containers while having chaincode source code mounted, and reload when the code changes.

This approach has several benefits:
* It works for both TLS and non-TLS
* You can have only some chaincodes running in hot reload mode while others run in regular containers
* Fablo manages starting chaincode processes

You can initialize a network with a sample setup by running the `fablo init` command:

```
fablo init dev node
```

This produces the following chaincode configuration:

```json
  "chaincodes": [
    {
      "name": "chaincode1",
      "version": "0.0.1",
      "channel": "my-channel1",
      "lang": "ccaas",
      "image": "hyperledger/fabric-nodeenv:${FABRIC_NODEENV_VERSION:-2.5}",
      "chaincodeMountPath": "$CHAINCODES_BASE_DIR/chaincodes/chaincode-kv-node",
      "chaincodeStartCommand": "npm run start:watch:ccaas",
      "privateData": []
    }
  ],
  "hooks": {
    "postGenerate": "npm i --prefix ./chaincodes/chaincode-kv-node"
  }
```

You can find a full end-to-end example in one of our test scripts [test-01-v3-simple.sh](e2e-network/docker/test-01-v3-simple.sh).


## Managing namespaces (Fabric-X)

For the Fabric-X provider (`global.provider: "fabric-x"`), smart contracts are managed as on-chain namespaces rather than classic chaincode packages.

### namespace init

Creates and commits declared namespaces on the running Fabric-X ledger using `fxconfig`:

```bash
# Create all namespaces declared in fablo-config.json
fablo namespace init

# Or initialize only a specific namespace
fablo namespace init <namespace-name>
```

App-level submit/query transactions require an initialized namespace. If a namespace already exists, Fablo detects it and skips it.

### namespace list

Queries and lists committed namespaces from the running Fabric-X ledger:

```bash
# Query using the default organization (first org)
fablo namespace list

# Or query using a specific organization's credentials
fablo namespace list [org_name_or_slug]
```

You can find a complete working multi-organization Fabric-X configuration in [samples/fablo-config-fabric-x-2orgs.json](samples/fablo-config-fabric-x-2orgs.json) and an end-to-end test script in [test-08-fabric-x.sh](e2e-network/docker/test-08-fabric-x.sh).


## Channel scripts

### channel help

```bash
fablo channel --help
```
Use it to list all available channel commands.
Commands are generated using fablo-config.json to cover all cases (queries for each channel, organization, and peer).

### channel list
 
```bash
fablo channel list org1 peer0
```
Lists all channels for the given peer.

### channel getinfo

```bash
fablo channel getinfo channel_name org1 peer0
```
Prints channel info, such as current block height for the given peer

### channel fetch config

```bash
fablo channel fetch config channel_name org1 peer0 [file_name.json]
```

Fetches the latest config block, decodes it, and writes it to a JSON file.

### channel fetch raw block

```bash
fablo channel fetch <oldest|newest|block-number> channel_name org1 peer0 [file_name]
```

Fetches the oldest, newest, or a block with the given number, and writes it to a file.
The default file name is the block name with the `.block` extension.

## Utility commands

### version

```bash
fablo version [--verbose | -v]
```
Prints the current Fablo version and build information as JSON.
With the optional `-v` or `--verbose` flag, it also prints the range of Fablo config versions this version supports.

### mcp

```bash
fablo mcp </path/to/network>
```

Starts an MCP server over stdio, so that AI agents can start and manage the network in the given directory. The directory is required and must exist.
It requires [Jaiph](https://jaiph.org/).
See the [Fablo MCP server](mcp/README.md) for the tools and client setup.

### use

```bash
fablo use
```   

Lists all available Fablo versions.

### use <version-number>

```bash
fablo use <version-number>
```   

Switches the current script to the selected version.

## Fablo config

The Fablo config is a single JSON or YAML file that describes the desired Hyperledger Fabric network topology (network settings, CA, orderer, organizations, peers, channels, chaincodes).
It must be compatible with the [schema](https://github.com/hyperledger-labs/fablo/releases/download/2.6.0/schema.json), which the `fablo validate` command checks.
You can generate a basic config with the `./fablo init` command.
See the [samples](https://github.com/hyperledger-labs/fablo/blob/main/samples/) directory for more complex examples.

The basic structure of a Fablo configuration file is as follows:

```json
{
  "$schema": "https://github.com/hyperledger-labs/fablo/releases/download/2.6.0/schema.json",
  "global": { ... },
  "orgs": [ ... ],
  "channels": [ ... ],
  "chaincodes": [ ... ],
  "namespaces": [ ... ],
  "fabricX": { ... }
}
```

### global

Example:

```json
  "global": {
    "fabricVersion": "2.5.16",
    "tls": false,
    "peerDevMode": false,
    "monitoring": {
      "loglevel": "debug"
    },
    "tools": {
      "explorer": false
    }
  },
```

Available fields in the `global` section are:

* `fabricVersion` - the Hyperledger Fabric version to use (required)
* `tls` - whether to enable TLS in the network (required)
* `engine` - `docker` (default) or `kubernetes`
* `provider` - `fabric` (default) or `fabric-x`
* `peerDevMode` - whether to run peers in dev mode (default: `false`)
* `monitoring.loglevel` - `debug`, `info` (default) or `warn`
* `tools.explorer` - whether to run one Blockchain Explorer for all organizations (default: `false`)
* `fabricImages` - Docker image overrides, described below

When `provider` is `fabric-x`, the network runs with the Fabric-X provider: `engine` must be `docker`, `tls` must be `true`, `peerDevMode` must be `false`, `channels` must contain exactly one channel, `chaincodes` must be empty (namespaces are used instead), and Explorer and Fablo REST are not supported.

Docker Engine 29 or newer requires Fabric `2.5.15+` or `3.1.4+` when peers build and launch classic chaincode containers. Older Fabric releases require a compatible Docker Engine or external chaincode services.

### global.fabricImages

`global.fabricImages` is optional and lets you replace the Docker images Fablo uses.
Example:

```json
"fabricImages": {
  "peer": "hyperledger/fabric-peer:3.1.5",
  "orderer": "hyperledger/fabric-orderer:3.1.5",
  "tools": "ghcr.io/fablo-io/fabric-tools:3.1.3"
}
```

The supported keys are `peer`, `orderer`, `ca`, `tools`, `ccenv`, `baseos`, `javaenv` and `nodeenv`.
If you give an image without a tag or a digest, Fablo appends the tag that matches your `global.fabricVersion`.

For Fabric `3.x`, the default `tools` image repository is `ghcr.io/fablo-io/fabric-tools`, and for older versions it is `hyperledger/fabric-tools`.
The other images default to the `hyperledger` repository, for example `hyperledger/fabric-peer`.

### orgs

Example:

```json
  "orgs": [
    {
      "organization": {
        "name": "Org1",
        "domain": "org1.example.com"
      },
      "peer": {
        "instances": 2,
        "db": "LevelDb"
      },
      "orderers": [{
        "groupName": "group1",
        "type": "raft",
        "instances": 3
      }],
      "tools": {
        "fabloRest": true,
        "explorer": true
      }
    },
    ...
  ],
```

Other available parameters for entries in the `orgs` array are:

 * `organization.mspName` (default: `organization.name + 'MSP'`)
 * `ca.prefix` (default: `ca`)
 * `ca.db` (default: `sqlite`, other: `postgres`, `mysql`)
 * `peer.prefix` (default: `peer`)
 * `peer.anchorPeerInstances` (default: the value of `peer.instances`, so all peers are anchor peers)
 * `orderers` (defaults to empty: `[]`)
 * `orderers.prefix` (default: `orderer`)
 * `tools.explorer` - whether to run Blockchain Explorer for the organization (default: `false`)
 * `tools.fabloRest` - whether to run Fablo REST for the organization (default: `false`)
 
### property `peer.db`:
- Can be `LevelDb` (default) or `CouchDb`.  

### property `orderers`:
- Is optional as some organizations may have orderers defined, but others don't.
- At least one orderer group is required to run the Fabric network (requirement is validated before run).
- If you want to spread orderers in a group between many organizations, use the same `groupName` in every group definition.
- The property `orderers.type` can be `solo`, `raft` or `BFT`. We do not support the Kafka orderer.

### channels

Example:

```json
  "channels": [
    {
      "name": "my-channel1",
      "ordererGroup": "group1",
      "orgs": [
        {
          "name": "Org1",
          "peers": [
            "peer0",
            "peer1"
          ]
        },
        {
          "name": "Org2",
          "peers": [
            "peer0"
          ]
        }
      ]
    },
    ...
  ],
```

- Property `ordererGroup` is optional (defaults to the first orderer group found). If you want to handle a channel with a different orderer group, define it in `orgs` and pass its `groupName` here.

### chaincodes

Example:

```json
  "chaincodes": [
    {
      "name": "chaincode1",
      "version": "0.0.1",
      "lang": "node",
      "channel": "my-channel1",
      "directory": "./chaincodes/chaincode-kv-node",
      "privateData": [
        {
          "name": "org1-collection",
          "orgNames": ["Org1"]
        }
      ]
    },
    {
      "name": "chaincode2",
      "version": "0.0.1",
      "lang": "java",
      "channel": "my-channel2",
      "directory": "./chaincodes/chaincode-java-simple"
    }
  ]
```

The property `lang` can be `golang`, `java`, `node`, or `ccaas`.

The `privateData` parameter is optional and holds a list of private data collections. You don't need to define any collection for the chaincode. By default, there is none (just the implicit private data collection which is default in Fabric).

The `directory` parameter is required for `golang`, `java` and `node` chaincodes, and the `image` parameter is required for `ccaas` chaincodes.

Other available parameters for entries in the `chaincodes` array are:

* `init` - initialization arguments, used from Hyperledger Fabric 3.0.0 up and ignored below it (default: `{"Args":[]}`)
* `initRequired` - whether the chaincode requires an initialization transaction, used on Hyperledger Fabric 2.x and ignored from 3.0.0 up (default: `false`)
* `endorsement` - the endorsement policy for the chaincode. On Hyperledger Fabric 2.x there is no default, so Fabric applies its own. From 3.0.0 up Fablo builds a policy that requires every organization on the channel, such as `AND ('Org1MSP.member')`
* `chaincodeMountPath` (`ccaas` only) - chaincode mount path. If provided, the given directory is mounted inside the Docker container and becomes the container working directory.
* `chaincodeStartCommand` (`ccaas` only) - chaincode start command. If provided, this command is used as the Docker container command.



### hooks

Hooks in Fablo are Bash commands to be executed after specific events.
Supported hooks:

- `postGenerate` — executed after the network config is generated (after `./fablo generate`, executed separately or automatically by `./fablo up`).
- `postStart` — executed after the network is started (after `./fablo up` or `./fablo start`).

Example `postGenerate` hook that changes `MaxMessageCount` to 1 in generated Hyperledger Fabric config:

```json
  "hooks": {
    "postGenerate": "perl -i -pe 's/MaxMessageCount: 10/MaxMessageCount: 1/g' \"./fablo-target/fabric-config/configtx.yaml\""
  }
```

Example `postStart` hook that waits for peers to be ready or performs any additional bootstrap actions:

```json
  "hooks": {
    "postStart": "echo 'Network started' && ./fablo-target/fabric-docker.sh channel list org1 peer0"
  }
```

Generated hooks are saved in `fablo-target/hooks`.


### namespaces (Fabric-X)

For the Fabric-X provider, `namespaces` defines smart contract namespaces committed to the ledger. Each namespace requires a `name`.

Policy selection: A namespace may define either `orgs` or `policy`, but not both. If neither is specified, Fablo defaults to an `AND` policy covering all channel organizations.

Custom multi-organization namespace example:

```json
"namespaces": [
  {
    "name": "mynamespace",
    "orgs": [
      "Org1",
      "Org2"
    ]
  },
  {
    "name": "audit_ns",
    "policy": "OR('Org1MSP.member', 'Org2MSP.member')"
  }
]
```

- `name`: Lowercase letters, digits, and underscores only (`^[a-z0-9_]+$`), max 60 characters (no hyphens allowed).
- `orgs`: Channel organizations whose MSPs govern this namespace (e.g. `["Org1", "Org2"]`). Fablo automatically generates an `AND` endorsement policy across all listed organizations.
- `policy`: Raw Fabric endorsement policy expression (e.g. `AND('Org1MSP.member')`). Mutually exclusive with `orgs`.

### fabricX (Fabric-X)

The `fabricX` section configures provider-specific settings, including the ARMA BFT consensus ordering cluster topology.

Default 1-party orderer example (scaffolded by `fablo init fabric-x`):

```json
"fabricX": {
  "orderer": {
    "parties": [
      {
        "organization": {
          "name": "Orderer",
          "domain": "orderer.example.com",
          "mspName": "OrdererOrdererMSP"
        }
      }
    ]
  }
}
```

- **Orderer Topologies:** Fablo supports **1-party** (development, PartyID 1 with 4 ordering containers) or **4-party** (Byzantine Fault Tolerant, Parties 1 to 4 with tolerance for up to one faulty or Byzantine node, 16 ordering containers total) setups.
- **Ordering Microservices:** Each party runs a router (:7050), batcher (:7051), consenter (:7052), and assembler (:7053).
- **Committer Stacks:** Each application organization defined on the channel runs a dedicated 6-container committer stack (coordinator, verifier, validator, sidecar on host port 4001+, query-service on host port 7001+, and a PostgreSQL 18.3 database).
- **Scope & Boundaries:** Docker Compose only, single channel, TLS required, no classic chaincodes (namespaces are used instead), and no Explorer or Fablo REST.
- **Full Sample:** See [samples/fablo-config-fabric-x-2orgs.json](samples/fablo-config-fabric-x-2orgs.json) for a complete working multi-organization configuration file.


### Sample YAML config file

```yaml
---
"$schema": https://github.com/hyperledger-labs/fablo/releases/download/2.6.0/schema.json
global:
  fabricVersion: 2.5.16
  tls: false
orgs:
  - organization:
      name: Orderer
      domain: root.com
    orderers:
      - groupName: group1
        prefix: orderer
        type: solo
        instances: 1 
  - organization:
      name: Org1
      domain: org1.example.com
    tools:
      fabloRest: true
      explorer: true
    peer:
      instances: 2
  - organization:
      name: Org2
      domain: org2.example.com
    peer:
      instances: 1
channels:
  - name: my-channel1
    orgs:
      - name: Org1
        peers:
          - peer0
          - peer1
      - name: Org2
        peers:
          - peer0
chaincodes:
  - name: and-policy-chaincode
    version: 0.0.1
    lang: node
    channel: my-channel1
    endorsement: AND('Org1MSP.member', 'Org2MSP.member')
    directory: "./chaincodes/chaincode-kv-node"
    privateData:
      - name: org1-collection
        orgNames:
          - Org1
```

## Kubernetes support

Fablo can generate a FabricOps `FabricNetwork` manifest and use FabricOps as the
Kubernetes engine. This path is intended for Kubernetes-backed Fabric networks,
while the default Docker engine remains the local-development path.

Requirements:

* A Kubernetes cluster selected in your current `kubectl` context
* FabricOps installed in the target cluster
* `fabricopsctl` installed in `PATH` for `fablo chaincode invoke` and `fablo chaincode query`
* `global.engine` set to `kubernetes`
* CCaaS chaincodes with prebuilt `image` values
* `global.tls` set to `true` when channels are declared

The TLS requirement is specific to the FabricOps-backed Kubernetes engine.
Docker-based Fablo networks can still use non-TLS development configurations,
but FabricOps uses production-shaped channel participation, admin, lifecycle,
and CCaaS flows that require TLS material once channels are bootstrapped.

Example:

```bash
fablo up samples/fablo-config-hlf2-1org-1chaincode-k8s.json
```

If FabricOps is not installed, the generated Kubernetes script stops before
applying the manifest and points to the FabricOps installation instructions.
For chaincode operations, install the FabricOps CLI:

```bash
go install github.com/LF-Decentralized-Trust-labs/FabricOps/cmd/fabricopsctl@latest
export PATH="$(go env GOPATH)/bin:$PATH"
```

If `go install` succeeds but `fabricopsctl` is still not found, make the PATH
export permanent in your shell profile, for example `~/.zshrc`.

## Other features

### Connection profiles

Fablo will generate connection profiles for each organization defined in the configuration.
You can find them in the `fablo-target/fabric-config/connection-profiles` directory in `json` and `yaml` format.

### REST API

Fablo is integrated with a simple REST API for CA and chaincodes, supported by [Fablo REST](https://github.com/fablo-io/fablo-rest).
To use it, set `"tools": { "fabloRest": true }` for your organization.
Visit the [Fablo REST](https://github.com/fablo-io/fablo-rest) project for more documentation.

### Blockchain Explorer

Fablo can run [Blockchain Explorer](https://github.com/hyperledger/blockchain-explorer) for you on Fabric v2. It is not supported on Fabric v3.
Set `"tools": { "explorer": true }` for your organization if you want to use it per organization, or set the same value in the `global` section of the config if you want to use one global Explorer for all organizations.

## AI agent skill

The reusable [Fablo skill](skills/fablo/SKILL.md) helps coding agents configure, validate, run, and troubleshoot Fablo networks, with safeguards for destructive operations and sensitive network artifacts.
Install it with the [skills CLI](https://github.com/vercel-labs/skills), which detects your agents and copies the skill into their skill directories:

```bash
npx skills add hyperledger-labs/fablo --skill fablo
```

Add `-g` to install it for your user instead of the current project, or `-a <agent>` to choose the agent, for example `-a claude-code`.

## Contributing

We'd love to have you contribute! Please refer to our [contribution guidelines](https://github.com/hyperledger-labs/fablo/blob/main/CONTRIBUTING.md) for details.

## Testimonials

Fablo was originally created at [SoftwareMill](https://softwaremill.com) by [@Hejwo](https://github.com/Hejwo/) and [@dzikowski](https://github.com/dzikowski/).
In December 2021, Fablo joined [Hyperledger Labs](https://labs.hyperledger.org/).

## Talks
* [Inside the LFDT Mentorship Program: Real Stories, Real Impact](https://www.youtube.com/live/gWiO5gcssX0) - [@umegbewe](https://github.com/umegbewe), [@dpereowei](https://github.com/dpereowei), and [@OsamaRab3](https://github.com/OsamaRab3) among others are talking about their experiences in as mentors and mentees in 2025 LF Decentralized Trust Mentorship Program (March 2026).
* [Lightning Talk: Fablo - Maintainer Days 2026](https://www.youtube.com/watch?v=-0ku-u0XfFI) - [@umegbewe](https://github.com/umegbewe) (January 2026)
* [Simplifying Fabric Dev: New Features in Fablo](https://www.youtube.com/watch?v=5yn3_g6Cybw) by [@dzikowski](https://github.com/dzikowski), [@dpereowei](https://github.com/dpereowei), and [@OsamaRab3](https://github.com/OsamaRab3) (November 2025)
* [An Introduction to FABLO: a tool to generate a Hyperledger Fabric blockchain network](https://www.youtube.com/live/WNyxB463mQI) by [@Hejwo](https://github.com/Hejwo) (September 2021)
* [Kick-off your Hyperledger Fabric network](https://www.youtube.com/watch?v=JqPNozCtHkQ) by [@Hejwo](https://github.com/Hejwo) (Feburary 2021; Fablo was called "Fabrica" at that time)
