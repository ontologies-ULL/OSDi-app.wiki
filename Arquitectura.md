# Arquitectura

Esta página describe la estructura general del sistema, las tecnologías empleadas y el flujo de datos entre sus capas.

---

## Visión general

OSDi App sigue una arquitectura cliente-servidor de dos capas:

<p align="center">
  <img width="90%" alt="Gráfico Diagrama de Ishikawa Profesional Azul (2)" src="https://github.com/user-attachments/assets/61adb64b-1060-40ee-802b-9e8e69de203c" />
</p>

El flujo de datos dentro de la aplicación sigue un patrón relativamente sencillo. Cuando un usuario interactúa con la interfaz, por ejemplo rellenando los formularios para crear una enfermedad, el frontend genera una petición HTTP que se envía a la API REST. El servidor recibe esta solicitud, valida los datos y ejecuta la lógica necesaria en la ontología usando owlready2. Una vez realizada esta operación, el servidor devuelve en formato JSON una respuesta que finalmente utilizará el frontend para actualizar la interfaz de usuario.

El frontend nunca manipula la ontología directamente. Toda operación sobre el grafo RDF pasa por el backend, que expone una API REST que abstrae la complejidad de rdflib y owlready2.

---

## Stack tecnológico

### Frontend

| Tecnología | Uso |
|-----------|-----|
| React 18 | Framework de UI basado en componentes |
| Vite | Bundler y servidor de desarrollo |
| TailwindCSS v4 | Estilos utilitarios (`bg-linear-to-*`) |
| Lucide React | Iconografía |
| React Flow | Visualización del grafo de la ontología |

### Backend

| Tecnología | Uso |
|-----------|-----|
| FastAPI | Framework web para la API REST |
| rdflib | Manipulación de grafos RDF/OWL |
| owlready2 | Carga y validación de ontologías OWL |
| pytest | Suite de tests automatizados |
| uvicorn | Servidor ASGI para desarrollo |

---

## Estructura de carpetas

OSDi-app/
```
├── frontend/
│   └── src/
│       ├── api/              # Llamadas al backend (ontology.js)
│       ├── components/       # Componentes reutilizables (cards, toggles...)
│       ├── hooks/            # Custom hooks (useExpandableList, useSaveStatus...)
│       └── pages/            # Una página por módulo de la app
│
└── backend/
├── api/
│   └── src/
│       └── main.py       # Endpoints FastAPI
├── projects/             # Ficheros .owl de cada proyecto
└── tests/
    └── test_main.py      # Suite de tests con pytest
```


---

## Flujo de datos

### Creación de un individuo OWL

1. El usuario rellena un formulario en el frontend
2. El frontend llama a `createIndividual()` en `src/api/ontology.js`
3. La función hace un `POST /individuals` con el payload JSON al backend
4. FastAPI recibe la petición y usa rdflib para añadir el individuo al grafo
5. El grafo se serializa y se escribe en el fichero `.owl` del proyecto activo
6. El backend devuelve `{ "status": "ok", "label": "..." }` al frontend
7. El frontend muestra el toast de éxito y actualiza el estado local

### Parámetros estocásticos

Los parámetros con incertidumbre siguen un paso adicional: antes de crear el individuo principal, el frontend llama a `buildDistribution()`, que crea el individuo de distribución (Normal, Beta, Gamma, Uniforme) y devuelve su label. Ese label se usa como valor de la propiedad `hasUncertaintyCharacterization` del parámetro principal.

---

## Estado compartido (frontend)

El estado global de la aplicación se gestiona en `App.jsx` y se pasa por props:

| Estado | Descripción |
|--------|-------------|
| `diseaseData` | Identidad y referencias de la enfermedad activa |
| `progressionElements` | Manifestaciones y reglas de la progresión |
| `developmentElements` | Desarrollos de la enfermedad |
| `populationData` | Parámetros epidemiológicos de la población |
| `interventionsData` | Lista de intervenciones definidas |

No se usa ninguna librería de gestión de estado global (Redux, Zustand). El árbol de props es suficientemente plano para no requerirlo.