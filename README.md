# Self-Hosted Cloud Storage

A private cloud storage solution built using **Nextcloud, Docker, MariaDB, and Tailscale**. It allows users to store, access, and share files across devices through a privately accessible cloud server hosted on a personal computer.

## Overview

This project demonstrates the setup of a self-hosted cloud storage environment, providing an alternative to conventional cloud storage platforms.

The server runs locally using Docker containers, while Tailscale provides secure remote connectivity through a private network. Nextcloud handles file management, user authentication, and controlled file sharing.

## Features

- **Private Cloud Storage:** Store files on your own server instead of relying on a third-party storage provider.
- **Multi-User Access:** Create separate accounts for different users.
- **File Sharing:** Share files between users with controlled permissions.
- **Remote Accessibility:** Access the cloud server from different devices through Tailscale.
- **HTTPS Access:** Secure browser access using Tailscale Serve.
- **Persistent Storage:** Docker volumes preserve application and database data across container restarts.
- **Containerized Deployment:** Nextcloud and MariaDB run independently in Docker containers.

## Technology Stack

| Technology | Purpose |
|---|---|
| Nextcloud | Cloud storage and file management |
| Docker | Containerization |
| Docker Compose | Container orchestration |
| MariaDB | Database management |
| Tailscale | Private network connectivity |
| Tailscale Serve | HTTPS access and reverse proxy |
| WSL2 & Ubuntu | Linux development environment |
| Git & GitHub | Version control |

## Architecture

```text
       Client Devices
      (Laptop / Phone)
             |
             |
       Tailscale Network
             |
             |
       Tailscale Serve
          (HTTPS)
             |
             |
       Docker Desktop
             |
       Docker Compose
          /       \
         /         \
    Nextcloud     MariaDB
       |              |
       |              |
  File Storage    Database
  (Docker Volume) (Docker Volume)
```

## Deployment Workflow

1. Set up WSL2 and Ubuntu on Windows.
2. Install Docker Desktop and enable WSL integration.
3. Create a Docker Compose configuration.
4. Deploy Nextcloud and MariaDB containers.
5. Configure Nextcloud with MariaDB as its database.
6. Create user accounts and configure file-sharing permissions.
7. Install and configure Tailscale for private remote access.
8. Configure Tailscale Serve to provide HTTPS access.
9. Connect client devices and test file uploads and sharing.

## Project Structure

```text
cloud-server/
│
├── compose.yaml
├── .env
├── .gitignore
├── README.md
└── LICENSE
```

**Note:** The `.env` file contains database credentials and is excluded from version control.

## Getting Started

### Prerequisites

- Windows with WSL2 support
- Ubuntu installed through WSL2
- Docker Desktop with WSL integration enabled
- Tailscale account

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/vaibhavpatil20/Self-hosted-Cloud-Storage.git
cd Self-hosted-Cloud-Storage
```

**2. Configure environment variables**

Create a `.env` file:

```env
MYSQL_ROOT_PASSWORD=your_root_password
MYSQL_PASSWORD=your_database_password
```

Use strong, unique passwords and keep this file private.

**3. Start the containers**

```bash
docker compose up -d
```

**4. Verify container status**

```bash
docker compose ps
```

**5. Access Nextcloud**

Open the following address in your browser:

```text
http://localhost:8080
```

Complete the initial Nextcloud administrator setup and configure the database connection.

For remote access, configure Tailscale and Tailscale Serve separately. Add your own Tailscale hostname to Nextcloud's trusted domains.

## Security Considerations

- Database credentials are stored in an environment file rather than hardcoded in the Compose configuration.
- Sensitive environment files are excluded using `.gitignore`.
- Remote access is restricted to the private Tailscale network.
- Separate Nextcloud accounts provide individual user access.
- No public router port forwarding is required for the configured Tailscale access.

## Future Improvements

- Automated database and file backups.
- Multi-user onboarding and access management.
- Storage usage monitoring.
- Two-factor authentication.
- Improved server monitoring and availability.
- External storage integration.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

**Author:** [Vaibhav Patil](https://github.com/vaibhavpatil20)
