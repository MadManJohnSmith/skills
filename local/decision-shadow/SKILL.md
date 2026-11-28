---
name: decision-shadow
description: "Instrumentar un decision model en modo sombra dentro de un pipeline de pasos fijos: log por decisión con provenance, join contra las marcas humanas y lectura manual de muestra. Usar al activar por primera vez un pre-filtro o aviso, al recalibrar con datos nuevos, o al vigilar drift de un judge que ya está en producción."
---

# Modo sombra para decision models

El shadow mode es el único puente honesto entre el backtest (datos viejos,
etiquetas completas) y la integración (datos vivos, etiquetas ausentes): el
modelo corre, logea y sugiere, pero **no cambia nada**. Su producto es el log
más el join contra las marcas humanas.

Complementa a `decision-questions` (cómo se diseñan las preguntas que
sombreas) y a `decision-backtest` (el protocolo offline cuyas etiquetas
alimentan tus joins — y al que devuelven las marcas que recolectas). El
ciclo completo y la retirada viven en `decision-pipeline`.

La lección metodológica que da forma a todo (de shimo4228/jev-skill-router,
retirado tras su semana en sombra con resultado negativo publicado): la
atribución causal solo es legible en **pipelines de pasos fijos**. En un agente
que decide su propio paso siguiente, una línea añadida contamina todo lo
posterior y el log no puede separar las causas. Antes de encender el shadow,
confirma que tu pipeline tiene pasos fijados en código; si no, primero fija los
pasos.

## El log (una línea JSON por decisión)

- `model` **resuelto** (no el alias), `model_hash` si es local (para Laya:
  fija `revision=` y `expected_sha256=` del checkpoint al instanciar —
  cambiar cualquiera abre época nueva); versión del
  tool que invoca; `question_hash` = hash del wording **más los umbrales** —
  las filas escritas tras cambiar cualquiera de los dos no se mezclan con las
  viejas.
- Entrada por **hash y longitud**, nunca el texto en claro; salida completa
  (distribución, `p`, `confidence`); `usage` y `elapsed_ms`.
- El log es append-only y fuera del repo (mismo trato que la evidencia).

## El join contra la realidad

- Cruza el log contra las marcas humanas por la clave natural del pipeline
  (corrida, criterio) o su equivalente. Cuenta `sugerido` / `seguido` /
  `no-usado`, agrupado por (model, question_hash).
- **La ventana temporal solo hace falta cuando la etiqueta es comportamiento
  observado**; si la etiqueta es una marca explícita del humano, la marca es
  el join y no hay ventana.
- Métrica secundaria obligatoria: **tasa de avisos**. Un pre-filtro que avisa
  sobre más de ~30 % de los casos no reduce carga, solo la reordena.

## Lectura manual de muestra (obligatoria)

El script cuenta; no interpreta. De cada lote, saca una **muestra aleatoria
reproducible** (`--sample N --seed S`) de las sugerencias no seguidas y de las
discrepancias con el humano, y **léela a mano**. En el router real, 5 de cada
6 sugerencias no usadas resultaron fuera de target, y solo la lectura manual
lo demostró: los agregados solos hubieran dicho "el modelo acierta" cuando el
problema era a quién le llegaba la sugerencia.

## La asimetría del gate

- **Los hechos bloquean, los juicios aconsejan.** El decision model solo puede
  **relajar** un gate determinista (permitir algo que la regla endurecía),
  nunca endurecerlo ni crear hallazgos. El descarte de hallazgos nunca es
  automático: el humano confirma.
- La salida tipada **no es frontera de seguridad** (Check Point, Datadog,
  VentureBeat): si el pipeline consume texto de terceros, asume que el input
  es atacable y trata el texto del agente como data no confiable.
- El patrón de referencia es el done-gate de qkal/Canny: (1) regla
  determinista decide por defecto, (2) el juicio del modelo solo actúa en una
  banda estrecha con margen para su propio drift, (3) todo lo demás cae al
  default determinista, (4) cache de juicios por hash de contenido y replay
  determinista desde el ledger.

## Vigilancia de drift

- **Case set fijo**: un set de decisiones con etiqueta conocida se re-juzga
  periódicamente con el mismo `question_hash`; delta máximo aceptado
  pre-registrado; una regressión **falla el gate** (el patrón `judge-audit
  check` y el overnight-eval de pi-warden: 109 ciclos, drift ≤ 0.03).
  Consecuencia pre-registrada del fallo: el pipeline **revierte al default
  determinista** de inmediato (la regla endurecida vuelve a mandar) y la
  decisión de retirar o re-entrenar la toma el humano — procedimiento en
  `decision-pipeline`. No se "arregla en caliente" el modelo en producción.
- Cambio de modelo, quantization, wording o umbrales = nueva época: el hash
  cambia, los agregados no se mezclan y el case set se re-calibra si toca.
- Coste conocido antes de encender: mide tokens/latencia por decisión en
  sombra; un pre-filtro que cuesta lo que ahorra no es un pre-filtro.

## Fuentes

- `shimo4228/jev-skill-router` (protocolo completo de shadow + negativo
  publicado y su lectura).
- `qkal/Canny` (done-gate, banda anti-falso-positivo, replay determinista).
- `DevMortimer/pi-warden` (overnight-eval de estabilidad), `kunko-ai-labs/
  judge-audit` (CI gate de drift).
- Investigación del repo: `docs/research/jev-repos-candidatos.md` §7, §8, §14;
  `ideas-system1-proyecto.md` (H1, escalera §8).
