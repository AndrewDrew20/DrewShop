# DrewShop

Tienda en línea full-stack: catálogo de productos, carrito, lista de deseos, login con Auth0 y un panel de administración para gestionar productos, categorías, pedidos y usuarios.

## ¿Por qué creé este proyecto?

Quería construir una aplicación completa de principio a fin, no solo un front-end o una API sueltos. Una tienda en línea me obligaba a resolver problemas reales: autenticación, roles (usuario vs. administrador), persistencia en base de datos, un carrito que funcione y un panel para administrar todo. DrewShop es el resultado de aprender cada una de esas piezas y conectarlas.

## Stack

| Parte | Tecnologías |
|-------|-------------|
| Front-end | React 19, Vite, Tailwind CSS, React Router, Auth0 |
| API | Node.js, Express 5, Mongoose (MongoDB), JWT con Auth0 |

## Estructura

```
DrewShop/
├── front-end/      # App React (Vite)
├── API/            # API REST con Express
└── Architecture/   # Diagramas de arquitectura y flujo
```

## Arquitectura

![Arquitectura](Architecture/Architecture.png)

![Diagrama de flujo](Architecture/flow-chart.png)

## Cómo correrlo en local

**API**

```bash
cd API
npm install
npm run devstart
```

Necesita un archivo `API/.env` con `DATABASE_URL`, `AUTH0_AUDIENCE`, `ISSUER_BASE_URL`, `SECRET` y opcionalmente `PORT` y `FRONTEND_ORIGIN`.

**Front-end**

```bash
cd front-end
npm install
npm run dev
```

Necesita un archivo `front-end/.env` con las variables de Auth0 y la URL de la API.

## Flujo de trabajo

La rama `main` está pensada para recibir cambios solo mediante pull request:

1. Crear una rama: `git checkout -b mi-cambio`
2. Hacer commits y subirla: `git push -u origin mi-cambio`
3. Abrir un pull request hacia `main`
4. GitHub Actions corre el CI (lint + build del front-end y chequeo de la API)
5. Si el CI pasa, se hace merge
