# Interfaz de usuario

La aplicación está compuesta por varias páginas que guían al usuario a través de la definición completa del modelo de enfermedad. La navegación se realiza mediante la barra superior (**Navbar**), que agrupa las secciones en un menú desplegable por enfermedad y accesos directos a Población e Intervenciones.

---

## Pantalla de inicio

Al acceder a la aplicación, el usuario debe identificarse con un nombre de usuario. Una vez autenticado, se muestra la pantalla principal con:

- Un botón **Crear Nuevo Proyecto**, que carga la ontología base en el backend e inicia un nuevo modelo.
- Una descripción del flujo de trabajo en tres pasos.
- Una galería con los **proyectos anteriores** guardados en el servidor.

<p align="center">
  <img width="90%" alt="Captura de pantalla 2026-03-08 183949" src="https://github.com/user-attachments/assets/7b145593-6673-4fc4-b0ce-b6450272afc3" />
</p>

---

## Enfermedad

Primera sección del modelo. El usuario define la identidad de la patología:

- **Nombre** de la enfermedad (requerido)
- **Descripción clínica**
- **Clasificación ontológica**: hereditaria, rara, infecciosa (selección múltiple)
- **Códigos de referencia externos**: ICD-10, SNOMED CT, OMIM, Disease Ontology

A la derecha del formulario se muestra un resumen en tiempo real con los datos introducidos y los elementos de progresión vinculados a la enfermedad.

<p align="center">
  <img width="90%" alt="Captura de pantalla 2026-03-08 192202" src="https://github.com/user-attachments/assets/f0e6c16c-73ca-4b09-a4f6-cca0c94e81d7" />
</p>

---

## Progresión

En esta sección se definen los elementos que componen la progresión clínica de la enfermedad. Se divide en dos subsecciones accesibles por pestañas:

### Manifestaciones

El usuario define cada síntoma o complicación de la enfermedad:

- **Nombre / Identificador** (requerido)
- **Descripción clínica**
- **Tipo**: aguda o crónica

Las manifestaciones creadas se listan en la parte derecha y quedan disponibles para ser usadas en reglas de combinación y desarrollos.

<p align="center">
  <img width="90%" alt="Captura de pantalla 2026-03-08 192522" src="https://github.com/user-attachments/assets/499c8f1d-17da-4e76-83c0-9cdd7db9c3f4" />
</p>

### Reglas de combinación

Permiten agrupar manifestaciones y definir cómo se relacionan entre sí:

- **Nombre / Identificador** (requerido)
- **Tipo de regla**: coexistente, alternativa o secuencial
- **Manifestaciones afectadas**: selección múltiple desde las ya creadas
- **hasNullProgression** _(solo alternativa)_: indica que ninguna manifestación puede ocurrir
- **hasFirst** _(solo secuencial)_: selecciona la manifestación de inicio

<p align="center">
  <img width="90%" alt="Captura de pantalla 2026-03-08 193214" src="https://github.com/user-attachments/assets/be435e48-37f8-450d-962f-efa62a38b1b1" />
</p>

---

## Desarrollo

Un desarrollo modela una forma concreta de evolución de la enfermedad, agrupando manifestaciones y reglas de combinación. Por ejemplo: "historia natural" y "con detección precoz" serían dos desarrollos distintos.

El usuario define:

- **Nombre / Identificador** (requerido)
- **Descripción**
- **Elementos de progresión vinculados**: selección múltiple de manifestaciones y reglas ya creadas

<p align="center">
  <img width="90%" alt="Captura de pantalla 2026-03-08 193845" src="https://github.com/user-attachments/assets/b882775d-58ee-4405-9ce4-725bba4d78d0" />
</p>

---

## Etapas

Permite dividir la progresión de la enfermedad en fases jerárquicas. Para cada etapa se define:

- **Nombre / Identificador** (requerido)
- **Descripción**
- **Subprogresiones**: manifestaciones que pertenecen específicamente a esa etapa

<p align="center">
  <img width="90%" alt="Captura de pantalla 2026-03-08 195200" src="https://github.com/user-attachments/assets/112ab0d5-649f-4023-9568-75a9d111e2bf" />
</p>

---

## Población

Define el grupo de pacientes sobre el que se aplica el modelo. Se organiza en varias subsecciones:

- **Datos generales**: nombre, descripción, tamaño y localización geográfica
- **Demografía**: edad media, rango de edad, proporción femenina
- **Esperanza de vida**
- **Parámetros epidemiológicos**: prevalencia, incidencia, mortalidad
- **Atributos personalizados**: el usuario puede añadir cualquier variable adicional

Cada parámetro puede definirse como **determinista** (valor único) o **estocástico** (con distribución Normal, Uniforme, Beta o Gamma), indicando en ambos casos el valor esperado y la fuente bibliográfica.

<p align="center">
  <img width="90%" alt="Captura de pantalla 2026-03-17 132926" src="https://github.com/user-attachments/assets/b2c3c87a-9941-47ba-8f35-f95c75544691" />
</p>

---

## Intervenciones

Permite modelar las estrategias evaluadas en el análisis económico. El usuario define:

- **Nombre** y **descripción**
- **Tipo**: terapéutica, cribado o diagnóstico
- **Estado de evaluación**: evaluada o no evaluada

Y para cada intervención puede añadir:

- **Costes**: importe, moneda, periodicidad (único o anual), año y fuente
- **Utilidades**: valor (0–1), tipo (utilidad o desutilidad) y fuente
- **Sensibilidad y especificidad** _(solo cribado y diagnóstico)_
- **Efectos modificadores**: valor, tipo OSDi (`DI_RelativeRisk`, `DI_Probability`…) y parámetros que modifica

Todos los parámetros admiten modo estocástico con distribución de probabilidad.

<p align="center">
  <img width="90%" alt="Captura de pantalla 2026-03-09 104636" src="https://github.com/user-attachments/assets/3b661660-5996-411f-9b46-e168e7ae7d36" />
</p>

---

## Grafo de la ontología

En todas las páginas de definición del modelo está disponible un **grafo interactivo** en la parte derecha que representa visualmente las entidades creadas y sus relaciones. Los nodos corresponden a individuos de la ontología y las aristas a las propiedades de objeto que los conectan.

El grafo se actualiza automáticamente conforme el usuario va guardando elementos.

<p align="center">
  <img width="90%" alt="Captura de pantalla 2026-03-08 194657" src="https://github.com/user-attachments/assets/ad7b83a4-e33f-4cfe-b549-8ca5ccca3754" />
</p>