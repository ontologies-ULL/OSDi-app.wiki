# Configuración

Esta página recoge todos los aspectos configurables del proyecto: puertos, URLs, archivos de ontología y parámetros de arranque.

---

## Requisitos previos

| Herramienta | Versión mínima | Enlace |
| --- | --- | --- |
| Node.js | 18 | [nodejs.org](https://nodejs.org/) |
| Python | 3.10 | [python.org](https://www.python.org/downloads/) |
| pip | incluido con Python | — |

---

## URL del backend

El frontend apunta al backend mediante una constante `API_BASE_URL` definida en varios archivos del código fuente:

- `frontend/src/api/ontology.js`
- `frontend/src/pages/HomePage.jsx`
- `frontend/src/hooks/useProjects.js`
- `frontend/src/components/Navbar.jsx`

El valor por defecto es `http://localhost:8000`.

Si se cambia el puerto o el host del backend, hay que actualizar esta constante en los cuatro archivos indicados.

---

## Puerto del backend

El servidor FastAPI arranca por defecto en el puerto **8000**. Para cambiarlo:

```bash
uvicorn src.main:app --reload --port PUERTO
```

El frontend también acepta peticiones desde estos orígenes (configuración CORS en `backend/api/src/main.py`):

- `http://localhost:5173`
- `http://localhost:3000`
- `http://127.0.0.1:5173`
- `http://127.0.0.1:3000`

Si se cambia el puerto del frontend o se despliega en otro host, hay que añadirlo a la lista `allow_origins` del middleware CORS.

---

## Puerto del frontend

Vite arranca por defecto en el puerto **5173**. Para cambiarlo puntualmente:

```bash
npm run dev -- --port PUERTO
```

O de forma permanente en `frontend/vite.config.js`:

```js
export default defineConfig({
  plugins: [react(), tailwindcss()],
  server: {
    port: PUERTO
  }
})
```

---

## Archivo de ontología base

Al crear un nuevo proyecto, el frontend carga automáticamente el archivo:

```
frontend/public/ontology.owl
```

Este archivo es la ontología base sobre la que se construye el modelo. Si se quiere cambiar la ontología de referencia, hay que reemplazar este archivo manteniendo el mismo nombre, o modificar la ruta en `frontend/src/pages/HomePage.jsx`:

```js
const response = await fetch('/ontology.owl');
```

La ontología StaDiOS completa también está disponible en `frontend/public/StaDiOS.owl` como referencia.

---

## Carpeta de proyectos

El backend guarda los proyectos generados en la carpeta:

```
backend/projects/
```

Esta ruta está definida internamente en `backend/api/src/main.py`. Los archivos se guardan en formato `.owl` y son accesibles desde el endpoint `GET /ontology/projects`.