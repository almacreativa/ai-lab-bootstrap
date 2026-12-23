# Orquestación de agentes — guía operativa

**Actualizado:** 2026-12-23 (Horizonte 1)

El laboratorio delega tareas a agentes de IA (Claude Code, OpenCode, Gemini CLI)
que corren en sesiones tmux. Dos servicios ortogonales cubren la comunicación y
la detección: **comunicarse con el agente → detectar cuándo terminó o falló**.
El control de sesiones (crear/listar/matar) se hace directo con tmux.

---

## 1. Las capas (y por qué son dos)

```
COMUNICACION   tmux-bridge-mcp (MCP stdio)     leer/escribir paneles entre agentes
DETECCION      clawhip (:25294) + dispatch     monitoreo push → Telegram
```

Cada capa es independiente: si una falla, la otra sigue operando. Si
bridge-mcp no está disponible, se usa tmux directo (`capture-pane` /
`send-keys`). Si clawhip se cae, se vuelve al polling manual.

### Jerarquía de fallback

| Operación | Preferido | Fallback 1 | Fallback 2 |
|---|---|---|---|
| Crear sesión | `tmux new-session -d` | — | — |
| Leer panel | tmux-bridge-mcp (`tmux_read`) | `tmux capture-pane` | — |
| Escribir panel | tmux-bridge-mcp (`tmux_type`) | `tmux send-keys` | — |
| Detectar estado | clawhip (push automático) | `tmux capture-pane` manual | — |
| Matar sesión | `tmux kill-session` | — | — |

---

## 2. COMUNICACIÓN — tmux-bridge-mcp

Servidor MCP (stdio, Node.js) que convierte tmux en un bus de mensajes. Cada
agente que lo tiene configurado obtiene 9 tools para comunicarse con otros
paneles tmux.

**Modo:** stdio (on-demand por sesión MCP, sin daemon)
**Anti-loop:** detecta `$TMUX_PANE` — un agente no puede escribirse a sí mismo
**Script:** `~/ai-lab/scripts/tmux-bridge-mcp.sh`

### Formato de targets

`session:window.pane` — ejemplo: `mi-agente:1.0`

- **window** usa `base-index 1` (configurado en `.tmux.conf`)
- **pane** usa `pane-base-index 0` (configurado en `.tmux.conf`)
- Una sesión nueva con un solo panel: `mi-agente:1.0`

### Tools disponibles

| Tool | Descripción |
|---|---|
| `tmux_list` | Lista sesiones y paneles tmux activos |
| `tmux_read` | Lee el output visible de un panel |
| `tmux_type` | Escribe texto en un panel (como teclado) |
| `tmux_message` | Envía mensaje con cabecera estructurada |
| `tmux_keys` | Envía teclas especiales (Enter, C-c, etc.) |
| `tmux_name` | Obtiene nombre del panel actual |
| `tmux_resolve` | Resuelve target de panel |
| `tmux_id` | Obtiene ID único de un panel |
| `tmux_doctor` | Diagnostica estado de tmux y permisos |

### Ejemplo: Hermes envía instrucción a un agente

```
1. tmux_list              → identifica paneles activos
2. tmux_read(target=X:Y.Z) → verifica que el agente está listo
3. tmux_type(target=X:Y.Z, text="Refactorizar módulo auth") → envía tarea
4. tmux_read(target=X:Y.Z) → monitorea progreso
```

### Configuración en agentes

Agregar al config MCP del agente:
- **Nombre:** `tmux-bridge`
- **Tipo:** stdio
- **Comando:** `bash`
- **Args:** `/home/<usuario>/ai-lab/scripts/tmux-bridge-mcp.sh`

---

## 3. DETECCIÓN — clawhip + dispatch

Daemon Rust que monitorea **todas** las sesiones tmux en tiempo real. Detecta
dos tipos de eventos sin polling manual:

| Detección | Mecanismo | Latencia |
|---|---|---|
| **Keywords** en output | Substring match windowed (`keyword_window_secs=5`) | ~10-15s |
| **Stale/idle** | Panel sin cambios por N minutos (`stale_minutes=15`) | 15 min |

**Puerto:** `:25294` (bind `127.0.0.1`, solo local)
**Health:** `curl http://127.0.0.1:25294/health`
**Services:** `systemctl --user status clawhip clawhip-dispatch`

### Pipeline de notificación

```
clawhip daemon (poll tmux cada 5s)
    → detección de keyword o stale
    → localfile sink: ~/ai-lab/logs/clawhip/events.jsonl
        → clawhip-dispatch.sh (tail -F + jq)
            → cooldown dedup (1h por evento+sesión)
            → telegram-notify.sh
                → Telegram
```

### Keywords monitoreados

```toml
keywords = ["Error", "error:", "FAILED", "fatal", "panic:", "command not found"]
```

