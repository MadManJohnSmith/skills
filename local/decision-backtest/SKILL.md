---
name: decision-backtest
description: "Protocolo de evaluación pre-registrada y criterio de adopción para un decision model o capa de decisión. Usar antes de integrar un pre-filtro, clasificador o umbral nuevo, al comparar modelos candidatos sobre un dominio propio, o al recalibrar umbrales con marcas humanas nuevas."
---

# Backtest de un decision model

Un backtest que no se pre-registra es una demostración retrospectiva: los
umbrales, el split y el criterio de éxito se congelan **antes** de la primera
llamada. La evidencia externa es consistente: la calibración de fábrica no se
transfiere a tu dominio (Jev: ECE 0.011 en claim verification contra 0.108 en
LegalBench, el peor de 12 sistemas en el eval de Vals AI), y un ECE global
puede esconder una familia mala.

Complementa a `decision-questions` (cómo preguntar) y `decision-shadow` (cómo
instrumentar en vivo). Adaptado de la investigación del repo
(`/home/alan/Documents/CATIA/docs/research/ideas-system1-proyecto.md` §9,
`.../jev-skill-referencias.md`, `.../jev-repos-candidatos.md`).

## Pre-registro (si falta, no se empieza)

Congela y commitea antes de correr:

- **Dataset**: qué decisiones entran, con qué filtros, de qué fuentes.
- **Etiqueta**: la marca humana (`confirmado-ruido/real`) o el desenlace real.
  **Nunca la clasificación de otro modelo**: entrenar o evaluar contra la
  salida de un LLM es razonamiento circular (#22/#23).
- **Split**: el umbral se elige en una mitad y se valida en la otra. Reporta
  el error held-out con su bound (Clopper-Pearson sobre datos held-out es el
  molde de judge-audit).
- **Métricas y umbral de adopción** (ver abajo). Cambiarlos después invalida
  la corrida: nueva corrida, nuevo registro.

## Qué registrar por decisión

- **`p` y `confidence` por separado** (son señales distintas; nunca las
  sumes).
- **Modelo RESUELTO**, no el alias pedido (`jev-latest` apuntó a 1.13 y luego
  a 1.14 sin aviso; un alias resolvió a un snapshot fechado vía OpenRouter).
  Misma quantization para backtest y producción; si cambia, recalibrar.
- **`question_hash`**: hash del wording de las preguntas **más los umbrales**.
  Las filas escritas tras cambiar cualquiera de los dos no se mezclan con las
  viejas.
- Coste y latencia por decisión: sin esto el backtest no puede responder
  "¿vale lo que cuesta?". En rutas $0 (free hosted vs local) tokens y dinero
  dejan de discriminar: registra también **wall-time, RAM pico y ocupación de
  máquina** (Laya en Tardis: ~1.2 s por 4 preguntas, pico 2.8 GB — ese es su
  coste real). El coste de una ruta gratuita no es cero; es invisible.

## Métricas

- **Accuracy Y ECE POR FAMILIA** (familia = prefijo del criterio, p. ej.
  `LF-1-FE`, `LF-6-UMLAUT`), nunca solo global. El pilot BBH de jev-skill:
  banda alta con p media 0.98 y accuracy 0.89, y una familia al 70 % bajo el
  mismo cutoff que las demás al 100 %. El ECE global ocultó ambas cosas.
- Matriz de confusión a umbral 0.5 como referencia, más los umbrales
  pre-registrados.
- **Dos baselines obligatorios**: azar 0.5 y la regla de frecuencia del
  historial. Un modelo que no gana a la frecuencia no aporta nada, por caro y
  rápido que sea.
- Para comparar **modelos** (A2): mismos ítems, fallos retenidos, coste y
  latencia por (familia × modelo), **sin ranking agregado**; incluye al menos
  un modelo abierto pequeño además del candidato. La regla del panel de
  jev-skill: "usa datos held-out de TU carga antes de elegir modelo" — las
  estrellas, likes y benchmarks agregados no deciden.

## Criterio de adopción (plantilla, se pre-registra por proyecto)

Puntos de partida del experimento §9 de ideas (ajusta por proyecto antes de
congelar):

- Adoptar como **orden/aviso** si accuracy ≥ 0.9 en la familia más frecuente
  con n ≥ 10 marcas de esa familia y ECE de familia ≤ 0.10; adoptar como
  **sugerencia de descarte** solo sobre el umbral calibrado en datos propios
  con presupuesto de error explícito (método 30/70 de Vals: automatizar solo
  la franja donde el error medido cabe en el presupuesto).
- Por debajo: **leer y NO integrar**. La señal solo autoriza pasar al nivel
  siguiente (shadow), nunca justifica el salto a producción.
- Con pocas filas (~100) y muchas features: capa estadística penalizada
  (LR-L2, familias agrupadas, sin interacciones) antes que cualquier modelo;
  las curvas por familia son señal de ranking que el humano confirma, no
  verdad calibrada.

## Candidato local disponible (Tardis, 2026-11-21)

**Laya** (`convaiinnovations/laya`, Apache-2.0) — decision model no
autoregresivo con probabilidades calibradas (RLCD), instalado y probado en
esta máquina:

- Paquete pip `laya` 0.5.1 en `~/laya/venv` (torch CPU, sin GPU, sin Ollama);
  checkpoint revisión `fd4f9db` (2026-11-19). El encoder clásico corre en el
  presupuesto de Tardis: ~1.2 s por llamada de 4 preguntas, pico 2.8 GB RAM
  (medido en CPU i5-1145G7; script y números en `~/laya/`).
- **Contrato tipado idéntico** a Jev (`choice`/`score`/`noul`): el mismo set
  de preguntas corre en ambas rutas. Es el "modelo abierto pequeño" que el
  requisito A2 pide como acompañante en toda comparación de modelos.
- Fija `revision=` y `expected_sha256=` al instanciar (doctrina "Modelo
  RESUELTO" de arriba). La revisión probada difiere del pin `1c5edc17` del
  intake del ledger — entrada a re-chequear antes de volver a citar el
  registro de septiembre.
- Los claims del vendor (gana a Jev 1.14 tras 120 ejemplos confirmados,
  pierde zero-shot) son *reported*: hipótesis para el protocolo de esta
  skill, no resultados.
- Toda salida se etiqueta como **Laya** — nunca como juicio de Jev ni "Jev
  simulado"; no es una ruta de servicio ni un fallback (`local-mode.md`).
- Su contrato de abstención (`abstain`/`prediction_set`/`unbound` →
  `needs_review`, decisión por `route`) está en `decision-questions`
  (Leer la respuesta). El harness cruzado (mismo set de preguntas por ambas
  rutas) **no existe aún**: construirlo con pre-registro es el paso anterior
  al primer backtest cruzado.

## Fuentes

- `ideas-system1-proyecto.md` §9 (experimento pre-registrado) y §7 (riesgos).
- `jev-skill`: `evals/CALIBRATION_RESULTS.md` (calibración por familia),
  panel multi-modelo (plantilla A2), pitfalls (batch, evidence freshness).
- `kunko-ai-labs/judge-audit` (safe automation rate, bound held-out, CI gate
  de drift, pinning).
- `fstandhartinger/jevbench` (pesos congelados antes de comparar rankings,
  disclosure, gap público/sealed).
