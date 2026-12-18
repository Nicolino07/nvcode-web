# nvcode-web

Página personal servida en **https://nvcode.com.ar** (y `www`).

Contenedor `nginx:alpine` que sirve los archivos estáticos de `html/`, detrás del
proxy global ([proxy-vps](https://github.com/Nicolino07/proxy-vps)): Cloudflare
(Full strict + Authenticated Origin Pulls) → Nginx Proxy Manager → `nvcode-web:80`.

## Despliegue en el VPS

```bash
cd ~/proyectos
git clone git@github.com:Nicolino07/nvcode-web.git
cd nvcode-web
docker compose up -d
```

Requiere que la red `proxy-network` exista (la crea `proxy-vps`).

## Proxy Host en NPM

- **Domain Names:** `nvcode.com.ar`, `www.nvcode.com.ar`
- **Forward:** `http` → `nvcode-web` : `80`
- **SSL:** certificado Custom `nvcode-origin` (Cloudflare Origin CA)
- **Advanced:**

```nginx
ssl_client_certificate /etc/nginx/cloudflare/origin-pull-ca.pem;
ssl_verify_client on;
```

## Actualizar el sitio

Los archivos se montan como volumen, así que no hace falta reconstruir nada:

```bash
cd ~/proyectos/nvcode-web
git pull
```
