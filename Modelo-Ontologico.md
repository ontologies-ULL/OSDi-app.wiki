# Modelo Ontológico

## 1. Ontología base

La aplicación OSDi-app se basa en la ontología **OSDi** (*Ontology for the Simulation of Diseases*), cuya IRI es:

https://w3id.org/ontologies-ULL/OSDi


El archivo de la ontología en formato `.owl` se encuentra en `docs/latest/ontology.owl`.

OSDi proporciona la estructura semántica necesaria para modelar enfermedades, su progresión, las intervenciones y los parámetros asociados dentro del sistema.

---

## 2. Clases principales

Las clases de la ontología se organizan en distintos módulos temáticos:

## 2. Clases principales

| Clase | Función |
|-------|---------|
| `Disease` | Representa una patología o condición médica que afecta a un individuo. |
| `Disease Progression` | Define la evolución de una enfermedad a lo largo del horizonte temporal del modelo. |
| `Manifestation` | Representa los diferentes síntomas o complicaciones que pueden aparecer durante el transcurso de una enfermedad. |
| `Development` | Modela las diferentes manifestaciones y etapas que puede sufrir la progresión de una enfermedad. |
| `Stage` | Define las distintas fases que componen la progresión de la patología. |
| `Parameter` | Constituye un conjunto de variables que intervienen en el cálculo de resultados o en la descripción de ciertas entidades del modelo. Pueden expresarse mediante valores numéricos o atributos cualitativos. |
| `Parameter Nature` | Clasifica la naturaleza del parámetro dentro del modelo, indicando si su valor es determinístico, estocástico de primer o segundo orden, o calculado. |
| `Probability Distribution Expression` | Representa las distribuciones de probabilidad empleadas para capturar la incertidumbre de los parámetros o resultados. |
| `Pathway` | Describe la cadena de estados o acontecimientos que explican la aparición, desarrollo o manifestación de una enfermedad. |
| `Attribute` | Representa un elemento descriptivo que permite definir las características de los individuos de la población afectada dentro del modelo. |
| `Population` | Define los distintos grupos poblacionales, incorporando información demográfica, epidemiológica y otros atributos relevantes. |
| `Intervention` | Modela las diferentes estrategias terapéuticas que pueden modificar la evolución de una patología y el uso de recursos sanitarios, objeto de evaluación o usadas como comparadores en el análisis económico. |


---

## 3. Propiedades clave

Las propiedades permiten establecer relaciones entre entidades y definir sus atributos.

**Object properties más relevantes:**

| Propiedad | Descripción |
|-----------|-------------|
| `hasDiseaseDevelopments` | Relaciona una enfermedad con sus desarrollos clínicos |
| `hasDevelopmentManifestations` | Relaciona un desarrollo con sus manifestaciones |
| `hasManifestationCost` | Coste asociado a una manifestación |
| `hasUtility` | Utilidad de salud asociada a una manifestación o población |
| `hasEpidemiologicalParameter` | Parámetro epidemiológico de una población |
| `hasUncertaintyCharacterization` | Distribución de incertidumbre de un parámetro estocástico |
| `modifies` | Relación entre un `ModifierParameter` y el parámetro que modifica |

**Datatype properties más relevantes:**

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `hasDescription` | `xsd:string` | Descripción textual de la entidad |
| `hasExpectedValue` | `xsd:double` | Valor esperado de un parámetro |
| `hasProbability` | `xsd:double` | Probabilidad de ocurrencia |
| `hasDuration` | `xsd:double` | Duración de una manifestación |
| `hasOnSetAge` | `xsd:double` | Edad de inicio de una manifestación |
| `hasCountry` | `xsd:string` | País de referencia de una población |
| `hasAmount` | `xsd:double` | Valor monetario de un coste |
| `hasCurrency` | `xsd:string` | Moneda del coste |
| `hasCurrency` | `xsd:string` | Referencia del parámetro |

---

## 4. Patrones ontológicos

El modelo sigue varios patrones ontológicos que estructuran su comportamiento:

### Strategy Pattern
Las intervenciones se modelan mediante una estrategia compuesta por pasos (`TreatmentStepStrategy`, `DetectionStepStrategy`, `FollowUpStepStrategy`). Cada paso referencia una acción concreta (`Treatment`, `Detection`, `FollowUp`).

### Modification Pattern
Las intervenciones pueden modificar parámetros de manifestaciones o desarrollos clínicos mediante entidades intermedias (`ManifestationModification`, `DevelopmentModification`), sin alterar directamente la entidad original.

### Uncertainty Pattern
Un parámetro puede ser determinista (`DeterministicParameter`) o estocástico (`SecondOrderUncertaintyParameter`). En el caso estocástico, se asocia a un individuo de distribución independiente mediante `hasUncertaintyCharacterization`.

### Progression Pattern
Las manifestaciones se agrupan mediante reglas de combinación que determinan cómo coexisten en el modelo:
- **Coexistente** — todas las manifestaciones ocurren simultáneamente
- **Alternativa** — solo una de las manifestaciones ocurre (mutuamente excluyentes)
- **Secuencial** — las manifestaciones se suceden en orden temporal

---

## 5. Estructura de un individuo

Los individuos en la ontología se definen mediante:

- Una **IRI única** con el formato `{base_ontología}#{label}`
- Una o varias **clases** asociadas
- **Object properties** que los relacionan con otros individuos
- **Datatype properties** que describen sus atributos literales

**Ejemplo — parámetro epidemiológico estocástico:**

Individual: Diabetes_Prevalence
Classes:   EpidemiologicalParameter, SecondOrderUncertaintyParameter
Properties:
hasExpectedValue             → 0.05
hasSource                    → "WHO 2023"
hasUncertaintyCharacterization → Diabetes_Prevalence_Distribution

Individual: Diabetes_Prevalence_Distribution
Classes:   BetaDistributionExpression
Properties:
hasAlfaParameter  → 2.0
hasBetaParameter  → 38.0