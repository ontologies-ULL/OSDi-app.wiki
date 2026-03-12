# OSDi App — Documentación

Bienvenido a la wiki oficial de **OSDi App**, una herramienta web para la construcción y gestión de modelos de enfermedad basados en la ontología OSDi (*Ontology for the Simulation of Diseases*).

---

## ¿Qué es OSDi App?

OSDi App es una interfaz gráfica que permite a investigadores y economistas de la salud definir enfermedades, su progresión clínica, parámetros poblacionales e intervenciones sanitarias de forma estructurada, sin necesidad de escribir OWL directamente. El resultado es un fichero `.owl` válido que puede cargarse en modelos de simulación de evaluación económica sanitaria.

---

## Contenido de la documentación

| Página | Descripción |
|--------|-------------|
| [Arquitectura](Arquitectura) | Visión general del sistema: stack tecnológico, estructura de carpetas y flujo de datos entre frontend, backend y ontología |
| [Backend API](Backend-API) | Endpoints disponibles, formatos soportados, códigos de respuesta y suite de tests |
| [Modelo Ontológico](Modelo-Ontologico) | Clases OSDi utilizadas, propiedades clave y estructura de los individuos generados |
| [Frontend](Frontend) | Descripción detallada de cada página de la aplicación y sus funcionalidades |
| [Configuración](Configuracion) | Requisitos previos y pasos para ejecutar el proyecto en local |

---

## Flujo de trabajo básico

1. **Crea o carga un proyecto** desde la pantalla de inicio
2. **Define la enfermedad** — nombre, tipo y referencias bibliográficas
3. **Modela la progresión** — manifestaciones, reglas de combinación y desarrollos
4. **Añade etapas** si la enfermedad tiene una estructura jerárquica de fases
5. **Configura la población** — prevalencia, incidencia, mortalidad y esperanza de vida
6. **Define las intervenciones** — costes, utilidades, efectos y parámetros de diagnóstico
7. **Visualiza el grafo** para verificar la coherencia del modelo antes de exportar

---

## Repositorio

El código fuente está disponible en [github.com/ontologies-ULL/OSDi-app](https://github.com/ontologies-ULL/OSDi-app).
