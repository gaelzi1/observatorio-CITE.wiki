# Guía de instalación

## Requisitos

- Node.js 18 o superior
- npm o pnpm
- MongoDB Atlas o una instancia local de MongoDB
- Git

## 1. Clonar el repositorio

```bash
git clone https://github.com/gaelzi1/observatorio-CITE.git
cd observatorio-CITE
```

## 2. Instalar dependencias

```bash
npm install
```

## 3. Configurar variables de entorno

Crea un archivo `.env.local` en la raíz del proyecto con este contenido:

```env
# MongoDB
MONGODB_URI=mongodb+srv://usuario:contraseña@cluster.mongodb.net/observatorio_cite?retryWrites=true&w=majority
MONGODB_DB=observatorio_cite

# Autenticación JWT
JWT_SECRET=tu-clave-secreta-muy-larga-y-segura

# Entorno
NODE_ENV=development
```

> Si no tienes MongoDB Atlas, puedes utilizar una base local y ajustar la URL de conexión.

## 4. Ejecutar en modo desarrollo

```bash
npm run dev
```

Luego abre:

```text
http://localhost:3000
```

## 5. Compilar para producción

```bash
npm run build
npm start
```

## 6. Scripts útiles

```bash
npm run lint
npm run seed
```

## Solución de problemas comunes

### Error de conexión a MongoDB
- Revisa `MONGODB_URI`
- Verifica que la IP esté autorizada en MongoDB Atlas
- Confirma que la base existe y la cadena de conexión sea válida

### Error de autenticación JWT
- Asegúrate de que `JWT_SECRET` esté definido
- Usa un valor largo y aleatorio

### La app no inicia
- Ejecuta `npm install` nuevamente
- Revisa si hay errores de Node o dependencias faltantes
- Comprueba que la versión de Node sea compatible
