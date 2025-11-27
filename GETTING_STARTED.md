# Getting Started with Paperless-ngx

This guide provides a quick introduction to setting up and using Paperless-ngx, a community-supported open-source document management system that transforms your physical documents into a searchable online archive.

## What is Paperless-ngx?

Paperless-ngx helps you organize, index, and archive all your scanned documents. Key features include:

- Automatic OCR (Optical Character Recognition) supporting 100+ languages
- Machine learning for automatic tagging and classification
- Full-text search with auto-completion and highlighting
- Support for PDF, images, Office documents, and more
- Multi-user permissions system
- Beautiful, modern web interface with dark mode support

## Quick Start (Docker - Recommended)

The fastest way to get started is using Docker with the installation script.

### Prerequisites

- Docker and Docker Compose installed ([installation guide](https://docs.docker.com/engine/install/))
- A Linux, macOS, or Windows system with WSL2

### Installation

Run the interactive installation script:

```bash
bash -c "$(curl --location --silent --show-error https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/main/install-paperless-ngx.sh)"
```

The script will:
1. Ask for configuration options
2. Create necessary configuration files
3. Pull the Docker image
4. Start Paperless-ngx
5. Prompt you to create a superuser account

After installation, access Paperless-ngx at `http://localhost:8000` (or your configured port).

## Alternative Installation Methods

### Docker Compose (Manual)

1. Download the Docker Compose files from [/docker/compose](https://github.com/paperless-ngx/paperless-ngx/tree/main/docker/compose)
2. Choose a `docker-compose.*.yml` file based on your database preference (PostgreSQL recommended)
3. Rename it to `docker-compose.yml`
4. Download `docker-compose.env` and `.env` files
5. Configure paths and settings in `docker-compose.env`
6. Run:
   ```bash
   docker compose pull
   docker compose up -d
   ```

### Bare Metal Installation

For advanced users who want to install directly on their system, see the [full setup documentation](https://docs.paperless-ngx.com/setup/#bare_metal).

## First Steps After Installation

### 1. Create Your First User

When you first access the web interface, you'll be prompted to create a superuser account. This account has full administrative privileges.

### 2. Configure Basic Settings

Navigate to **Settings** in the web interface to configure:
- Language preferences
- Date format
- Default views

### 3. Add Your First Document

You can add documents in several ways:

- **Drag and drop**: Drop files anywhere in the web interface
- **Upload button**: Click the upload button in the dashboard
- **Consumption folder**: Place files in the configured consumption directory (default: `./consume`)
- **Email**: Configure email rules to automatically import documents from your email

### 4. Organize with Tags, Correspondents, and Document Types

Create organizational structures:
- **Tags**: Flexible labels for categorizing documents (e.g., "taxes", "receipts", "medical")
- **Correspondents**: People or organizations associated with documents (e.g., "Bank of America", "Dr. Smith")
- **Document Types**: Categories for document classification (e.g., "Invoice", "Contract", "Letter")

### 5. Set Up Automatic Classification

Paperless-ngx uses machine learning to automatically suggest tags, correspondents, and document types. The more documents you add and classify, the better the suggestions become.

## Key Concepts

### Consumption Directory

The consumption directory is a folder that Paperless-ngx watches for new files. Any file placed here will be automatically processed and added to your archive.

### Archive vs Original

Paperless-ngx stores two versions of each document:
- **Original**: The unmodified file as you uploaded it
- **Archive**: A PDF/A version with searchable text (OCR applied)

### Storage Paths

You can configure how documents are stored on disk using storage paths with customizable naming patterns.

## Useful Resources

- **Official Documentation**: https://docs.paperless-ngx.com
- **Demo Instance**: https://demo.paperless-ngx.com
- **GitHub Repository**: https://github.com/paperless-ngx/paperless-ngx
- **Community Support**: [GitHub Discussions](https://github.com/paperless-ngx/paperless-ngx/discussions)
- **Chat**: [Matrix Room](https://matrix.to/#/#paperless:matrix.org)

## Configuration Reference

Common configuration options (set in `docker-compose.env` or `paperless.conf`):

| Variable | Description | Default |
|----------|-------------|---------|
| `PAPERLESS_URL` | Public URL of your instance | - |
| `PAPERLESS_SECRET_KEY` | Secret key for authentication | - |
| `PAPERLESS_TIME_ZONE` | Your local timezone | UTC |
| `PAPERLESS_OCR_LANGUAGE` | Primary OCR language | eng |
| `PAPERLESS_CONSUMER_POLLING` | Polling interval for consumption folder | 0 (disabled) |

For the complete configuration reference, see the [configuration documentation](https://docs.paperless-ngx.com/configuration/).

## Mobile Apps

Several community-developed mobile apps are available:

- **Paperless Mobile** (Android): Full-featured app for managing documents
- **QuickScan** (iOS): Scan directly into Paperless
- **Swift Paperless** (iOS): Native app for document management

See the [Related Projects](https://github.com/paperless-ngx/paperless-ngx/wiki/Related-Projects) wiki page for more options.

## Troubleshooting

### Common Issues

**Can't access the web interface**
- Ensure Docker containers are running: `docker compose ps`
- Check logs: `docker compose logs webserver`
- Verify the port is not blocked by a firewall

**Documents not being consumed**
- Check the consumption directory path is correct
- Verify file permissions
- Check consumer logs: `docker compose logs consumer`

**OCR not working**
- Ensure the correct language pack is installed
- Check if the document is a valid PDF or image

For more troubleshooting help, see the [troubleshooting documentation](https://docs.paperless-ngx.com/troubleshooting/).

## Next Steps

Once you're comfortable with the basics:

1. **Set up a reverse proxy** for secure external access (see [Reverse Proxy Guide](https://github.com/paperless-ngx/paperless-ngx/wiki/Using-a-Reverse-Proxy-with-Paperless-ngx))
2. **Configure email import** to automatically process incoming documents
3. **Create workflows** for advanced automation
4. **Set up backups** to protect your document archive
5. **Explore the API** for integrations with other tools

---

For the complete documentation, visit https://docs.paperless-ngx.com
