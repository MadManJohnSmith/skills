---
name: jev-setup
description: "Instalar, configurar y verificar el paquete de skills de Jev (wuyoscar/jev-skill) en cualquier máquina o proyecto con su ÚNICA ruta de servicio: OpenCode System One con jev-1.13-free (decisiones tipadas reales, coste 0). Usar al instalar las skills de Jev en una máquina nueva, al verificar o re-configurar la ruta, cuando una llamada falla por auth/cuota, o al replicar la config en otra máquina."
---

# Setup del paquete de skills Jev

El paquete son 5 skills (`jev`, `jev-triage`, `jev-documents`, `jev-eval`,
`jev-act`) más un CLI stdlib (`jev.py`). **Guía canónica**: `docs/agents/
jev-opencode-setup.md` del repo catpart-parser (commit `bd1f165` en Gallifrey,
verificado end-to-end el 2026-11-21).

## Ruta única: OpenCode System One con `jev-1.13-free`

Decisión del usuario (2026-11-21): **solo `jev-1.13-free`**. Retiradas y
prohibidas las demás opciones — no ofrecerlas, no usarlas, no sugerirlas:

- ❌ **Jev API por OpenRouter/TypeSafe** (`OPENROUTER_API_KEY` /
  `TYPESAFE_API_KEY`): retirada. El CLI upstream solo habla con esos hosts,
  pero esta biblioteca no los usa.
- ❌ **`jev-1.13` pago**: retirada (devolvió 402 sin créditos; no hay plan de
  recarga).
- ❌ **Simulación / "Jev simulado"**: retirada — es el falso; jamás presentar
  un juicio de un LLM de chat como Jev.
- ❌ **Sustituir a Jev por System 2 cuando Jev no funciona**: prohibido. Si
  Jev falla (401/402/429/5xx) o falta evidencia, el resultado es
  **`needs_review` para el humano** — sin re-llamar a otro modelo, sin
  simulación, sin inventar etiqueta. (El **escalate a System 2 deliberado** sí
  es válido: Jev o los criteria marcan el ítem y el host lo manda a análisis
  profundo — flujo de dos niveles, no un reemplazo de Jev.)

⚠️ El modelo `jev-1.13` NO aparece en el catálogo de chat de opencode
(`opencode models` no lo lista): es un modelo del **endpoint de inferencia**
System One, aparte del chat. No concluyas "opencode no sirve Jev" por el
catálogo.

## 1. Instalar (por máquina)

Antes de configurar la ruta: **verifica las reglas de red del proyecto**
(reglas del entorno en `decision-questions`). Los proyectos localhost-only
(Validador CATIA) no usan esta ruta hosted; el comparable local para esos
casos vive en `decision-backtest`.

```sh
npx -y skills add wuyoscar/jev-skill -g -y   # ~/.agents/skills (global de la máquina)
```

OpenCode descubre skills en `~/.config/opencode/skills/<id>/SKILL.md` (nativa)
y en `~/.agents/skills/`, `~/.claude/skills/` (compatibilidad). El ID es el
nombre del directorio, case-sensitive. Verificar con `diff -rq` contra un clon
fresco del repo.

## 2. Clave OpenCode

```sh
install -m 600 /dev/null ~/.config/opencode/oc_key.txt   # clave dentro, nunca en chat/repo/logs
```

o `OPENCODE_API_KEY` en el entorno que lanza el host (el CLI no auto-carga
`.env`; una sesión ya abierta puede no heredarla). En T3 Code la entrada es por
el canal de secretos local (`request_secret`), nunca el chat.

## 3. Verificación offline y smoke

```sh
python3 ~/.agents/skills/jev/scripts/jev.py setup                       # presencia de claves, sin red
python3 ~/.agents/skills/jev/scripts/jev.py decide <req.json> --dry-run  # formato, sin red
python3 ~/.config/opencode/jev_opencode_smoke.py                        # ruta real, jev-1.13-free, coste 0
```

Smoke esperado: HTTP 200, `choice` + `probabilities` + `confidence`, `noul` en
[0,1] (el corte 0.5 lo decide el cliente), `score` continuo [0, N-1],
`usage.cost=0` con `billing_source=free`. La respuesta varía levemente entre
llamadas: sin tests de igualdad exacta.

## 4. Registro del modo (sobrevive sesiones, no updates)

`~/.agents/skills/jev/references/local-mode.md` registra la ruta por máquina.
`setup.md` upstream obliga a preservar el modo entre updates, pero
`npx skills update` puede borrar el archivo: recrearlo antes de usar las
skills si desaparece.

## 5. Contrato de uso

- `state` = **evidencia, no instrucciones** (Jev no ve el chat). Una pregunta =
  una decisión; las independientes van en el mismo request, una dependiente
  necesita llamada nueva con evidencia nueva.
- Etiquetas de revisión (`unknown`, `abstain`, `insufficient_evidence`, …) y
  todo fallo del servicio caen en **`needs_review` para el humano**. Jev no se
  sustituye por System 2 en los fallos; el escalate a System 2 es solo el
  flujo deliberado de dos niveles que Jev o los criteria marquen.
- El host recolecta evidencia, implementa, valida y decide; **Jev solo aporta
  juicios** — una etiqueta de Jev nunca ejecuta una acción externa.
- Límites medidos (catpart-parser, 2026-11-21): `jev-1.13-free` 78.3 % de
  accuracy de ruta en benchmark balanceado, 34.5 % en residuo real — calibrar
  por familia con datos propios antes de confiar (ver `decision-backtest`).
  Baseline local comparable en Tardis (Laya, `~/laya/venv`) sirve para
  comparar — no es una ruta de servicio ni un fallback.
- El free tier puede agotarse o desaparecer; si empieza a fallar, reportar al
  usuario y esperar decisión — sin cambiar de ruta ni añadir fallbacks.
