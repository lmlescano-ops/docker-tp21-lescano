# docker-tp21

Actividad 21: Despliegue Docker con Portainer.

## Estructura
- `portainer/`: Portainer CE (puertos parametrizados en `.env`).
- `apps/`: code-server, grocy, nextcloud, duckdns, homarr, navidrome. immich (sin machine-learning) se activa con `--profile immich`.

## Despliegue
```bash
git clone https://github.com/lmlescano-ops/docker-tp21.git
cd docker-tp21/portainer && docker compose up -d
cd ../apps && echo "DUCKDNS_TOKEN=TU_TOKEN" > .env && docker compose up -d
docker compose --profile immich up -d   # opcional
```

## Puertos
Portainer 9000/9443, code-server 8443, grocy 9283, nextcloud 4443, homarr 7575, navidrome 4533, immich 2283.
