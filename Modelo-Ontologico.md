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

## 4. Modelado de la enfermedad y su progresión

### 4.1 Definición de la enfermedad

El usuario introduce el nombre, una descripción clínica y su clasificación ontológica (hereditaria, rara, infecciosa). Opcionalmente puede vincular códigos de sistemas de referencia externos como ICD-10, SNOMED CT, OMIM o Disease Ontology.

**Individual resultante en la ontología:**

> **`DeficienciaVitaminaB6`**
> - **Clases:** `Disease` · `RareDisease` · `InheritedDisease`
>
> | Propiedad | Valor |
> |-----------|-------|
> | `hasRefToICD` | `"E53.8"` |
> | `hasRefToOMIM` | `"253260"` |

---

### 4.2 Manifestaciones clínicas

Cada manifestación representa un síntoma o complicación de la enfermedad. El usuario indica su nombre, descripción y tipo: **aguda** (`AcuteManifestation`) o **crónica** (`ChronicManifestation`).

**Individual resultante en la ontología:**

> **`PerdidaAuditiva`**
> - **Clases:** `ChronicManifestation`
>
> | Propiedad | Valor |
> |-----------|-------|
> | `hasDescription` | `"Deterioro progresivo de la capacidad auditiva"` |

---

### 4.3 Reglas de combinación

Las reglas de combinación agrupan manifestaciones y definen cómo coexisten en el modelo. Existen tres tipos:

| Tipo | Clase | Significado |
|------|-------|-------------|
| **Coexistente** | `CoexistentDiseaseProgressionSet` | Todas las manifestaciones pueden darse simultáneamente |
| **Alternativa** | `AlternativeDiseaseProgressionSet` | Solo una ocurre (mutuamente excluyentes). Admite `hasNullProgression` |
| **Secuencial** | `SequentialDiseaseProgressionSet` | Las manifestaciones se suceden en orden temporal. Se indica la primera con `hasFirst` |

**Individual resultante en la ontología:**

> **`ReglaCombinacionCoexistente`**
> - **Clases:** `CoexistentDiseaseProgressionSet`
>
> | Propiedad | Valor |
> |-----------|-------|
> | `hasDescription` | `"Las manifestaciones pueden coexistir"` |
> | `hasDiseaseProgression` | `PerdidaAuditiva` |
> | `hasDiseaseProgression` | `ProblemasVisuales` |
> | `hasDiseaseProgression` | `DeficitNeurologico` |

---

### 4.4 Desarrollos clínicos

Un desarrollo (*Development*) modela una forma concreta de evolución de la enfermedad, agrupando manifestaciones y reglas de combinación. Por ejemplo, "historia natural sin cribado" y "con cribado precoz" serían dos desarrollos distintos de la misma patología.

**Individual resultante en la ontología:**

> **`HistoriaNaturalSinCribado`**
> - **Clases:** `Development`
>
> | Propiedad | Valor |
> |-----------|-------|
> | `hasDescription` | `"Progresión sin intervención de detección"` |
> | `hasDiseaseProgression` | `ManifestacionAguda` |
> | `hasDiseaseProgression` | `ReglaCombinacionCoexistente` |

---

## 5. Modelado de la población

La página de población permite definir el grupo de pacientes sobre el que se aplica el modelo, incluyendo sus características demográficas y parámetros epidemiológicos.

Los parámetros pueden ser **deterministas** (valor único) o **estocásticos** (con distribución de probabilidad). En el caso estocástico, se crea un individuo adicional que representa la distribución, que puede ser Normal, Uniforme, Beta o Gamma.

**Individuos resultantes en la ontología:**

> **`PoblacionEspanola`**
> - **Clases:** `Population`
>
> | Propiedad | Valor |
> |-----------|-------|
> | `hasDescription` | `"Adultos en España con predisposición genética"` |
> | `hasGeographicalContext` | `"Spain"` |
> | `hasMinAge` | `18` |
> | `hasMaxAge` | `75` |
> | `hasSize` | `540963` |
> | `hasAge` | `PoblacionEspanola_Age` |
> | `hasSex` | `PoblacionEspanola_FemaleProportion` |
> | `hasLifeExpectancy` | `PoblacionEspanola_LifeExpectancy` |
> | `hasEpidemiologicalParameter` | `Enfermedad_Prevalencia` |
> | `hasEpidemiologicalParameter` | `Enfermedad_Incidencia` |
> | `hasEpidemiologicalParameter` | `Enfermedad_Mortalidad` |

> **`Enfermedad_Prevalencia`**
> - **Clases:** `Parameter` · `EpidemiologicalParameter` · `SecondOrderUncertaintyParameter`
>
> | Propiedad | Valor |
> |-----------|-------|
> | `hasExpectedValue` | `0.0000147885` |
> | `hasSource` | `"PubMed 2023"` |
> | `hasDataItemType` | `DI_Prevalence` |
> | `hasUncertaintyCharacterization` | `Enfermedad_Prevalencia_Distribution` |

> **`Enfermedad_Prevalencia_Distribution`**
> - **Clases:** `BetaDistributionExpression`
>
> | Propiedad | Valor |
> |-----------|-------|
> | `hasAlfaParameter` | `2.0` |
> | `hasBetaParameter` | `38.0` |

---

## 6. Modelado de intervenciones

Las intervenciones representan estrategias terapéuticas, de cribado o diagnóstico evaluadas en el modelo. Para cada una se pueden definir costes, utilidades y efectos modificadores. Las de cribado y diagnóstico admiten adicionalmente parámetros de sensibilidad y especificidad.

Cada coste, utilidad o efecto se modela como un individuo `Parameter` independiente, permitiendo expresar su incertidumbre mediante distribuciones.

**Individuos resultantes en la ontología:**

> **`ProgramaCribadoNeonatal`**
> - **Clases:** `ScreeningIntervention`
>
> | Propiedad | Valor |
> |-----------|-------|
> | `isAssessedIntervention` | `true` |
> | `hasDescription` | `"Detección precoz de la enfermedad X en recién nacidos"` |
> | `hasCost` | `ProgramaCribadoNeonatal_CostePrograma` |
> | `hasUtility` | `ProgramaCribadoNeonatal_CalidadDeVida` |
> | `hasSensitivity` | `ProgramaCribadoNeonatal_Sensibilidad` |
> | `hasSpecificity` | `ProgramaCribadoNeonatal_Especificidad` |
> | `involvesModification` | `ProgramaCribadoNeonatal_EfectoDeteccion` |

> **`ProgramaCribadoNeonatal_CostePrograma`**
> - **Clases:** `Parameter` · `Cost` · `SecondOrderUncertaintyParameter`
>
> | Propiedad | Valor |
> |-----------|-------|
> | `hasExpectedValue` | `500.0` |
> | `appliesOneTime` | `false` |
> | `hasYear` | `2023` |
> | `hasSource` | `"Ministerio de Sanidad 2023"` |
> | `hasDataItemType` | `Currency_Euro` |
> | `hasUncertaintyCharacterization` | `ProgramaCribadoNeonatal_CostePrograma_Distribution` |

> **`ProgramaCribadoNeonatal_EfectoDeteccion`**
> - **Clases:** `Parameter` · `ModifierParameter` · `SecondOrderUncertaintyParameter`
>
> | Propiedad | Valor |
> |-----------|-------|
> | `hasExpectedValue` | `0.45` |
> | `hasDescription` | `"Reduce la mortalidad un 45%"` |
> | `hasDataItemType` | `DI_RelativeRisk` |
> | `modifies` | `Enfermedad_Mortalidad` |