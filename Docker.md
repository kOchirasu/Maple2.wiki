Docker images are automatically published:
- [maple2-world](https://github.com/kOchirasu/Maple2/pkgs/container/maple2-world)
- [maple2-login](https://github.com/kOchirasu/Maple2/pkgs/container/maple2-login)
- [maple2-game](https://github.com/kOchirasu/Maple2/pkgs/container/maple2-game)
- [maple2-web](https://github.com/kOchirasu/Maple2/pkgs/container/maple2-web)

## Download
- [Docker Desktop](https://www.docker.com/products/docker-desktop)
  - Make sure it's running in [Windows Containers Mode](https://docs.docker.com/desktop/faqs/windowsfaqs/#how-do-i-switch-between-windows-and-linux-containers)

### Pull Latest Images:
```sh
docker pull ghcr.io/kochirasu/maple2-world:latest
docker pull ghcr.io/kochirasu/maple2-login:latest
docker pull ghcr.io/kochirasu/maple2-game:latest
docker pull ghcr.io/kochirasu/maple2-web:latest
```

### Tag Images:
```sh
docker tag ghcr.io/kochirasu/maple2-world maple2-world:dev
docker tag ghcr.io/kochirasu/maple2-login maple2-login:dev
docker tag ghcr.io/kochirasu/maple2-game maple2-game:dev
docker tag ghcr.io/kochirasu/maple2-game maple2-web:dev
```

### Cleanup Old Images (Optional):
```sh
docker rmi ghcr.io/kochirasu/maple2-world
docker rmi ghcr.io/kochirasu/maple2-login
docker rmi ghcr.io/kochirasu/maple2-game
docker rmi ghcr.io/kochirasu/maple2-web
```

## Ingesting Metadata (`maple-data`)
- https://github.com/kOchirasu/Maple2/wiki#metadata-ingestion-maple-data

## Initializing Database (`game-server`)
- https://github.com/kOchirasu/Maple2/wiki#game-database-management-game-server

## Allowing MySQL Connections from Docker
In the following example `root` is the user and `maplestory` is the password. The commands will need to be run in MySQL console.

```sql
CREATE USER 'root'@'host.docker.internal' IDENTIFIED BY 'maplestory';
GRANT ALL ON *.* TO 'root'@'host.docker.internal'
```

Doing so solves the following errors:
> Host 'host.docker.internal' is not allowed to connect to this MySQL server

> Access denied for user 'root'@'host.docker.internal' to database 'maple-data'

## Docker Compose
Using the [compose.yml](https://github.com/kOchirasu/Maple2/blob/master/compose.yml) file, initialize the container with:
```sh
docker compose create
```

After doing so, you can run the server via Docker Desktop by clicking the start button:
![image](https://user-images.githubusercontent.com/7710340/221388625-fcfddb5f-1e3e-4673-acf2-9c9b3859efde.png)
