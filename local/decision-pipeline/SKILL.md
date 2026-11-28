---
name: decision-pipeline
description: "Ciclo de vida completo de un decision model en esta biblioteca: triaje de entrada, secuencia de skills (ruta → preguntas → backtest → sombra → marcas → recalibración), recolección de marcas humanas con presupuesto de revisión, épocas para modelos adaptativos y retirada de un modelo en producción. Usar al convertir una heurística o paso de LLM en decision model, al cerrar el ciclo needs_review → marca → recalibración, cuando un gate de drift falla repetidamente, o antes de usar un modelo adaptativo (Laya Learner)."
---

# Ciclo de vida de un decision model

Las skills de la familia se llaman entre sí; esta es su secuencia y el dueño
de los eslabones que ninguna otra cubre. El contrato que no cambia en ninguna
etapa: **el modelo da la señal, tu código decide** (`decision-questions`).

## La escalera (en orden; no se salta peldaños)

1. **¿Hace falta un modelo?** Triaje de entrada: si una regla determinista o
   el baseline de frecuencia del historial ya resuelve el caso, no construyas
   la escalera. Los dos baselines obligatorios del backtest son también el
   argumento para no empezar (evidencia N02 del ledger de jev-skill: un
   bigram Naive Bayes superó al modelo directo 94.9 % vs 40.0 %).
2. **Ruta de servicio** — `jev-setup`: la única ruta es `jev-1.13-free`;
   verifica primero las reglas de red del proyecto. Un modelo local
   comparable (Laya) **no es una ruta**: entra como candidato del backtest y
   acompañante del requisito A2.
3. **Diseño** — `decision-questions`: preguntas atómicas, caso nulo aparte,
   dependientes en llamada nueva con evidencia nueva.
4. **Gate offline** — `decision-backtest`: pre-registro congelado; sin
   registro no se corre. Nada entra en sombra sin haber pasado por aquí.
5. **Sombra** — `decision-shadow`: corre, logea y sugiere, pero no cambia
   nada; el join contra la realidad y la lectura manual de muestra son
   obligatorios.
6. **Marcas → recalibración** (sección siguiente).
7. **Adopción** — solo el criterio pre-registrado del backtest autoriza
   integrar, y solo como aviso/orden, nunca como ejecución.

## El loop de marcas (eslabón dueño de esta skill)

El ciclo completo: el pipeline en producción produce `needs_review` y avisos;
este eslabón los convierte en etiquetas y las devuelve al backtest.

- **Cola de revisión con presupuesto.** Entra en revisión lo que el modelo
  abstiene (Laya: `abstain`/`prediction_set` con >1 opción/`unbound`; Jev:
  etiquetas de revisión) más la franja bajo el umbral calibrado. La tasa de
  revisión es un presupuesto declarado: por encima de ~30 % no reduce carga,
  solo la reordena (regla de `decision-shadow`) — recalibra el umbral en vez
  de dejar crecer la cola.
- **Quién y cuándo.** El humano del proyecto marca en su turno, sobre una
  **muestra reproducible** (no ad hoc). La marca es la etiqueta
  (`confirmado-ruido/real`, definiciones en `decision-backtest`); la salida
  de otro modelo nunca es etiqueta.
- **Flujo de vuelta.** Las marcas se unen al log por la clave natural del
  pipeline (join de `decision-shadow`) y abren una **corrida nueva** de
  backtest para recalibrar — no se mezclan con las filas de la época
  anterior (`question_hash`): nueva corrida, nuevo registro.

## Modelos adaptativos (Laya Learner)

Un modelo que aprende de cada confirmación rompe la asunción de modelo
congelado que toda la familia asume. Reglas:

- Cada `fit`/`calibrate` produce un modelo nuevo: **nueva época**
  (`model_hash` nuevo; los agregados de la época anterior no se mezclan).
- Tras cada fit, re-corre el **case set fijo** de drift antes de seguir
  produciendo avisos; si la regresión supera el delta pre-registrado, el fit
  no entra.
- La ganancia esperada se justifica en el pre-registro (los números del
  vendor: 84.7 % día uno → 96 % con 120 confirmados — *reported*, verifica
  en tu dominio) contra el coste de re-recalibrar por época. Sin ese
  registro, el Learner queda para experimento, no para producción.

## Retirada (decommission)

- **Gatillo**: el gate de drift falla una vez → revertir al default
  determinista y revisar (regla de `decision-shadow`). Falla repetidamente,
  o el modelo pierde su valor con datos vivos → retirada.
- La retirada **la decide el humano**; el pipeline vuelve al estado anterior
  con la regla determinista mandando, se archiva el log de la época y se
  registra el negativo (el precedente es shimo4228/jev-skill-router:
  retirado tras su semana en sombra, con el resultado negativo publicado).
- Re-entrada: nueva escalera desde el peldaño 4, con pre-registro nuevo.

## Descubrimiento de candidatos

El material de evidencia vive en las referencias de la skill upstream `jev`
(`~/.agents/skills/jev/references/community.md` y sus intakes); el comparable
local disponible está registrado en `decision-backtest` (Laya en Tardis).
Estrellas, likes y benchmarks agregados no eligen: elige el backtest sobre
tu carga.

## Fuentes

- Las cuatro skills de la familia: `jev-setup`, `decision-questions`,
  `decision-backtest`, `decision-shadow`.
- `~/.agents/skills/jev/references/`: `community.md` (R11 comparación
  acotada, N02 feature-extraction vs directo), intakes de sept, y
  `local-mode.md` (registro de la máquina).
- `shimo4228/jev-skill-router` (retirada con negativo publicado),
  `kunko-ai-labs/judge-audit` (gate de drift, épocas).
