# Modelo Ontológico

## 1. Ontología base

La aplicación OSDi se basa en la ontología **StaDiOS** (*Standard Description of Diseases for Ontology Studies*), cuya IRI es:

http://www.semanticweb.org/storh/ontologies/2022/11/StaDiOS



El archivo de la ontología en formato `.owl` se encuentra en `frontend/public/StaDiOS.owl`.

StaDiOS proporciona la estructura semántica necesaria para modelar enfermedades, su progresión, las intervenciones y los parámetros asociados dentro del sistema.

---

## 2. Clases principales

Las clases de la ontología se organizan en distintos módulos temáticos:

| Módulo | Clases |
|--------|--------|
| **Enfermedad** | `Disease`, `InheritedDisease`, `RareDisease`, `InfectiousDisease` |
| **Progresión clínica** | `Manifestation` (ACUTE/CHRONIC), `Development` (NATURAL/MODIFIED) |
| **Reglas de combinación** | `CoexistentDiseaseProgressionSet`, `AlternativeDiseaseProgressionSet`, `SequentialDiseaseProgressionSet` |
| **Intervenciones** | `Intervention`, `TreatmentStrategy`, `DetectionStrategy`, `FollowUpStrategy` |
| **Población** | `Population`, `EpidemiologicalParameter`, `Attribute` |
| **Parámetros** | `DeterministicParameter`, `SecondOrderUncertaintyParameter`, `ModifierParameter` |
| **Distribuciones** | `NormalDistributionExpression`, `UniformDistributionExpression`, `BetaDistributionExpression`, `GammaDistributionExpression` |
| **Economía** | `Cost`, `Utility` |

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