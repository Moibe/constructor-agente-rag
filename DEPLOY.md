# Deploy: copia en el droplet de DigitalOcean

Además de CSI (`172.10.30.15`, que se despliega desde `webhook-central`), el
mismo código corre en el droplet `gradioFish` (`165.22.53.200`):

| Dominio | Qué sirve |
|---|---|
| `https://agentes.moibe.me` | panel (`buzzword-agentes-ui`) |
| `https://asistentes.moibe.me` | widgets embebibles (`host-asistentes`) |

Es **un solo ambiente** y sale de la rama `main` de los tres repos. Es
**independiente de webhook-central**: cada repo trae
`.github/workflows/deploy-droplet.yml`, que corre en cada push a `main` y se
puede relanzar a mano desde *Actions → Run workflow*. Al promover a `main` para
CSI, el droplet se actualiza solo. CSI no se entera de nada: su prod sigue
esperando el cohete.

Datos, usuarios y llaves son **propios del droplet**: nada se comparte con CSI.

## Cómo está armado

```
nginx (agentes.moibe.me)     → /var/www/agentes.moibe.me     (dist/ del panel)
nginx (asistentes.moibe.me)  → /var/www/asistentes.moibe.me  (dist/ de los widgets)
ambos: /api/*                → 127.0.0.1:8077 (este API, pm2 "constructor-agente-rag")
```

- **Un solo proceso en pm2**: el API. Los fronts no corren `vite preview`:
  nginx sirve sus estáticos y hace lo que en CSI hace el proxy de Vite
  (`/api/*` → API sin el prefijo; fallback de `/embed/*` en los widgets).
- Los fronts se **compilan en el runner de GitHub** y sólo viaja el `dist/`
  por rsync. Compilar en el droplet le costaría RAM que no le sobra.
- El panel se compila con `VITE_HOST_ASISTENTES_URL=https://asistentes.moibe.me`
  para que sus links a los widgets apunten a ese dominio y no a `:4176`.
- Los bloques de nginx viven en el repo `nx-routes` (un archivo por dominio,
  ya con las líneas SSL de certbot).
- Secrets de los tres repos: `SSH_PRIVATE_KEY`, `SSH_HOST`, `SSH_USER`.

## Qué hace el workflow de este repo

En el droplet hace `git pull --ff-only` de `main` en `~/code/constructor-agente-rag`
y `pip install -r requirements.txt` en su venv. Después reinicia el proceso de
pm2 (o lo crea) y espera a que `/health` responda. Si no responde en 2 minutos,
el deploy queda en rojo.

Dos detalles:

- **`uvicorn --env-file .env`**: `app.py` llama a `load_dotenv()` *después* de
  importar sus módulos, y varios leen variables al importarse
  (`OLLAMA_HABILITADO` en `modelos.py`, `TEXT_EMBEDDING_MODEL` en
  `herramientas.py` / `operaciones_chroma.py`, las rutas de datos). Sin
  `--env-file`, esos módulos se quedan con el default y no con lo del `.env`.
  Pasó en el primer arranque: los modelos de Ollama nacieron activos.
- **torch de CPU**: `requirements.txt` trae `torch` (por `transformers` y
  `unstructured_inference`), aunque el API no lo carga al arrancar. La rueda de
  PyPI para Linux es la de CUDA, de varios GB, así que el workflow instala antes
  la de CPU.

## El `.env` del droplet

El workflow **no lo crea ni lo toca**. Se creó una vez a mano en
`~/code/constructor-agente-rag/.env` (permisos 600) con:

- rutas de datos relativas al checkout (`agentes.db`, `logs.db`, `chroma`, …);
- `OLLAMA_HABILITADO=false`: no hay Ollama en el droplet;
- `TEXT_EMBEDDING_MODEL=text-embedding-3-small`;
- `CORS_ALLOWED_ORIGINS` con los dos dominios;
- `ADMIN_PASSWORD` y `FUENTES_CLAVE` generadas en el propio droplet.
  **`FUENTES_CLAVE` no se cambia nunca**: las credenciales de fuentes ya
  guardadas dejarían de poder leerse;
- `OPENAI_API_KEY`, que llena el dueño con su propia key (no la de CSI).

Después de editar el `.env`:

```bash
pm2 restart constructor-agente-rag --update-env
```

## Primer acceso

No hay cuenta sembrada (`SUPERADMIN_EMAIL` vacío a propósito). Se entra con la
llave de emergencia, `https://agentes.moibe.me/?admin=<ADMIN_PASSWORD>`, y desde
*Superadmin → Operadores* se crea la cuenta propia.

## Pendiente: OCR

El droplet tiene **Ubuntu 24.10, ya sin soporte**: `archive.ubuntu.com` da 404
para `oracular` y `apt` no puede instalar `tesseract-ocr`, `tesseract-ocr-spa`,
`poppler-utils` ni `libgl1` (la pide `opencv-python`).

Los PDFs con texto se leen igual: unstructured usa la estrategia `fast`
(pdfminer). Para eso necesita **`pikepdf`**, que el workflow instala aparte
porque no está en `requirements.txt`. Sin pikepdf, unstructured cree que ningún
PDF tiene texto y los manda todos a OCR. **Un PDF escaneado sí falla** al
ingerirse.

Para instalarlos hay que apuntar `/etc/apt/sources.list.d/ubuntu.sources` a
`old-releases.ubuntu.com` o actualizar el sistema operativo.

## Si se monta un dominio nuevo

Pasos de `~/.claude/project-references.md` que muerden siempre:

1. Registro DNS A.
2. Archivo en `nx-routes` y push.
3. Symlink a mano en `/etc/nginx/sites-enabled`, luego
   `nginx -t && systemctl reload nginx`.
4. Recién entonces `certbot --nginx -d <dominio>`, uno por dominio.
5. Copiar el archivo que certbot editó de vuelta a `nx-routes`, para que el
   checkout del droplet no quede sucio.
