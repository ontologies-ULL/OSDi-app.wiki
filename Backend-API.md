# API Backend y Tests

El backend expone una API REST construida con **FastAPI** que actúa como capa de acceso a la ontología. El frontend se comunica exclusivamente a través de esta API para leer y modificar el archivo `.owl` en memoria.

La documentación interactiva (Swagger UI) está disponible en **http://localhost:8000/docs** una vez arrancado el servidor.

---

## Endpoints

### Gestión de la ontología

| Método | Endpoint | Descripción |
| --- | --- | --- |
| `POST` | `/ontology/load` | Carga un archivo `.owl` en memoria. Acepta `.owl`, `.rdf`, `.ttl`, `.xml`, `.n3`, `.nt` |
| `GET` | `/ontology/export` | Descarga la ontología en memoria como archivo (`.owl` o `.ttl`) |
| `POST` | `/ontology/save` | Guarda la ontología en la carpeta `projects/` del servidor |
| `POST` | `/ontology/export-to-path` | Exporta la ontología a una ruta específica del servidor |
| `DELETE` | `/ontology/clear` | Elimina la ontología cargada de la memoria |

> La ontología se mantiene en **memoria** mientras el servidor está activo. Cada vez que se crea o modifica un individuo, los cambios se persisten automáticamente en el archivo `.owl` cargado originalmente.

---

### Operaciones sobre individuos

| Método | Endpoint | Descripción |
| --- | --- | --- |
| `POST` | `/ontology/individual` | Crea un nuevo individuo en la ontología |
| `PUT` | `/ontology/individual/{iri}` | Actualiza un individuo existente por su IRI |

**Cuerpo de la petición — `POST /ontology/individual`:**

```json
{
  "label": "NombreDelIndividuo",
  "comment": "Descripción opcional",
  "selectedClasses": ["Disease", "RareDisease"],
  "datatypeProperties": [
    { "property": "hasDescription", "value": "Texto descriptivo" },
    { "property": "hasExpectedValue", "value": 0.05 }
  ],
  "objectProperties": [
    { "property": "hasUncertaintyCharacterization", "value": "NombreOtroIndividuo" }
  ]
}
```

El IRI del individuo se construye automáticamente como `{base_iri}#{label}`.

---

### Consulta de la ontología

| Método | Endpoint | Descripción |
| --- | --- | --- |
| `GET` | `/ontology/info` | IRI base, número de clases, individuos y propiedades |
| `GET` | `/ontology/classes` | Lista detallada de todas las clases |
| `GET` | `/ontology/individuals` | Lista detallada de todos los individuos |
| `GET` | `/ontology/data-properties` | Lista de todas las propiedades de datos |
| `GET` | `/ontology/object-properties` | Lista de todas las propiedades de objeto |
| `GET` | `/ontology/projects` | Lista los archivos `.owl` guardados en `projects/` |
| `GET` | `/ontology/projects/{filename}` | Descarga un proyecto guardado por nombre de archivo |

---

### Formatos de exportación

| Formato | Extensión | Tipo MIME |
| --- | --- | --- |
| OWL/RDF-XML | `.owl` | `application/rdf+xml` |
| Turtle | `.ttl` | `text/turtle` |

---

### CORS

El servidor acepta peticiones desde los siguientes orígenes por defecto:

- `http://localhost:5173` (Vite)
- `http://localhost:3000`
- `http://127.0.0.1:5173`
- `http://127.0.0.1:3000`

---

## Tests

El proyecto incluye una suite de tests de integración para el backend ubicada en `backend/api/tests/`. Los tests cubren todos los endpoints de la API usando `pytest` y el `TestClient` de FastAPI.

### Ejecución

```bash
cd backend
pytest
```

Con informe de cobertura:

```bash
pytest --cov=api/src
```

### Dependencias de testing

```bash
pip install pytest pytest-cov httpx
```

---

### Cobertura de tests

#### Carga y gestión de la ontología

| Test | Descripción |
| --- | --- |
| `test_load_ontology_success` | Carga correcta de un `.owl` válido |
| `test_load_ontology_invalid_extension` | Rechazo de extensiones no soportadas |
| `test_load_ontology_invalid_owl_content` | Rechazo de archivos con contenido OWL inválido |
| `test_load_ontology_replaces_previous` | Al cargar una nueva ontología se reemplaza la anterior |
| `test_clear_ontology_when_loaded` | Limpieza correcta de la ontología en memoria |
| `test_clear_ontology_allows_reload` | Tras limpiar, se puede volver a cargar |

#### Exportación

| Test | Descripción |
| --- | --- |
| `test_export_ontology_owl_format` | Exporta correctamente en formato `.owl` |
| `test_export_ontology_custom_filename` | Respeta el nombre de archivo indicado |
| `test_export_to_path_success` | Exporta a una ruta del servidor |
| `test_export_to_path_invalid_directory` | Error si el directorio de destino no existe |
| `test_export_ontology_no_ontology_loaded` | Error si no hay ontología cargada |

#### Consulta de la ontología

| Test | Descripción |
| --- | --- |
| `test_get_ontology_info_success` | Devuelve IRI base y estadísticas |
| `test_get_classes_success` | Lista todas las clases correctamente |
| `test_get_classes_hierarchy` | Refleja la jerarquía de subclases |
| `test_get_individuals_success` | Lista todos los individuos |
| `test_get_individuals_properties` | Devuelve las propiedades de cada individuo |
| `test_get_data_properties_success` | Lista las propiedades de datos |
| `test_get_object_properties_success` | Lista las propiedades de objeto |

#### Creación de individuos

| Test | Descripción |
| --- | --- |
| `test_create_individual_minimal` | Crea un individuo sin clase ni propiedades |
| `test_create_individual_with_class` | Crea un individuo asignado a una clase |
| `test_create_individual_with_datatype_properties` | Asigna propiedades de datos correctamente |
| `test_create_individual_with_object_properties` | Relaciona dos individuos mediante una propiedad de objeto |
| `test_create_individual_with_multiple_classes` | Asigna múltiples clases a un individuo |
| `test_create_individual_class_not_found` | Error si la clase no existe en la ontología |
| `test_create_individual_persists` | Los cambios se persisten en el archivo `.owl` |

#### Actualización de individuos

| Test | Descripción |
| --- | --- |
| `test_update_individual_comment` | Actualiza el comentario de un individuo |
| `test_update_individual_label_change` | Renombra un individuo |
| `test_update_individual_classes` | Modifica las clases asignadas |
| `test_update_individual_datatype_properties` | Actualiza propiedades de datos |
| `test_update_individual_with_object_properties` | Actualiza relaciones entre individuos |
| `test_update_individual_not_found` | Error si el individuo no existe |
| `test_update_individual_partial_update` | Permite actualizar solo algunos campos |

#### Tests de integración

| Test | Descripción |
| --- | --- |
| `test_full_crud_workflow` | Flujo completo: carga → crea → actualiza → exporta |
| `test_multiple_individuals_creation` | Creación encadenada de varios individuos |
| `test_relationship_between_individuals` | Verifica relaciones entre individuos creados |

---

### Fixtures

| Fixture | Descripción |
| --- | --- |
| `sample_owl_content` | Ontología OWL mínima en memoria usada como base |
| `sample_owl_file` | Escribe la ontología en un archivo temporal y lo sube vía `POST /ontology/load` |
| `loaded_ontology` | Cliente con la ontología ya cargada, listo para operar sobre ella |