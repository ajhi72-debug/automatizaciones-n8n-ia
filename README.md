# Automatizaciones con n8n e IA autoalojada

Colección de flujos de trabajo (*workflows*) reales construidos en **n8n**, que integran múltiples fuentes de datos, inteligencia artificial **autoalojada** y notificaciones en tiempo real. Demuestran cómo automatizar procesos de punta a punta, sin costos recurrentes de APIs de IA y con control total de la infraestructura.

**Autor:** Antonio Hernández — Especialista en Automatización con n8n e IA · +30 años en sistemas
📩 ajhi72@gmail.com · 💬 Telegram [@Ajhi72](https://t.me/Ajhi72)

---

## ¿Qué demuestra este repositorio?

- Orquestación de flujos completos con **n8n**
- Integración de múltiples fuentes: **Google Sheets, APIs REST y RSS**
- Despliegue de servicios en **contenedores con Docker**
- **IA autoalojada** con Ollama (modelo Qwen2.5), sin depender de servicios de pago
- **Procesamiento de lenguaje natural**: traducción, filtrado, clasificación y resumen
- Lógica de negocio programada en **JavaScript**
- Entrega automática por **Telegram**
- Ejecución desatendida y programada (cron)

## Arquitectura general

```
Fuentes de datos                 Procesamiento            IA local                 Entrega
─────────────────                ─────────────            ────────                 ───────
Google Sheets ─┐
API financiera ─┼──►  n8n (lógica + orquestación)  ──►  Ollama + Qwen2.5   ──►   Telegram
RSS ───────────┘                                         (sobre Proxmox)        (alertas/reportes)
```

*n8n se ejecuta en un contenedor **Docker**; el modelo de IA (Ollama) corre sobre **Proxmox**.*

## Flujos incluidos

### 1. `alertas-entradas-rm.json` — Monitoreo de señales operativas
Lee una hoja de Google Sheets en horario de mercado y envía alertas inmediatas por Telegram cuando se detecta una acción requerida (entrar / ampliar posición).

### 2. `reporte-tecnico-priorizado.json` — Reporte técnico priorizado
Combina dos fuentes de datos y procesa indicadores técnicos (RSI, MACD, drawdown, señales BAT) con lógica en JavaScript, generando un reporte ordenado por prioridad que destaca primero lo más urgente.

### 3. `analizador-noticias-ia.json` — Analizador de noticias con IA
Recoge titulares financieros vía RSS y los procesa con un LLM autoalojado que traduce del inglés al español, filtra solo lo relevante y clasifica cada noticia como alcista o bajista.

### 4. `briefing-mercado-ia.json` — Briefing de mercado con IA
Consulta precios mediante una API financiera, normaliza tickers de distintas bolsas y produce un resumen ejecutivo (oportunidades, alertas y recomendación) generado con IA local.

## Stack tecnológico

`n8n` · `Docker` · `Ollama (Qwen2.5)` · `Proxmox` · `JavaScript` · `REST API` · `RSS` · `Google Sheets API` · `Telegram Bot API`

## Cómo usar

1. Importa el archivo `.json` en tu instancia de n8n (**Workflows → Import from File**).
2. Reemplaza los *placeholders* por tus propios datos:
   - `YOUR_TWELVEDATA_API_KEY` → tu API key de Twelve Data
   - `YOUR_TELEGRAM_CHAT_ID` → tu chat ID de Telegram
   - `YOUR_GOOGLE_SHEET_ID` → el ID de tu hoja de Google
   - `OLLAMA_HOST` → la dirección de tu servidor Ollama (ej. `192.168.x.x`)
3. Configura las credenciales (Google, Telegram) en n8n.

> **Nota:** estos flujos se comparten con fines de portafolio. No contienen claves ni datos privados: todos los valores sensibles fueron reemplazados por *placeholders*.

## Contacto

¿Necesitas automatizar un proceso en tu negocio o integrar tus herramientas con IA? Escríbeme.

- 💬 Telegram: [@Ajhi72](https://t.me/Ajhi72)
- 📩 Email: ajhi72@gmail.com