Configurables en `~/.clawhip/config.toml`. El matching es case-insensitive
con filtro de negación (ignora "0 errors").

### Relación con otros sistemas de monitoreo

| Sistema | Tipo | Latencia | Qué cubre |
|---|---|---|---|
| **clawhip** | Push (daemon) | ~15s | Keywords y stale en sesiones tmux |
| **session-watchdog DAG** | Poll (DAG periódico) | ~5 min | Bash inactivo, agente finalizado, espera permiso |
| **MoolMesh** | Archivo histórico | Posterior | Todas las sesiones para consulta y dashboards |

clawhip alerta en tiempo real; el watchdog cubre escenarios que clawhip no
detecta (espera-permiso); MoolMesh documenta todo para análisis posterior.

---

## 4. Ciclo completo: delegar una tarea a un agente

```
                    ┌─────────────┐
                    │   Hermes    │
                    │ (director)  │
                    └──────┬──────┘
                           │
              ┌────────────┼─────────────┐
              ▼            ▼             ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │  tmux    │ │ COMUNIC. │ │ DETECCION│
        │ sesiones │ │ bridge   │ │ clawhip  │
        │          │ │ MCP      │ │ :25294   │
        └────┬─────┘ └────┬─────┘ └────┬─────┘
             │            │             │
             └────────────┼─────────────┘
                          │
                    ┌─────▼─────┐
                    │ Telegram  │
                    │ (usuario) │
                    └───────────┘
```

### Pasos concretos

1. **Crear sesión** (tmux):
   ```bash
   tmux new-session -d -s tarea-42 -c /proyecto
   ```

2. **Lanzar agente** (tmux):
   ```bash
   tmux send-keys -t tarea-42:1.0 'claude' Enter
   # Esperar trust dialog
   sleep 4
   tmux send-keys -t tarea-42:1.0 Enter
   ```

3. **Enviar tarea** (COMUNICACIÓN):
   ```bash
   # Via MCP (preferido):
   tmux_type(target="tarea-42:1.0", text="Refactorizar auth a JWT")
   # Via tmux directo (fallback):
   tmux send-keys -t tarea-42:1.0 "Refactorizar auth a JWT" Enter
   ```

4. **Detección automática** (DETECCIÓN):
   clawhip monitorea la sesión. Cuando el agente termina o falla:
   - Evento → events.jsonl → dispatch → Telegram
   - El usuario (o Hermes vía Telegram) decide qué hacer

5. **Limpiar sesión** (tmux):
   ```bash
   tmux kill-session -t tarea-42
   ```

---

## 5. Configuración

### Config de clawhip (`~/.clawhip/config.toml`)

```toml
[daemon]
bind_host = "127.0.0.1"
port = 25294

[monitors]
poll_interval_secs = 5

[[monitors.tmux.sessions]]
session = "*"
keywords = ["Error", "error:", "FAILED", "fatal", "panic:", "command not found"]
keyword_window_secs = 5
stale_minutes = 15
format = "alert"

[[routes]]
event = "*"
sink = "localfile"
local_path = "/home/<usuario>/ai-lab/logs/clawhip/events.jsonl"
format = "alert"
```

### Config de tmux (formato de targets)

```bash
# En .tmux.conf:
set -g base-index 1          # ventanas empiezan en 1
setw -g pane-base-index 0    # paneles empiezan en 0
```

---

## 6. Troubleshooting

### clawhip no detecta keywords

1. Verificar `keyword_window_secs` — valores altos (>10) agregan latencia
2. Verificar que el daemon está corriendo: `curl http://127.0.0.1:25294/health`
3. Verificar eventos: `tail -f ~/ai-lab/logs/clawhip/events.jsonl`

### dispatch no envía a Telegram

```bash
systemctl --user status clawhip-dispatch
# Verificar cooldown (no repite misma alerta en 1h):
cat ~/ai-lab/logs/clawhip/dispatch-cooldown.json
```

### Targets incorrectos ("can't find pane")

- Asegurarse de usar formato `session:window.pane`
- Ventana 1 (no 0) por `base-index 1`
- Panel 0 (no 1) por `pane-base-index 0`
- Verificar con: `tmux list-panes -t session:window`

---

## 7. Evolución planificada (Horizonte 2)

| Mejora | Descripción | Estado |
|---|---|---|
| Loop cerrado Dagu | dispatch.sh → `dagu start <dag>` para continuación automática | Diseñado, no implementado |
| Webhook Hermes | Si Hermes 0.19+ soporta webhook: clawhip → Hermes directo | Pendiente upstream |
| Reemplazo session-watchdog | Si clawhip es confiable tras N días, simplificar el DAG | En evaluación |
| Sink HTTP en clawhip | Eliminaría la necesidad de dispatch.sh como intermediario | Pendiente upstream |

---

*Documento operativo del bootstrap. Referencia técnica detallada en
`~/.hermes/skills/.../tmux-agent-communication.md`.*
