# Test Skill API — Documentación

API mínima construida con **FastAPI** que expone un CRUD en memoria para "items".

## Requisitos

```bash
pip install -r requirements.txt
```

## Ejecutar

```bash
uvicorn app.main:app --reload
```

- API: http://localhost:8000
- Docs interactivas (Swagger): http://localhost:8000/docs
- Docs alternativas (ReDoc): http://localhost:8000/redoc

> ⚠️ El almacenamiento es **en memoria**: los datos se pierden al reiniciar el servidor.

## Modelo de datos

| Campo         | Tipo            | Requerido | Descripción              |
|---------------|-----------------|-----------|--------------------------|
| `id`          | `int`           | (auto)    | Identificador del item   |
| `name`        | `str`           | Sí        | Nombre del item          |
| `description` | `str \| null`   | No        | Descripción opcional     |
| `price`       | `float`         | Sí        | Precio del item          |

## Endpoints

| Método   | Ruta                | Descripción                          | Respuesta |
|----------|---------------------|--------------------------------------|-----------|
| `GET`    | `/`                 | Mensaje raíz                         | `200`     |
| `GET`    | `/health`           | Health check                         | `200`     |
| `GET`    | `/items`            | Lista todos los items                | `200`     |
| `GET`    | `/items/{item_id}`  | Obtiene un item por id               | `200` / `404` |
| `POST`   | `/items`            | Crea un item                         | `201` / `422` |
| `DELETE` | `/items/{item_id}`  | Elimina un item por id               | `204` / `404` |

## Ejemplos (curl)

Crear un item:

```bash
curl -X POST localhost:8000/items \
  -H "Content-Type: application/json" \
  -d '{"name": "foo", "price": 1.5}'
```

Listar items:

```bash
curl localhost:8000/items
```

Obtener un item:

```bash
curl localhost:8000/items/1
```

Eliminar un item:

```bash
curl -X DELETE localhost:8000/items/1
```
