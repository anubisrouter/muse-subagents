# Muse Sub-Agents

**Sub-agentes baratos para Muse Code.** Pasa tests, revisiones y trabajo repetitivo a sub-agentes que cuestan hasta un 70% menos que hacerlo en Muse, o US$ 0 con modelos gratis.

[English](README.md) · [Português](README.pt-BR.md) · **Español** · [עברית](README.he.md) · [Русский](README.ru.md) · [Italiano](README.it.md)

```
https://api.anubisrouter.com/mcp
```

Muse sigue al mando: planifica, decide e integra. Los sub-agentes hacen el trabajo repetitivo, hasta 10 a la vez. Funcionan en [Anubis Router](https://anubisrouter.com/es) y se conectan a Muse por MCP. No hay nada que instalar: este repositorio es solo una guía.

---

## Por qué sub-agentes

- **Más barato.** Un sub-agente con Claude Sonnet 5.5 cuesta US$ 0,0225 por llamada; al precio oficial, US$ 0,075.
- **En paralelo.** Un pedido de Muse se convierte en hasta 10 tareas a la vez.
- **Tus límites de Muse rinden más.** El modelo principal solo hace el trabajo que lo necesita.
- **Un segundo cerebro.** Otro modelo revisa el código de Muse o da una segunda opinión cuando se atasca.
- **Gratis cuando quieras.** 45 modelos cuestan US$ 0 por llamada.

---

## Empieza ya

1. Crea una cuenta gratis en [anubisrouter.com/es/signup](https://anubisrouter.com/es/signup) y copia tu clave de API (`anubis_...`).
2. Pega el bloque de abajo en Muse Code.
3. Pega tu clave cuando Muse la pida.

### Pega esto en Muse

```text
Configura los sub-agentes de Anubis en este proyecto por MCP.

- URL: https://api.anubisrouter.com/mcp
- Transporte: streamable HTTP
- Cabecera: Authorization: Bearer <mi clave de API de Anubis>  (pídeme la clave, no la inventes)
- Agrégalo en ~/.config/muse/settings.json, dentro de "mcp_servers", con el nombre "anubis" y mode "optional".

Después de conectar, llama a list_models y get_balance para confirmar que funciona.

A partir de ahora, trabaja como líder y usa los sub-agentes:
- Pasa el trabajo autocontenido (tests, código repetitivo, documentación, traducciones, refactorizaciones pequeñas)
  con delegate_task, o delegate_batch para hasta 10 tareas independientes en paralelo.
  Envía todo el código y contexto que el sub-agente necesita: solo ve lo que le mandas.
- Nivel "fast" para tareas simples, "standard" por defecto, "max" solo para los problemas más difíciles.
- Ejecuta review_code en mis diffs antes del commit. Usa ask_model cuando nos atasquemos en un bug.
- Para trabajo de bajo riesgo, usa sub-agentes gratis (list_models con "free").
- Revisa cada resultado de un sub-agente antes de aplicarlo. Muestra el gasto con get_usage cuando te lo pida.
```

### O configúralo a mano

```json
// ~/.config/muse/settings.json
{
  "mcp_servers": {
    "anubis": {
      "transport": "streamable_http",
      "url": "https://api.anubisrouter.com/mcp",
      "headers": { "Authorization": "Bearer ${ANUBIS_API_KEY}" },
      "mode": "optional"
    }
  }
}
```

El mismo servidor funciona en Claude Code, Cursor y cualquier otro cliente MCP.

---

## Qué hacen tus sub-agentes

| Herramienta | Qué hace el sub-agente |
|---|---|
| `delegate_task` | Toma una tarea autocontenida y devuelve el resultado. Acepta imágenes. |
| `delegate_batch` | Hasta 10 sub-agentes en tareas independientes (4 en paralelo). |
| `review_code` | Revisa un diff y lista los problemas, del más grave al menos grave. Acepta capturas. |
| `ask_model` | Da una segunda opinión sobre un bug o una decisión. Acepta imágenes. |
| `compare_models` | De 2 a 4 modelos responden la misma pregunta, lado a lado. |
| `list_models` | Lista los niveles y todos los modelos que tu clave puede usar, con precio. |
| `get_usage` | Muestra cuánto gastaron los sub-agentes hoy y en los últimos 7 días. |
| `get_balance` | Muestra tu saldo. |

`delegate_task` y `ask_model` devuelven un `thread_id`, y Muse puede seguir hablando con el mismo sub-agente hasta 1 hora.

---

## Elige el sub-agente

| Nivel | Modelo por defecto | Por llamada | Oficial | Ahorro |
|---|---|---|---|---|
| `fast` | DeepSeek V4 Flash | US$ 0,00058 | US$ 0,001 | 42% |
| `standard` | Claude Sonnet 5.5 | US$ 0,0225 | US$ 0,075 | 70% |
| `max` | Claude Opus 5.5 | US$ 0,045 | US$ 0,15 | 70% |

En lugar de un nivel, Muse puede pasar el ID de cualquier modelo de un catálogo de más de 160. Si el modelo por defecto de un nivel se cae, Anubis pasa solo al siguiente. Las llamadas que fallan no se cobran.

### Cuánto cuesta en la práctica

| Trabajo | Nivel | Aprox. |
|---|---|---|
| Tests unitarios para 10 archivos con `delegate_batch` | `fast` | menos de 1 centavo de dólar |
| Revisión de un pull request antes del commit | `standard` | 2 centavos de dólar |
| Segunda opinión del modelo más fuerte en un bug difícil | `max` | 5 centavos de dólar |
| Un día completo de trabajo delegado | mixto | US$ 0,50 |

---

## Sub-agentes gratis (US$ 0)

45 modelos cuestan **US$ 0 por llamada**. Sirven para borradores, documentación, tests simples, traducciones y resúmenes. Muse los encuentra con `list_models` y `"free"`, o tú indicas uno:

| ID del modelo | Bueno para |
|---|---|
| `qwen/qwen3-coder-plus` | Escribir y refactorizar código |
| `qwen/qwen3.8-max-preview` | Razonamiento general |
| `qwen/qwen3.6-plus` | Tareas del día a día |
| `nvidia/nemotron-3-ultra-550b-a55b` | Razonamiento largo y difícil |
| `nvidia/nemotron-3.5-super-vl` | Tareas con imágenes |
| `google/gemma-4-31b-it` | Respuestas generales rápidas |
| `cohere/north-mini-code` | Tareas pequeñas de código |
| `cohere/command-a-reasoning` | Análisis y planificación |

```text
Usa delegate_batch con el modelo "qwen/qwen3-coder-plus" para documentar estos 6 archivos.
```

Los modelos gratis no cuestan nada, pero la cuenta necesita saldo positivo para hacer llamadas; una recarga pequeña dura mucho. La lista actual está en [anubisrouter.com/es/models](https://anubisrouter.com/es/models).

---

## Sub-agentes sin rechazos

Para investigación de seguridad, red teaming y otros trabajos en los que los modelos comunes se niegan, usa un modelo abliterated, con los rechazos eliminados. Recomendado: `deepseek/deepseek-v4.1-flash-1017-abliterated`, a US$ 0,20 / US$ 0,80 por 1M de tokens (oficial: US$ 0,30 / US$ 1,20). Pásalo como `model` en cualquier herramienta.

---

## El gasto bajo control

- **Crédito prepago.** No hay suscripción. Solo gastas lo que recargas.
- **Límite de gasto por clave.** Crea una clave solo para Muse y ponle un tope.
- **Aviso de saldo bajo.** Las herramientas avisan a Muse cuando el crédito se está acabando.
- **`get_usage`.** Mira el gasto por herramienta y por nivel en cualquier momento.
- **Las llamadas que fallan son gratis.**

---

## Pedidos para probar

```text
Divide la migración de estos 8 componentes en tareas independientes y dáselas a
sub-agentes con delegate_batch en el nivel "fast". Luego revisa e integra.
```

```text
Antes del commit, pide a un sub-agente que ejecute review_code sobre el diff actual, con foco en "seguridad".
```

```text
Estamos atascados con esta condición de carrera. Pide una segunda opinión al nivel "max"
con ask_model y compárala con tu visión.
```

```text
Usa compare_models para preguntar a 3 modelos cuál de estos dos esquemas de base de datos escala mejor.
```

```text
¿Cuánto costaron hoy los sub-agentes? Usa get_usage y get_balance.
```

---

## Preguntas frecuentes

**¿Esto reemplaza a Muse?**
No. Muse es el líder. Los sub-agentes son manos más baratas para el trabajo que no necesita el modelo principal.

**¿Los sub-agentes ven mi repositorio?**
No. Solo ven lo que Muse envía en cada llamada.

**¿Con qué clientes funciona?**
Con cualquier cliente MCP que soporte streamable HTTP: Muse Code, Claude Code, Cursor, Windsurf, VS Code y otros.

**¿Hay un archivo para agentes?**
Sí. [AGENTS.md](AGENTS.md) tiene las instrucciones escritas para el propio Muse. Envíale el enlace y sabrá qué hacer.

---

## Enlaces

[Página de Muse](https://anubisrouter.com/es/muse) · [Crear cuenta](https://anubisrouter.com/es/signup) · [Modelos y precios](https://anubisrouter.com/es/models) · [Artículos](https://anubisrouter.com/es/articles) · [X @anubisrouter](https://x.com/anubisrouter)

---

<sub>Muse y Muse Code son marcas de Meta Platforms, Inc. Anubis Router es un servicio independiente, sin vínculo con Meta ni respaldo de Meta. Los precios se comprobaron en diciembre de 2026 y pueden cambiar. Los precios actuales están en anubisrouter.com/es/models.</sub>
