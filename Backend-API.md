<html>
<body>
<!--StartFragment--><h1 data-section-id="uft8m" data-start="151" data-end="172">API Backend y Tests</h1>
<p data-start="174" data-end="389">El backend expone una API REST construida con <strong data-start="220" data-end="231">FastAPI</strong> que actúa como capa de acceso a la ontología. El frontend se comunica exclusivamente a través de esta API para leer y modificar el archivo <code data-start="371" data-end="377">.owl</code> en memoria.</p>
<p data-start="391" data-end="456">La documentación interactiva (<strong data-start="421" data-end="435">Swagger UI</strong>) está disponible en:</p>
<pre class="overflow-visible! px-0!" data-start="458" data-end="492"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>http://localhost:8000/docs</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="494" data-end="497">
<h2 data-section-id="19g8vat" data-start="499" data-end="511">Endpoints</h2>
<h3 data-section-id="y3r4qx" data-start="513" data-end="540">Gestión de la ontología</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Método | Endpoint | Descripción
-- | -- | --
POST | /ontology/load | Carga un archivo de ontología en memoria
GET | /ontology/export | Descarga la ontología en memoria
POST | /ontology/save | Guarda la ontología en projects/
POST | /ontology/export-to-path | Exporta la ontología a una ruta específica
DELETE | /ontology/clear | Elimina la ontología de memoria

</div></div><!--EndFragment-->
</body>
</html>API Backend y Tests

El backend expone una API REST construida con FastAPI que actúa como capa de acceso a la ontología. El frontend se comunica exclusivamente a través de esta API para leer y modificar el archivo .owl en memoria.

La documentación interactiva (Swagger UI) está disponible en:

http://localhost:8000/docs
Endpoints
Gestión de la ontología
Método	Endpoint	Descripción
POST	/ontology/load	Carga un archivo de ontología en memoria
GET	/ontology/export	Descarga la ontología en memoria
POST	/ontology/save	Guarda la ontología en projects/
POST	/ontology/export-to-path	Exporta la ontología a una ruta específica
DELETE	/ontology/clear	Elimina la ontología de memoria

Formatos soportados de entrada:
.owl, .rdf, .ttl, .xml, .n3, .nt

⚠️ La ontología se mantiene en memoria mientras el servidor está activo.
Cada modificación se persiste automáticamente sobre el archivo cargado.

Operaciones sobre individuos
Método	Endpoint	Descripción
POST	/ontology/individual	Crea un nuevo individuo
PUT	/ontology/individual/{iri}	Actualiza un individuo existente
Cuerpo de la petición (POST /ontology/individual)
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

📌 El IRI se genera automáticamente como:

{base_iri}#{label}
Consulta de la ontología
Método	Endpoint	Descripción
GET	/ontology/info	Información general (IRI base y estadísticas)
GET	/ontology/classes	Lista de clases
GET	/ontology/individuals	Lista de individuos
GET	/ontology/data-properties	Propiedades de datos
GET	/ontology/object-properties	Propiedades de objeto
GET	/ontology/projects	Archivos guardados en projects/
GET	/ontology/projects/{filename}	Descarga un proyecto
Formatos de exportación
Formato	Extensión	Tipo MIME
OWL / RDF-XML	.owl	application/rdf+xml
Turtle	.ttl	text/turtle
CORS

Orígenes permitidos por defecto:

http://localhost:5173/

http://localhost:3000/

http://127.0.0.1:5173/

http://127.0.0.1:3000/

Tests

El proyecto incluye tests de integración en:

backend/api/tests/

Cubren todos los endpoints usando pytest y TestClient de FastAPI.

Ejecución
cd backend
pytest

Con cobertura:

pytest --cov=api/src
Dependencias
pip install pytest pytest-cov httpx
Cobertura de tests
Carga y gestión de la ontología
Test	Descripción
test_load_ontology_success	Carga un .owl válido
test_load_ontology_invalid_extension	Rechaza extensiones no soportadas
test_load_ontology_invalid_owl_content	Rechaza contenido OWL inválido
test_load_ontology_replaces_previous	Reemplaza la ontología anterior
test_clear_ontology_when_loaded	Limpia la ontología en memoria
test_clear_ontology_allows_reload	Permite recargar tras limpiar
Exportación
Test	Descripción
test_export_ontology_owl_format	Exporta en .owl correctamente
test_export_ontology_custom_filename	Respeta el nombre indicado
test_export_to_path_success	Exporta a una ruta válida
test_export_to_path_invalid_directory	Error si el directorio no existe
test_export_ontology_no_ontology_loaded	Error si no hay ontología
Consulta de la ontología
Test	Descripción
test_get_ontology_info_success	Devuelve estadísticas e IRI
test_get_classes_success	Lista clases correctamente
test_get_classes_hierarchy	Incluye jerarquía de clases
test_get_individuals_success	Lista individuos
test_get_individuals_properties	Incluye propiedades
test_get_data_properties_success	Lista propiedades de datos
test_get_object_properties_success	Lista propiedades de objeto
Creación de individuos
Test	Descripción
test_create_individual_minimal	Crea sin propiedades
test_create_individual_with_class	Asigna clase
test_create_individual_with_datatype_properties	Añade propiedades de datos
test_create_individual_with_object_properties	Relaciona individuos
test_create_individual_with_multiple_classes	Asigna múltiples clases
test_create_individual_class_not_found	Error si la clase no existe
test_create_individual_persists	Persiste en el .owl
Actualización de individuos
Test	Descripción
test_update_individual_comment	Actualiza comentario
test_update_individual_label_change	Renombra individuo
test_update_individual_classes	Modifica clases
test_update_individual_datatype_properties	Actualiza propiedades de datos
test_update_individual_with_object_properties	Actualiza relaciones
test_update_individual_not_found	Error si no existe
test_update_individual_partial_update	Permite actualización parcial
Tests de integración
Test	Descripción
test_full_crud_workflow	Flujo completo (load → create → update → export)
test_multiple_individuals_creation	Creación de múltiples individuos
test_relationship_between_individuals	Verifica relaciones
Fixtures
Fixture	Descripción
sample_owl_content	Ontología OWL mínima en memoria
sample_owl_file	Archivo temporal subido vía API
loaded_ontology	Cliente con ontología cargada
