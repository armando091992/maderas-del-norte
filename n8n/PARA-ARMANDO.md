# Subir el flujo `camara-deposito` a Render

Flujo: `n8n/flujos/camara-deposito.json` (no tiene claves ni credenciales adentro).

```
Webhook /camara-deposito → Preparar (valida la imagen) ─┬─ Gemini (analiza la foto) → Validar ─┬─ Responder a la web {nivel, porcentaje, detalle, alerta}
                                                        │                                     └─ IA respondió? → Supabase alerta (sincronizar_alertas) → Alerta nueva? → Telegram al dueño
                                                        └─ error → Responder 400
```

## Pasos

1. En el n8n de Render: **Workflows → Import from File** → `camara-deposito.json`.
2. Crear 3 credenciales y elegirlas en cada nodo:
   | Nodo | Tipo de credencial | Qué cargar |
   |---|---|---|
   | Gemini | Google Gemini (PaLM) API | API key de Google AI Studio |
   | Supabase alerta | **Custom Auth** | `{"body":{"p_clave":"<clave del sensor>"}}` (la misma de la tabla `secretos`) |
   | Telegram al dueño | Telegram API | token del bot de @BotFather |
3. En el nodo **Telegram al dueño**, reemplazar `CHAT_ID_DEL_DUENO` por el chat_id del dueño. El bot tiene que recibir un mensaje del dueño antes de poder escribirle.
4. En el nodo **Webhook → Options → Allowed Origins**: cambiar `*` por el dominio de Vercel.
5. Activar el flujo. Queda en `https://n8n-service-xbo6.onrender.com/webhook/camara-deposito`; esa URL va en `N8N_CAMERA_WEBHOOK` de `config.js`.

## Cómo se comporta

- Si la cámara ve el depósito vacío, abre la alerta `camara:CAM-01` (nivel `critico`). Con cualquier otra lectura la resuelve.
- Telegram se manda solo cuando la alerta es **nueva**: no repite el mensaje en cada lectura mientras siga vacío.
- Si Gemini falla, responde `medio` (con `ia_ok: false`) y **no toca la base**.

## Para revisar

- Con la clave publishable, `materiales` y `alertas` se leen vacías (¿cambió la RLS?). El panel "Madera en depósito" lee con esa clave, así que sin sesión no va a mostrar las alertas.
- La capa gratis de Gemini tiene un límite diario. La web manda una imagen cada 10 min (o al tocar «Analizar ahora» o cambiar la escena), así que alcanza de sobra.
