---
name: decision-questions
description: "Diseñar preguntas tipadas y estados para decision models locales (noul/choice/score por /v1/systemone en Ollama, o cualquier API de decisiones tipadas). Usar al escribir o revisar un pre-filtro, clasificador o gate que consulte un decision model, al convertir una heurística o un paso de LLM en pregunta tipada, o al diagnosticar por qué las probabilidades no separan las clases."
---

# Preguntas tipadas para decision models

Un decision model no genera texto: recibe un `state` y un lote de preguntas
tipadas y devuelve probabilidades calibradas en una pasada. El contrato que
gobierna todo: **el modelo da la señal, tu código decide**. Una pregunta que le
pida al modelo tomar la decisión está en la capa equivocada.

Destilado de la skill oficial `typesafe-ai` (craft), los pitfalls y pilots
medidos de `jev-skill`, y la investigación del repo
(`/home/alan/Documents/CATIA/docs/research/jev-skill-referencias.md`,
`.../ideas-system1-proyecto.md`). Las reglas valen para Jev hosted y para los
modelos abiertos locales (tev1, nimble, kev vía Ollama; laya por su paquete
pip propio, no Ollama): la categoría comparte los mismos modos de fallo.
Laya comparte además el contrato tipado exacto (`choice`/`score`/`noul`): el
mismo set de preguntas corre en ambas rutas — backtests cruzados sin
reescribir nada.

## El estado

- **Estructurado por el parse, nunca texto crudo.** El modelo recibe el JSON
  que el pipeline ya extrajo (campos tipados, severidades, conteos). Mandarle
  el documento original es el failure mode de "estados grandes con ruido".
- **La aritmética queda en Python.** Tolerancias, z-scores, fechas,
  comparaciones numéricas: las calcula el código y al modelo le pasan
  **categorías reducidas** ("LF-6-UMLAUT: +4σ, 3 criterios nuevos"). Los
  decision models no cuentan de forma fiable; es failure mode documentado por
  el propio vendedor.
- **Un dominio por petición.** Un state compartido con las preguntas de una
  familia o criterio es el patrón seguro. El anti-patrón medido es el
  mega-batch: resultados peores a 40/80 filas por state que a 1-20 en tareas
  de labels estructurados (reporte de pg-jev citado en jev-skill §4.4). Si
  necesitas más, parte en lotes y compara tamaños sobre los mismos labels.
- **Las preguntas se responden en paralelo**: añadir preguntas a un mismo
  state casi no sube latencia ni coste. Eso hace barato preguntar de más y
  filtrar en código.

## Las preguntas

- **Atómicas** ("gut-check"): una decisión binaria o de escala por pregunta.
  Descompón la compleja en varias y combina los pesos en tu código. Cambiar
  ponderaciones debe ser editar coeficientes, nunca editar prompts.
- **El caso nulo aparte.** Pregunta "¿no hay nada que decidir aquí?" en su
  propia pregunta; no la mezcles con la positiva.
- **Dependientes = llamada nueva.** Una pregunta que necesita la respuesta de
  otra como evidencia no va en el mismo lote: llamada nueva con la evidencia
  nueva (contrato de uso en `jev-setup`). Las independientes sí viajan
  juntas en el mismo request.
- **En `choice`, mira la distribución completa**, no solo la etiqueta
  ganadora: una respuesta bimodal se ve en la distribución y queda tapada por
  la posición.
- **Guía de diseño del score**: define la rúbrica con anclas concretas; si el
  resultado importa, valida la rúbrica con casos propios antes de creerle el
  número.

## Leer la respuesta

- **`p` (probabilidad) y `confidence` (concentración) son señales distintas.**
  Nunca las intercambies en silencio: el pilot BBH de jev-skill midió 118
  ítems aceptados con p ≥ 0.9 (89 % correcto) contra 100 con confidence ≥ 0.9
  (92 %) sobre el mismo dataset. Registra ambas por decisión y decide con la
  distribución; "confidence is rarely the gate".
- **La banda 0.7/0.3 es punto de partida del vendedor, no política
  calibrada.** El umbral real se calibra por familia con datos propios y se
  valida held-out: eso es el trabajo de la skill `decision-backtest`, no de
  esta.
- **La salida nunca ejecuta acciones.** El consumidor lee el resultado y
  decide; el descarte nunca es automático (el humano confirma). La salida
  tipada tampoco es frontera de seguridad: si el pipeline consume texto de
  terceros, el input es atacable y el gate determinista manda.
- **La abstención declarada es revisión, no error.** Para Laya: `abstain`,
  `prediction_set` con más de una opción, o `unbound` (fuera de distribución)
  caen en `needs_review` para el humano — el mismo trato que las etiquetas de
  revisión de Jev (`unknown`, `insufficient_evidence`). Decisión por `route`,
  nunca por un número de confidence; jamás se convierte la duda en acción ni
  en "probablemente sí".

## Yellow flags (de la skill oficial, señales de overfitting)

Cualquiera de estas es una señal de que estás ajustando al benchmark y no al
dominio:

- criteria que nombran ítems de test concretos,
- caveats que explican quirks observados en vez de reglas del dominio,
- umbrales ajustados a una handful de casos vistos,
- tests que asertan valores de probabilidad exactos,
- código que sobreescribe respuestas del modelo.

## Reglas del entorno

- Respeta las reglas de red del proyecto: el Validador CATIA exige
  **localhost-only** (nada hosted, regla I3/#23); los demás proyectos pueden
  usar la ruta única de OpenCode System One con `jev-1.13-free` (ver
  `jev-setup`). Cliente stdlib (`urllib`) alcanza para `/v1/systemone` en
  ambos casos; el ML corre como servicio aparte. Para los proyectos
  localhost-only, **Laya** (instalada en Tardis en `~/laya/venv`) es el
  comparable que no sale a la red en inferencia — misma caja de preguntas
  (ver `decision-backtest`).
- **Jev no se reemplaza por System 2 cuando falla** (decisión del usuario,
  2026-11-21): si la llamada falla o falta evidencia, el resultado es
  `needs_review` para el humano — nunca pedirle a un LLM de chat que haga el
  juicio en lugar de Jev. Lo que sí está permitido es **escalar a System 2
  deliberadamente** (p. ej. la pregunta `escalate_to_system2` marca el ítem y
  el host lo manda a análisis más profundo): eso es un flujo de dos niveles,
  no un sustituto de Jev.
- **Pin del modelo resuelto**, no del alias pedido: el alias `jev-latest`
  cambió de 1.13 a 1.14 sin aviso; los receipts de jev-skill muestran un alias
  resolviendo a un snapshot fechado. La misma regla para quantizations locales.
- El wording de preguntas y umbrales viaja con hash (`question_hash`): las
  filas de antes de un cambio no se mezclan con las de después. El protocolo
  completo vive en `decision-backtest` y `decision-shadow`.

## Fuentes

- Skill oficial `typesafe-ai/skills` (`skills/typesafe-ai/SKILL.md`, craft y
  yellow flags).
- `wuyoscar/jev-skill`: `pitfalls.md`, CLI `jev.py`, pilot BBH
  (`evals/CALIBRATION_RESULTS.md`).
- Investigación del repo: `docs/research/ideas-system1-proyecto.md` (H1,
  jaggedness, calibración por familia), `docs/research/system1-models-jev.md`
  (9 failure modes oficiales).
