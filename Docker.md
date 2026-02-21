# Self-Hosting KindredCard with Docker

## Prerequisites

You can use [Docker](https://www.docker.com) and [docker-compose](https://docs.docker.com/compose/) to pull or build and run a KindredCard image, complete with a self-contained PostgreSQL database. This has the nice properties that you don't have to install lots of software directly onto your system, and you can be up and running quickly with a known working environment.

For any help about how to install Docker, see their [documentation](https://docs.docker.com/get-docker/).

## Installation

### Step 1: Configure Docker Compose file and environment

#### Create a directory for your app to run

Open your terminal and create a directory where your app will run. Below is an example command with a recommended directory:

```bash
# Create a directory on your computer for Docker files (name whatever you'd like)
mkdir -p ~/KindredCard

# Once created, navigate your current working directory to the new folder
cd ~/KindredCard
```

#### Copy the sample Docker Compose file

Make sure you are in the directory you just created and run the following command:

```bash
# Download the sample compose.yml file from the Github repository
curl -o docker-compose.yml https://raw.githubusercontent.com/steveredden/KindredCard/main/docker/docker-compose.yml
```

This command will do the following:

1. Fetch the sample docker compose file from the public Github repository
2. Creates a file in your current directory called `docker-compose.yml` with the contents of the example file

At this point, the only file in your current working directory should be `docker-compose.yml`.

### Step 2 : Configure your environment

In order to configure the app, you will need to create a file called `.env`, which is where Docker will read environment variables from.

To do this, run the following command:

```bash
touch .env
```

Alternatively, retrieve the `.env.example` file with the following command:

```bash
# Download the sample compose.yml file from the Github repository
curl -o .env https://raw.githubusercontent.com/steveredden/KindredCard/main/docker/.env.example
```

#### Generate the app secret key

The app requires an environment variable called `APP_KEY` to run.

We will first need to generate this in the terminal. If you have `openssl` installed on your computer, you can generate it with the following command:

```bash
openssl rand -base64 32
```

Once you have generated a key, save it and move on to the next step.

#### Fill in your environment file

Open the file named `.env` that we created in a prior step using your favorite text editor.

Update this file's keys with appropriate values, example:

```txt
APP_KEY="replacemewiththegeneratedstringfromthepriorstep"
DB_PASSWORD="replacemewithyourdesireddatabasepassword"

DB_USER=kindredcard
DB_NAME=kindredcard
BASE_URL=https://kindredcard.mydomain.tld
LOG_LEVEL=INFO
ENABLE_TWO_WAY_CARDDAV=FALSE
```

Review the [Configuration](#environment-configuration) section for more details on environment variables.

### Step 3: Run the app

You are now ready to run the app. Start with the following command to make sure everything is working:

```bash
docker compose up -d
```

This will pull the Docker image and start the app. 

If you wish to observe the startup logs, you can also execute:

```bash
docker compose logs -f
```

Open your browser, and navigate to `http://localhost:8081`.

If everything is working, you will see the KindredCard initial setup screen.

## Environment Configuration

| Variable | Default | Type | Explanation |
|----------|---------|------|-------------|
| `APP_KEY`* | `null` | string | Used for HMAC encryption of tokens and session security. |
| `ENABLE_TWO_WAY_CARDDAV` | `false` | bool | If false, `PUT` and `DELETE` HTTP methods will be disallowed on the CardDAV server |
| `LOG_LEVEL` | `INFO` | enum | Control log verbosity by choosing from (`FATAL`, `DEBUG`, `INFO`, `WARN`, `ERROR`, `FATAL`) |
| `PORT` | `8080` | string | Port to have the internal go server(s) listen on |
| `BASE_URL` | `http://localhost:${PORT}` | string | Used for external links (within SMTP/Discord Notifications/Swagger) |
| `DB_HOST` | `postgres` | string | The hostname of your database (service name in Docker) |
| `DB_PORT` | `5432` | string | The port the database is listening on |
| `DB_USER` | `kindredcard` | string | The username for database authentication |
| `DB_PASSWORD`* | `null` | string | Password for the database user |
| `DB_NAME` | `kindredcard` | string | The name of the specific database to use/create |
| `SMTP_HOST`◇ | `null` | string | SMTP Server Name or IP (e.g., `smtp.gmail.com`) |
| `SMTP_PORT`◇ | `null` | string | SMTP Server Port (e.g., `587`) |
| `SMTP_USER`◇ | `null` | string | SMTP Username |
| `SMTP_PASS`◇ | `null` | string | SMTP Password |
| `SMTP_FROM`◇ | `null` | string | SMTP From: Address (e.g., `KindredCard <myname@gmail.com>`) |
| `IMMICH_URL`° | `null` | string | Immich scheme and host (e.g., `https://immich.lab`) |
| `IMMICH_KEY`° | `null` | string | Immich API Key |

\* &nbsp;Indicates required environment variable \
◇ Indicates required if using [SMTP Notifications](https://github.com/steveredden/KindredCard/wiki/Notifications#smtp-prerequisites) \
° &nbsp; Indicates required if using the [Immich Integration](https://github.com/steveredden/KindredCard/wiki/Immich-Integration)

## Other Example Compose Stacks

The default example compose: [docker-compose.yml](https://github.com/steveredden/KindredCard/blob/main/docker/docker-compose.yml)

A [pangolin-example-docker-compose.yml](https://github.com/steveredden/KindredCard/blob/06faaac602f1348e404f5403215dcdceb710f5e1/docker/pangolin-example-docker-compose.yml) is available.  This compose yml is used in conjunction with a [Pangolin Reverse Proxy](https://github.com/steveredden/KindredCard/wiki/Reverse-Proxy)
