# How to Update your Drosera Nodes to v1.20.0 and Migrate from Holesky to Hoodi

### Claim faucet here:
 https://faucet.quicknode.com/ethereum/hoodi
 https://stakely.io/faucet/ethereum-hoodi-testnet-eth

## Install and update your Drosera
<pre>sudo apt update && sudo apt upgrade -y && \
sudo apt autoremove && \
sudo ufw allow ssh && \
sudo ufw allow 22 && \
sudo ufw allow 31313/tcp && \
sudo ufw allow 31314/tcp && \
sudo ufw enable</pre>

## Stop your Drosera Nodes
<pre>cd ~/Drosera-Network && sudo docker compose down -v</pre>

## Update your Drosera
<pre>bash curl -L https://app.drosera.io/install | bash && \ source ~/.bashrc && \ droseraup</pre>

## Edit your drosera.toml config
<pre>cd ~/Drosera-Network && nano drosera.toml</pre>

<pre>ethereum_rpc = "https://ethereum-hoodi-rpc.publicnode.com"
drosera_rpc = "https://relay.hoodi.drosera.io"
eth_chain_id = 560048
drosera_address = "0x91cB447BaFc6e0EA0F4Fe056F5a9b1F14bb06e5D"

[traps]

[traps.mytrap]
path = "out/HelloWorldTrap.sol/HelloWorldTrap.json"
response_contract = "0x183D78491555cb69B68d2354F7373cc2632508C7"
response_function = "helloworld(string)"
cooldown_period_blocks = 33
min_number_of_operators = 1
max_number_of_operators = 2
block_sample_size = 10
private_trap = true
whitelist = ["YOUR-ETH-ADDRESS"]
address = "TRAP-ADDRESS"

[traps.mytrap2]
path = "out/HelloWorldTrap.sol/HelloWorldTrap.json"
response_contract = "0x183D78491555cb69B68d2354F7373cc2632508C7"
response_function = "helloworld(string)"
cooldown_period_blocks = 33
min_number_of_operators = 1
max_number_of_operators = 2
block_sample_size = 10
private_trap = true
whitelist = ["YOUR-ETH-ADDRESS"]
address = "TRAP-ADDRESS"</pre>

`edit YOUR-ETH-ADDRESS with your EVM Address, TRAP-ADDRESS with your Trap Address on this link https://app.drosera.io/?filters=withTrapsOwned&userAddress=YOUR-ETH-ADDRESS`

## Updating your Trap Configuration
<pre>DROSERA_PRIVATE_KEY=EVM-PRIVATE-KEY drosera apply</pre>
`edit EVM-PRIVATE-KEY with your Metamask or EVM Private Key without 0x`

## Send Bloom Boost your Trap
https://app.drosera.io/?filters=withTrapsOwned&userAddress=YOUR-ETH-ADDRESS

**if error use this**
<pre>drosera bloomboost --private-key <EVM-PRIVATE-KEY> --trap-address <TRAP-ADDRESS> --eth-amount <ETH-AMOUNT-TO-STAKE></pre>

## Edit your docker-compose.yaml
<pre>cd ~/Drosera-Network && nano docker-compose.yaml</pre>
Replace with this :
<pre>version: '3'
services:
  drosera-operator1:
    image: ghcr.io/drosera-network/drosera-operator:latest
    container_name: drosera-operator1
    network_mode: host
    environment:
      - DRO__DB_FILE_PATH=./data/drosera.db
      - DRO__DROSERA_ADDRESS=0x91cB447BaFc6e0EA0F4Fe056F5a9b1F14bb06e5D
      - DRO__LISTEN_ADDRESS=0.0.0.0
      - DRO__DISABLE_DNR_CONFIRMATION=true
      - DRO__ETH__CHAIN_ID=560048
      - DRO__ETH__RPC_URL=https://ethereum-hoodi-rpc.publicnode.com
      - DRO__ETH__BACKUP_RPC_URL=https://0xrpc.io/hoodi
      - DRO__ETH__PRIVATE_KEY=${ETH_PRIVATE_KEY}
      - DRO__NETWORK__P2P_PORT=31313
      - DRO__NETWORK__EXTERNAL_P2P_ADDRESS=${VPS_IP}
      - DRO__SERVER__PORT=31314
    volumes:
      - drosera_data1:/data
    command: ["node"]
    restart: always

  drosera-operator2:
    image: ghcr.io/drosera-network/drosera-operator:latest
    container_name: drosera-operator2
    network_mode: host
    environment:
      - DRO__DB_FILE_PATH=./data/drosera.db
      - DRO__DROSERA_ADDRESS=0x91cB447BaFc6e0EA0F4Fe056F5a9b1F14bb06e5D
      - DRO__LISTEN_ADDRESS=0.0.0.0
      - DRO__DISABLE_DNR_CONFIRMATION=true
      - DRO__ETH__CHAIN_ID=560048
      - DRO__ETH__RPC_URL=https://0xrpc.io/hoodi
      - DRO__ETH__BACKUP_RPC_URL=https://ethereum-hoodi-rpc.publicnode.com
      - DRO__ETH__PRIVATE_KEY=${ETH_PRIVATE_KEY}
      - DRO__NETWORK__P2P_PORT=31315
      - DRO__NETWORK__EXTERNAL_P2P_ADDRESS=${VPS_IP}
      - DRO__SERVER__PORT=31316
    volumes:
      - drosera_data2:/data
    command: ["node"]
    restart: always

volumes:
  drosera_data1:
  drosera_data2:</pre>

## Update your Drosera Operator
<pre>sudo docker pull ghcr.io/drosera-network/drosera-operator:latest</pre>

## Setup your trap
<pre>drosera-operator register \
  --eth-rpc-url https://0xrpc.io/hoodi \
  --eth-private-key EVM-PRIVATE-KEY \
  --drosera-address 0x91cB447BaFc6e0EA0F4Fe056F5a9b1F14bb06e5D</pre>
`if error use this`
<pre>docker run -it ghcr.io/drosera-network/drosera-operator:latest register \
  --eth-rpc-url https://0xrpc.io/hoodi \
  --eth-private-key EVM-PRIVATE-KEY \
  --drosera-address 0x91cB447BaFc6e0EA0F4Fe056F5a9b1F14bb06e5D \
  --trap-config-address TRAP-ADDRESS</pre>
`edit EVM-PRIVATE-KEY with your Metamask without 0x and edit TRAP-ADDRESS on this link https://app.drosera.io/?filters=withTrapsOwned&userAddress=YOUR-ETH-ADDRESS`

## Opt-in your Operator Address ( If you use 2 Operator do it twice with different PrivateKeys )
<pre>docker run -it ghcr.io/drosera-network/drosera-operator:latest optin \
  --eth-rpc-url https://0xrpc.io/hoodi \
  --eth-private-key EVM-PRIVATE-KEY \
  --drosera-address 0x91cB447BaFc6e0EA0F4Fe056F5a9b1F14bb06e5D \
  --trap-config-address TRAP-ADDRESS</pre>

## Running your node
<pre>sudo docker compose up -d</pre>

### Command Help
( Running Node )
<pre>sudo docker compose up -d</pre> 
( Stop Node )
<pre>sudo docker compose down -v</pre>
( Check Logs )
<pre>sudo docker compose logs -f</pre> 



