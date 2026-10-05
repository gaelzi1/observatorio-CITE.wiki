# API y rutas

## Rutas principales

### GET /api/articles

Obtiene artículos con filtros y paginación.

#### Parámetros de consulta

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `q` | string | Búsqueda por texto |
| `category` | string | Filtro por categoría |
| `author` | string | Filtro por autor |
| `year` | number | Filtro por año |
| `typeOfComponent` | string | Filtro por tipo de recurso |
| `page` | number | Número de página |
| `limit` | number | Resultado por página |
| `sort` | string | Orden: `recent`, `oldest`, `title_asc`, `title_desc` |

#### Ejemplo

```bash
GET /api/articles?q=inteligencia&category=Tecnología&year=2024&page=1&limit=10
```

### POST /api/articles

Crea un nuevo recurso bibliográfico.

### GET /api/articles/[id]

Consulta un recurso por su identificador único.

### PUT /api/articles/[id]

Actualiza un recurso existente.

### DELETE /api/articles/[id]

Elimina un recurso por ID.

### GET /api/categories

Devuelve las categorías disponibles en el sistema.

### POST /api/login

Inicia sesión del administrador.

### POST /api/logout

Cierra la sesión del usuario actual.

## Respuesta típica

```json
{
  "data": [
    {
      "_id": "...",
      "title": "Ejemplo de artículo",
      "author": ["Autor 1"],
      "category": "Tecnología",
      "published": true
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 6,
    "total": 42
  }
}
```

## Buenas prácticas

- Valida entradas antes de persistir
- Usa validación de roles para rutas administrativas
- Mantén respuestas consistentes en formato JSON
- Maneja errores con mensajes claros y códigos HTTP adecuados

## Recomendación

Si vas a extender la API, conserva la misma estructura de respuesta y usa rutas RESTful claras para facilitar mantenimiento.