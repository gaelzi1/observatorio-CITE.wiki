# Observatorio CITE

Bienvenido a la wiki del proyecto Observatorio CITE.

Este proyecto es una plataforma web para gestionar recursos informativos, artículos, libros, tesis y otros materiales académicos, con una interfaz moderna y funcional para consultar, filtrar y citar referencias en formato APA.

## ¿Qué incluye?

- Búsqueda y filtrado de contenido por categoría, autor, tipo y año.
- Panel de administración para crear, editar y eliminar recursos.
- Generación automática de citas APA 7.
- Interface responsiva construida con Next.js y Tailwind CSS.
- Persistencia de datos con MongoDB y Mongoose.

## Tecnologías principales

- Next.js 14 (App Router)
- React 18
- MongoDB + Mongoose
- Tailwind CSS
- JWT/Jose para autenticación
- bcryptjs para contraseñas

## Inicio rápido

1. Clona el repositorio.
2. Instala dependencias: `npm install`
3. Crea tu archivo `.env.local` con la configuración necesaria.
4. Inicia el proyecto: `npm run dev`
5. Abre `http://localhost:3000`

## Estructura del proyecto

```bash
observatorio-cite/
├── app/
├── components/
├── hooks/
├── lib/
├── models/
├── public/
├── utils/
├── README.md
├── package.json
└── .env.local
```

## Documentación relacionada

- [Guía de instalación](./Guia-de-instalacion)
- [Arquitectura del proyecto](./Arquitectura-del-proyecto)
- [API y rutas](./API-y-rutas)

## Enlaces útiles

- [README principal](../README.md)
- [Repositorio en GitHub](https://github.com/gaelzi1/observatorio-CITE)
