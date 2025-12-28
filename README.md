# MinIO Docker Compose
This repository demonstrates how to deploy a distributed MinIO object storage cluster using Docker Compose. The setup includes four MinIO nodes to ensure data redundancy and high availability, orchestrated with an Nginx load balancer to distribute traffic across the API and Console.

---

## Environment

- OS: Ubuntu Server 22.04 LTS
- Docker Compose: v2.26.1
- MinIO image tag: `RELEASE.2025-09-07T16-13-09Z`
- Nginx image tag: `1.29.2`

## Directory Structure
```shell
docker-minio
├── .env
├── docker-compose.yaml
├── nginx.conf
└── data
    ├── minio1
    │   ├── data1
    │   └── data2
    ├── minio2
    │   ├── data1
    │   └── data2
    ├── minio3
    │   ├── data1
    │   └── data2
    └── minio4
        ├── data1
        └── data2
```

## Usage Steps
1. Create project directory: `mkdir docker-minio; cd docker-minio`

2. Create the directories for data volumes (4-node cluster, 8 drives in total): `mkdir -p data/minio{1..4}/data{1..2}`

3. Prepare the environment file. The `.env` in this repository is ready to use; you only need to fill in the following variables:
    ```bash
    MINIO_ROOT_USER
    MINIO_ROOT_PASSWORD
    MINIO_SERVER_URL
    MINIO_BROWSER_REDIRECT_URL
    ```

4. Prepare the docker compose file. The docker-compose.yaml in this repository can be used directly.
   - This file is adapted from the official [repository](https://github.com/minio/minio): `minio/docs/orchestration/docker-compose/docker-compose.yaml`

5. Prepare the nginx configuration file. The nginx.config in this repository can be used directly.
   - This file is adapted from the official [repository](https://github.com/minio/minio): `minio/docs/orchestration/docker-compose/nginx.conf`

6. Start the cluster: `docker compose up -d`

---

## Using mc (MinIO Client) via One-off Container
If the mc tool is not available in your local environment, run the following operations using a temporary container.
Since a .env file is utilized, please execute the commands within the `docker-minio` directory. The content within `-c ""` can replace with any other mc commands.

- Create a Bucket:
    ```bash
    docker run --rm -it \
    --env-file .env \
    --network minio-net \
    --entrypoint=/bin/sh \
    minio/mc:RELEASE.2025-08-13T08-35-41Z \
    -c "
    mc alias set minio \$MINIO_SERVER_URL \$MINIO_ROOT_USER \$MINIO_ROOT_PASSWORD &&
    mc mb minio/aquarium
    mc ls minio
    "
    ```

- Empty a Bucket:
    ```bash
    docker run --rm -it \
    --env-file .env \
    --network minio-net \
    --entrypoint=/bin/sh \
    minio/mc:RELEASE.2025-08-13T08-35-41Z \
    -c "
    mc alias set minio \$MINIO_SERVER_URL \$MINIO_ROOT_USER \$MINIO_ROOT_PASSWORD &&
    mc rm --recursive --force minio/aquarium 
    mc ls minio
    "
    ```

- Upload a File:
    ```bash
    docker run --rm -it \
    --env-file .env \
    --network minio-net \
    -v "$(pwd)/marine_life/:/marine_life/:ro" \
    --entrypoint=/bin/sh \
    minio/mc:RELEASE.2025-08-13T08-35-41Z \
    -c "
    mc alias set minio \$MINIO_SERVER_URL \$MINIO_ROOT_USER \$MINIO_ROOT_PASSWORD &&
    mc put /marine_life/octopus.txt minio/aquarium
    mc put /marine_life/starfish.json minio/aquarium
    mc put /marine_life/whale.csv minio/aquarium
    mc ls minio/aquarium
    "
    ```

- Sync a Directory:
    ```bash
    docker run --rm -it \
    --env-file .env \
    --network minio-net \
    -v "$(pwd)/marine_life/:/marine_life/:ro" \
    --entrypoint=/bin/sh \
    minio/mc:RELEASE.2025-08-13T08-35-41Z \
    -c "
    mc alias set minio \$MINIO_SERVER_URL \$MINIO_ROOT_USER \$MINIO_ROOT_PASSWORD &&
    mc mirror --overwrite /marine_life/ minio/aquarium
    mc ls minio/aquarium
    "
    ```