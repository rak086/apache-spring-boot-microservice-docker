# Docker Setup (Single-Port Microservices)

Runs all 4 services behind **one single Apache port (`80`)** using Docker Compose:

| Service | Internal Port | Public Route (via Apache) |
| --- | --- | --- |
| `apache` (reverse proxy + SSI) | `80` | `http://localhost/` (only exposed port) |
| `content-service` | `11080` | `/` |
| `product-service` | `11081` | `/products` |
| `cart-service` | `11082` | `/cart` |

## Run with Docker Compose

```bash
docker compose up --build -d
```

To use a different host port (for example `8080`):

```bash
HTTP_PORT=8080 docker compose up --build -d
```

## Verify

1. Open `http://localhost/` (Home page from `content-service` with SSI header/footer)
2. Open `http://localhost/products` (Product list from `product-service`)
3. Add a product to cart and open `http://localhost/cart` (`cart-service` talks to `http://product-service:11081`)
4. Check status: `docker compose ps`

## Stop

```bash
docker compose down
```
