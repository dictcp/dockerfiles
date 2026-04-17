# dockerfiles

> ⚠️ **Warning**
>
> Most Dockerfiles in this repository are **not actively maintained**. They are kept here mainly as historical references and reusable examples. Expect some images, package versions, and build steps to be outdated.

A curated collection of Docker images, compose stacks, and helper scripts for local infrastructure, self-hosted tools, and container-based development environments.

This repository brings together Dockerfiles that were originally spread across multiple repositories, with images previously published to Docker Hub.

Over time, the effort required to maintain and publish all of those images no longer matched my own usage. In practice, I now rely mostly on **ghcr.io/dictcp/utils**, so I decided to retire the old Docker Hub images and consolidate the Dockerfiles here in one place.

The goal of this repository is simple: preserve these build recipes, reduce maintenance overhead, and make it easier for others to review how the images were built and copy or adapt the parts they find useful.

## Repository map

| Folder | Purpose |
| --- | --- |
| [cloudshell](cloudshell/) | General-purpose admin and cloud shell image |
| [docker-amqproxy](docker-amqproxy/) | Build and run AMQProxy |
| [docker-cassandra](docker-cassandra/) | Cassandra cluster recipes and helper scripts |
| [docker-code-server](docker-code-server/) | Browser IDE with Docker available inside |
| [docker-dynomite](docker-dynomite/) | Dynomite test image |
| [docker-minio](docker-minio/) | MinIO object storage build |
| [docker-outlinewiki](docker-outlinewiki/) | Outline Wiki packaging |
| [docker-redir](docker-redir/) | Minimal TCP/port redirection utility |
| [docker-spark](docker-spark/) | Local Apache Spark cluster |
| [docker-thumbor](docker-thumbor/) | Image processing with Thumbor |
| [docker-tigase](docker-tigase/) | XMPP server for evaluation |
| [docker-ubuntuserver](docker-ubuntuserver/) | Ubuntu server base images |
| [docker-wireguard](docker-wireguard/) | VPN and peer configuration workflows |
| [rancher-ssl](rancher-ssl/) | HTTPS front-end for Rancher |
| [ubuntu-systemd-docker](ubuntu-systemd-docker/) | Systemd-enabled Ubuntu container |
| [ubuntu-systemd-docker-k3s](ubuntu-systemd-docker-k3s/) | K3s-oriented system container base |

## How to use this repository

Each directory is intentionally independent. A good workflow is:

1. Pick the folder that matches your use case.
2. Read its local README, if present.
3. Build the image or start the Compose stack.
4. Adjust environment variables, ports, and volumes for your machine.

Typical commands look like this:

```bash
cd <folder>
docker build -t my-image .
# or

docker-compose up -d
```

## Notes

- Many recipes reflect the tooling available when they were first created, so some versions are now old.
- This repository should be treated as a **reference collection** rather than a fully supported product.
- You are welcome to study the existing build patterns and copy the pieces that fit your own needs.
- If you choose to modernize a stack for newer Docker or distro versions, contributions are welcome.

## License

Licensing may vary by subdirectory and upstream project. Check the local files in each folder before redistribution or production use.
