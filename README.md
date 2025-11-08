# kbot

A simple Telegram bot built with Go, using Cobra CLI framework and Telebot library.

## Features

- Simple Telegram bot interface
- Command-based interaction through Telegram
- Cross-platform support (Linux, Darwin, Windows)
- Multi-architecture support (amd64, arm64)
- Docker containerization support
- CLI commands using Cobra framework

## Prerequisites

- Go 1.22 or later
- Docker (optional, for containerization)
- Telegram Bot Token (set as TELE_TOKEN environment variable)
- Required Go packages:
  - github.com/spf13/cobra
  - gopkg.in/telebot.v4

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/kbot.git
cd kbot
```

2. Set up your Telegram Bot Token:
```bash
export TELE_TOKEN="your_telegram_bot_token"
```

3. Install dependencies:
```bash
go mod download
```

4. Build the application:
```bash
make build
```

Or build directly with Go:
```bash
go build -o kbot
```

## Build Options

The project supports various build targets through Makefile:

- `make help` - Show available make targets
- `make format` - Format Go code
- `make lint` - Run golangci-lint
- `make test` - Run tests
- `make get` - Get and tidy dependencies
- `make build` - Build the application (production)
- `make dev` - Build development version (with debug info)
- `make image` - Build Docker image
- `make push` - Push Docker image to registry
- `make clean` - Clean build artifacts
- `make release` - Full release process (clean, test, build, image, push)

### Build Configuration

You can customize the build by setting environment variables:
```bash
TARGETOS=linux    # Target OS (linux, darwin, windows)
TARGETARCH=arm64  # Target architecture (amd64, arm64)
CGO_ENABLED=0     # Enable CGO (0 or 1)
```

## Docker Deployment

1. Build the Docker image:
```bash
make image
```

2. Push to registry (optional):
```bash
make push
```

The Docker image will be tagged as:
```
${REGISTRY}/${APP}:${VERSION}-${TARGETARCH}
```

## Usage

### CLI Commands

Start the bot:
```bash
./kbot start
# or
./kbot kbot
```

Check version:
```bash
./kbot version
```

### Telegram Bot Commands

Once the bot is running, you can interact with it on Telegram:

- `/s hello` - Get a greeting from the bot
- `/s whoami` - Get personalized greeting with your username

The bot responds to text messages with command payloads. Use `/s <command>` format where `<command>` can be:
- `hello` - Returns "Hello I'm Kbot!"
- `whoami` - Returns "Hello <your_username>"

## Development

The project uses:
- **Cobra** for CLI command management
- **Telebot** for Telegram bot functionality

### Project Structure

```
kbot/
├── cmd/
│   ├── kbot.go    - Main bot implementation and Telegram handlers
│   ├── root.go     - Root command configuration
│   └── version.go  - Version command implementation
├── main.go         - Application entry point
├── go.mod          - Go module dependencies
├── Makefile        - Build automation
├── Dockerfile      - Container image definition
└── README.md       - This file
```

## Versioning

The application version is automatically generated during build using:
- Latest git tag
- Short commit hash

Version can be set via build flags:
```bash
go build -ldflags "-X=kbot/cmd.appVersion=v1.0.0"
```

## Environment Variables

- `TELE_TOKEN` - **Required**. Your Telegram bot token obtained from [@BotFather](https://t.me/botfather)

## License

This project is licensed under the MIT License - see the LICENSE file for details.
