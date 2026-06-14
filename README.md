# docker-infra

Infraestructura como código con Docker Compose. Levanta un stack completo con una app Node.js, base de datos MySQL y Nginx como reverse proxy — todo reproducible con un solo comando.

---

## Stack

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

---

## Servicios

| Servicio | Imagen            | Puerto | Descripción                           |
| -------- | ----------------- | ------ | ------------------------------------- |
| `app`    | Node.js 20 Alpine | 3000   | API REST con healthcheck              |
| `db`     | MySQL 8.0         | 3306   | Base de datos con volumen persistente |
| `nginx`  | Nginx Alpine      | 80     | Reverse proxy hacia la app            |

---

## Estructura

```
docker-infra/
├── app/
│   ├── index.js        # API Node.js
│   ├── package.json
│   └── Dockerfile
├── nginx/
│   └── nginx.conf      # Configuración del reverse proxy
├── docker-compose.yml
├── .env.example
├── .gitignore
└── LICENSE
```

---

## Instalación

```bash
git clone https://github.com/WillipixoGt/docker-infra.git
cd docker-infra
cp .env.example .env
```

Edita `.env` con tus valores:

```env
MYSQL_ROOT_PASSWORD=rootpassword
MYSQL_DATABASE=appdb
MYSQL_USER=appuser
MYSQL_PASSWORD=apppassword
```

## Levantar el stack

```bash
docker-compose up -d
```

Servicios disponibles:

- App via Nginx: `http://localhost`
- Healthcheck: `http://localhost/health`

## Detener

```bash
docker-compose down
```

Para eliminar también los volúmenes:

```bash
docker-compose down -v
```
