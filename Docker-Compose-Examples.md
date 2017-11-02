**Docker Compose with Traefik**

```
version: '3'

services:
  webservice:
    image: repo/image:tag
    networks:
      - appnet
    deploy:
      labels:
        - "traefik.port=80"
        - "traefik.docker.network=appnet"
        - "traefik.frontend.rule=Host:domain.com,www.domain.com; PathPrefix: /"
      mode: replicated
      replicas: 1
      placement:
        constraints:
          - 'node.role==worker'

networks:
  appnet:
    external: true
```