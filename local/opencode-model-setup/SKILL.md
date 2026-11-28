---
name: opencode-model-setup
description: "Configurar, alinear y diagnosticar el enrutamiento de modelos en T3 Code vía el provider opencode (y los bridges ACP): models disponibles, default/fallback, hiddenModels, orden de reglas y verificación por sonda. Usar al agregar un modelo nuevo vía opencode, al alinear la config de providers entre dos máquinas (Tardis/Gallifrey), cuando un provider no aparece en el selector o el cambio de modelo falla, o al definir la cadena default/fallback de una máquina."
---

# Enrutamiento de modelos con opencode en T3 Code

Destilado de la sesión que replicó el routing de Gallifrey a Tardis
([Replicate Proxy Routing to Tardis](t3-thread://v2/1b856048-52cc-4910-9a53-efe841c47f2d/86c47f45-cca0-4ecb-aca8-6bf62b30d569),
16-nov, con su subagente de dump) y del runbook posterior
(`/home/alan/sys-ledger/docs/zcode-acp-multi-instancia/README.md`, 10 causas
raíz verificadas el 19-nov). Aplica a cualquier máquina del tailnet.

## Qué es "opencode" en esta configuración

- El provider `opencode` de T3 (driver `opencode`) sirve modelos expuestos como
  `opencode/<id>` y `opencode-go/<id>` (p. ej. `opencode/deepseek-v4.1-flash-free`,
  `opencode-go/deepseek-v4.1-flash`). El prefijo `-go` distingue el gateway pago
  del `-free`.
- El default/fallback por máquina vive en `~/.t3/userdata/settings.json`:
  `defaultModelSelection` (instanceId + model), `fallbackModelSelection`,
  `favorites` y `providerModelPreferences.<instance>.hiddenModels`.
- Config adicional de opencode en disco: `~/.config/opencode/` (AGENTS.md y
  credenciales de servicio). El estado de los servidores que T3 levanta vive en
  `~/.t3/userdata/opencode-servers/`.
- Patrón validado de resiliencia: **default en el plan pago (zcode), fallback
  en opencode free** (`opencode/deepseek-v4.1-flash-free`). El día que el plan
  builtin murió con `1005 exceed quota limit`, todas las sesiones siguieron
  vivas por la ruta opencode. Sin fallback configurado, la muerte del default
  es una máquina inutilizable.

## Receta: agregar/verificar un modelo vía opencode

1. **Lista los modelos reales del provider** con `orchestrator_capabilities`
   (local y, si aplica, `{environmentId}` de la otra máquina). Lo que el
   selector muestra puede diferir del catálogo: los `hiddenModels` ocultan
   entradas nuevas. Revisar `providerModelPreferences` si un modelo "no
   aparece" — en Tardis hubo entradas `new-provider\opencode-go/*` ocultas que
   había que des-ocultar a mano.
2. **Elige el id exacto** (pago vs free: no son intercambiables en cuota ni en
   calidad; los catálogos cachean snapshots distintos por máquina — un diff de
   modelos de catálogo de proxy es cosmético, no de config).
3. **Fija default y fallback** en `settings.json` de la máquina (o desde la UI)
   y replica en la otra si el objetivo es paridad.
4. **Sonda end-to-end por T3, no solo por el binario**: un delegate mínimo que
   devuelva una línea ("OK") desde cada máquina. El estándar de la sesión fue
   un smoke por provider (`GROK-T3-OK`) en ambas máquinas. Que el CLI funcione
   fuera de T3 no implica que T3 lo exponga bien.
5. **Paridad entre máquinas**: diff exacto de sets de modelos por provider
   (los dos `orchestrator_capabilities` en paralelo), no a ojo. Registrar las
   diferencias intencionales (accounts distintos → catálogos distintos).

## Fallas conocidas y sus causas (verificadas)

- **El cambio de modelo falla con un provider reescrito a `account:...`**: el
  servidor ACP de ZCode anuncia el default del modelo desde la **primera regla
  habilitada**. Si la primera regla no es el modelo que la cuenta puede usar,
  T3 fuerza un switch que el bridge reescribe a un provider sin configurar.
  Fix: ordenar las reglas para que la primera habilitada sea el modelo bueno.
- **`provider_not_configured` / 401 con el IDE funcionando**: el almacén de
  credenciales del bridge ACP solo lee `enc:v2:os` (llavero) o texto claro,
  **no `enc:v2:env`**; el IDE de escritorio sí lee `env`. El síntoma clásico es
  "el IDE funciona y el ACP da 401". Fix y checklist completos: runbook
  `docs/zcode-acp-multi-instancia/README.md` (`store-to-os.js`, árbol canónico
  sin `ZCODE_HOME`, `setting.json` con el plan real, `config.json` solo con el
  proveedor que la cuenta puede usar).
- **El bridge inyecta la apiKey del PRIMER proveedor habilitado** de
  `config.json`: el orden de ese archivo también decide el entitlement, no solo
  la UI.
- **Tokens caducados**: se refrescan solo con el desktop/T3 corriendo en la
  máquina del árbol. Un 401 repentino en algo que funcionaba = re-login del
  desktop y re-test.
- **`end_turn` sin bloque `usage`** = fallo silencioso del turno; leer el jsonl
  del backend (`$HOME/.zcode/cli/log/zcode-<fecha>.jsonl`) y buscar
  `turn.failed` para el `providerId`/`statusCode` reales.
- **Cuota del plan agotada (`1005 exceed quota limit`)**: sesiones concurrentes
  sobre el mismo plan la agotan; la auth queda inválida unos minutos. No es
  config rota: esperar, y tener el fallback de opencode configurado (ver
  arriba).

## Orden de diagnóstico (cuando algo no funciona)

1. ¿El modelo aparece en `orchestrator_capabilities`? No → hiddenModels o
   catálogo viejo.
2. ¿La sonda end-to-end por T3 responde con `usage`? No → auth del provider
   (checklist del runbook), no del IDE.
3. ¿El switch de modelo falla pero el default funciona? → orden de reglas.
4. ¿Falló todo a la vez en una máquina y la otra no? → cuota/plan compartido o
   tokens caducados; revisar el panel del proveedor antes de tocar config.
5. Último recurso de paridad: copiar los archivos de config de un árbol que
   funciona (`v2/config.json`, `v2/provider_config.json`), nunca editar a
   ciegas.
