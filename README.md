# API de tareas

API REST para gestionar tareas, hecha con **Node.js** y **Express**. Guarda los datos en un archivo JSON. Es un ejercicio de clase del SENA.

## Cómo ejecutarla

```bash
cd APITAREAS
npm install
node app.js
```

Queda disponible en `http://localhost:3000`.

## Rutas

| Método | Ruta | Qué hace |
| --- | --- | --- |
| `GET` | `/tareas` | Lista todas las tareas |
| `GET` | `/tareas/:nombre` | Busca una tarea por nombre |
| `GET` | `/tareas/estado/:estado` | Filtra por `PENDIENTE` o `COMPLETADO` |
| `POST` | `/tareas` | Crea una tarea |
| `PUT` | `/tareas/:nombre` | Modifica la descripción o el estado |
| `PATCH` | `/tareas/:nombre/estado` | Cambia solo el estado |
| `DELETE` | `/tareas/:nombre` | Elimina una tarea |

## Ejemplo

```bash
curl -X POST http://localhost:3000/tareas \
  -H "Content-Type: application/json" \
  -d '{"nombre": "Estudiar Vue", "descripcion": "Repasar componentes"}'
```

La API valida los campos obligatorios y no permite nombres repetidos.
