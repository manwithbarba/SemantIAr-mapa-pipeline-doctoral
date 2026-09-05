# SemantIAr · mapa del pipeline doctoral v3

Esta publicación es el mapa interactivo y autocontenido del pipeline doctoral
de SemantIAr. Fue actualizada el **5 de septiembre de 2026** para que la
secuencia visible y los enlaces operativos coincidan con la implementación
consolidada y no con módulos históricos.

## Qué es SemantIAr

SemantIAr transforma texto clínico libre en una salida estructurada,
contextualizada, vinculada a SNOMED CT y auditable. No es un sistema de
diagnóstico ni una herramienta de prescripción.

El pipeline doctoral activo combina:

- GLiNER para extracción de spans clínicos;
- reglas de contexto para polaridad, certeza, temporalidad y sujeto;
- SapBERT/FAISS para recuperar candidatos SNOMED CT;
- IIS Monte Carlo para medir estabilidad léxico-semántica;
- MRCM para validar compatibilidad ontológica;
- reconciliación entre categoría NER y Semantic Tag;
- fusión ponderada de cinco señales de confianza;
- trazabilidad por entidad, configuración y decisión.

## Secuencia real

```text
Texto libre
  → Capa 1: Capa1Normalizer
  → Capa 2: GLiNER + ClinicalContextEnricher
  → Paso 3a: filtro de parámetros de medición
  → Capa 3: Resolver + IISCalculator
  → Capa 4: Capa4MrcmValidator
  → Paso 3b: filtro de frases administrativas
  → Paso 2: reconciliación NER ↔ SNOMED Semantic Tag
  → Capa 5: confianza + traza
  → resultado doctoral
```

El orden importa. Paso 3a evita que los signos vitales se mezclen con
hallazgos clínicos; Paso 3b elimina ruido de formularios después de la
validación; Paso 2 comprueba la categoría antes de consolidar la confianza.

## Contrato dual de texto

La extracción conserva `original_text` para NER y offsets. La resolución usa
`normalized_text` o `entity.resolution_text`. Por lo tanto:

- la evidencia visible siempre puede localizarse en la nota original;
- normalizar no significa sobrescribir la fuente;
- una expansión de abreviatura no debe cambiar la posición del span;
- el IIS mide estabilidad del enlace, no verdad clínica.

## Resultado y precedencia

`DoctoralPipelineResult` puede contener `entities`,
`discarded_entities`, `measurement_entities`, `semantic_records`,
`structured_observations`, metadatos de ejecución y trazas.

La precedencia operacional es:

```text
discard → review → confianza estadística
```

La confianza no puede reactivar una entidad descartada por una compuerta.
MRCM ausente, IIS inestable o un fallo técnico deben quedar explícitos.

La fusión de confianza usa estos pesos congelados en la configuración doctoral:

| Señal | Peso |
|---|---:|
| GLiNER | 0,30 |
| similitud vectorial | 0,20 |
| IIS | 0,30 |
| MRCM | 0,10 |
| histórico/precedente | 0,10 |

## Archivos publicados

- `index.html`: entrada principal del mapa.
- `doctoral-pipeline.html`: copia estable de la misma vista, para enlaces
  directos y Pages.
- `README.md`: descripción de la arquitectura y contrato de interpretación.
- `.nojekyll`: evita transformaciones innecesarias de GitHub Pages.

La publicación no incorpora notas clínicas reales, corpus humanos, trazas,
modelos, índices FAISS, bases SNOMED CT ni secretos. Es una vista documental
del sistema; para ejecutar el pipeline se requieren los artefactos autorizados
del repositorio doctoral privado.

## Perfil portable para notebook CPU

No se mantiene un tercer repositorio de código para CPU: la versión portable es
el mismo pipeline doctoral con PyTorch/FAISS en CPU. La guía reproducible para
una notebook de 32 GB está en
[`docs/OPERACION_CPU_32GB.md`](https://github.com/manwithbarba/proyecto_doctoral_semantiar_15_05_26/blob/codex/pipeline-optimization-20260723/docs/OPERACION_CPU_32GB.md).
La página del anotador se publica por separado en
[`semantiar_anotador`](https://github.com/manwithbarba/semantiar_anotador).

## Fuente y estado

La regeneración se basa en la rama
`codex/pipeline-optimization-20260723`, commit
`1151c8f` (5/09/2026). El código y las pruebas del repositorio doctoral son la
autoridad de comportamiento; este repositorio es una superficie de explicación.

