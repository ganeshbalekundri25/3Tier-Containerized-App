# QuickBite – Containerized Food Delivery App

QuickBite is a 3-tier food delivery web application for browsing a menu, building a cart and placing orders. Each tier (frontend, backend, database) runs in its own Docker container, and the whole stack starts with a single `docker compose up` command.

![Home page](Assets/Home_page.png)

## Features

- Sign up and log in with a username, password and city (for example, Pune)
- Browse the menu by category: **All, Indian, Chinese, Sweets**
- Add items to a cart and change quantities with the `+` / `-` buttons
- Place an order from the cart
- **My Orders** page showing past orders with items, total amount, city, date and status

| Login / Sign up | Cart and checkout |
|---|---|
| ![Login](Assets/Quickbiteapp.png) | ![Cart](Assets/order_place.png) |

![Past orders](Assets/cart.png)

## Architecture

```
                 Browser (http://localhost)
                            |
                            v
        +-------------------------------------------+
        |  FRONTEND   container: quickbite_frontend |
        |  Nginx (alpine) serving static HTML/CSS/JS|
        |  port 80                                  |
        +---------------------+---------------------+
                              |  HTTP requests to the REST API
                              v
        +-------------------------------------------+
        |  BACKEND    container: quickbite_backend  |
        |  Node.js 18 (alpine), started by npm start|
        |  port 5001                                |
        +---------------------+---------------------+
                              |  MONGO_URI=mongodb://mongodb:27017/foodiehub
                              v
        +-------------------------------------------+
        |  DATABASE   container: quickbite_db       |
        |  MongoDB, database name: foodiehub        |
        |  port 27017, data kept in a Docker volume |
        +-------------------------------------------+
```

An interactive version of this diagram is in [`architecture.html`](architecture.html).

## Tech stack

| Layer | Technology | Details |
|---|---|---|
| Frontend | HTML, CSS, JavaScript | Static pages such as `index.html` and `orders.html`, served by **Nginx** |
| Web server | Nginx (`nginx:alpine`) | Serves the frontend files, configured by `nginx.conf` |
| Backend | Node.js 18 (`node:18-alpine`) | REST API on port **5001**, started with `npm start` |
| Database | MongoDB (`mongo:latest`) | Stores users and orders in the `foodiehub` database |
| Containers | Docker and Docker Compose | One container per tier, plus a shared network and a volume |

## How it works

### 1. Frontend to backend

The user opens `http://localhost`. Nginx returns the static pages from `/usr/share/nginx/html`. When the user signs up, logs in or places an order, the JavaScript in the page sends an HTTP request to the Node.js backend on port **5001**. The backend returns JSON, and the page updates the menu, cart or orders list.

The frontend container has `depends_on: backend`, so Docker starts the backend first.

### 2. Backend to database

The backend reads its settings from environment variables set in `docker-compose.yml`:

```yaml
environment:
  - MONGO_URI=mongodb://mongodb:27017/foodiehub
  - PORT=5001
```

The hostname `mongodb` is the **service name** in the compose file. Docker Compose puts all three containers on one private network (`quickbite-main_default`), and Docker's built-in DNS resolves `mongodb` to the database container. This is why `localhost` is **not** used inside the backend's connection string: inside a container, `localhost` means that container itself.

### 3. Data persistence

MongoDB stores its files in `/data/db`, which is mapped to the named volume `mongodb_data`. Users and orders therefore survive `docker compose down` and container restarts.

## Docker setup

### `docker-compose.yml`

| Service | Container name | Image / build | Ports (host:container) | Notes |
|---|---|---|---|---|
| `mongodb` | `quickbite_db` | `mongo:latest` | `27017:27017` | Uses volume `mongodb_data` |
| `backend` | `quickbite_backend` | built from `Dockerfile.backend` | `5001:5001` | Gets `MONGO_URI` and `PORT`; depends on `mongodb` |
| `frontend` | `quickbite_frontend` | built from `Dockerfile.frontend` | `80:80` | Depends on `backend` |

## Project structure

```
quickbite-main/
├── backend/               # Node.js API source code
├── frontend/              # Static HTML, CSS and JS files
├── Assets/                # Screenshots used in this README
├── architecture.html      # Architecture diagram
├── docker-compose.yml     # Defines the 3 services, network and volume
├── Dockerfile.backend     # Builds the backend image
├── Dockerfile.frontend    # Builds the frontend image (Nginx)
├── nginx.conf             # Nginx configuration
└── README.md
```

## Getting started

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (or Docker Engine with the Compose plugin), running
- Git

### Run the app

```bash
git clone https://github.com/ganeshbalekundri25/3Tier-Containerized-App.git
cd 3Tier-Containerized-App
docker compose up -d --build
```

Check that all three containers are running:

```bash
docker compose ps
```

![Containers running](Assets/compose_up.png)

Then open **http://localhost** in your browser, create an account and start ordering.

### Useful commands

```bash
docker compose logs -f backend    # follow backend logs
docker compose down               # stop and remove containers (data is kept)
docker compose down -v            # also delete the database volume (data is lost)
```

Ports **80**, **5001** and **27017** must be free on your machine.

## Docker Hub images

The images are published on Docker Hub:

- `ganeshblk/quickbite-main-frontend:latest`
- `ganeshblk/quickbite-main-backend:latest`

![Docker Hub](Assets/docker_hub.png)

To publish new versions:

```bash
docker login -u ganeshblk
docker tag quickbite-main-frontend:latest ganeshblk/quickbite-main-frontend:latest
docker tag quickbite-main-backend:latest ganeshblk/quickbite-main-backend:latest
docker push ganeshblk/quickbite-main-frontend:latest
docker push ganeshblk/quickbite-main-backend:latest
```

## Deploying on a server (for example AWS EC2)

1. Install Docker and the Compose plugin on the server.
2. Copy the project to the server (or pull the images from Docker Hub).
3. Run `docker compose up -d --build`.
4. In the security group, allow inbound port **80** (and 5001 only if the browser calls the API directly).

## Security notes

- Do **not** expose port `27017` to the internet. Remove the `ports` entry from the `mongodb` service in production, since the backend reaches it over the internal Docker network.
- Never commit passwords, tokens or `.env` files to GitHub.
- Enable authentication on MongoDB before using real data.

## Author

**Ganesh Balekundri** – [GitHub](https://github.com/ganeshbalekundri25)
