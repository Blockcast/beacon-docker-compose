# cdn-compose

Docker Compose for installing CDN gateways.

## Install
Pulls the image associated with the service defined in the compose.yaml file:

```bash
docker compose pull
```

## Registration

Start Blockcast services:

```bash
docker compose up -d
```

Get Node info by running:
```bash
docker compose exec -u blockcast blockcastd blockcastd init
```

Register using the provided URL or by using the Hardware ID and Challenge Key manually.

## Proof of bandwidth

`pob` runs on every node and receives challenge traffic on UDP 56783. Behind a router or firewall, forward that port to the node. Behind one public IP only the node it is forwarded to can be proven.
