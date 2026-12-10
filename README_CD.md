# Laboratorio CD:

## 1. Preparar y comprobar localmente

- Conserve su versión funcional de requirements.txt. La del adjunto se conserva en UTF-8.
- requirements-render.txt agrega Gunicorn, WhiteNoise y psycopg.
- Active Python 3.12 y el entorno virtual. Configure SECRET_KEY local mediante .env. Nunca use la clave ficticia de CI en Render.

```bash
python -m pip install -r requirements-render.txt
python manage.py test --settings=core.ci_settings
```

## 2. Crear la base de laboratorio

En Neon, elija Free y cree un proyecto PostgreSQL con datos ficticios. Seleccione una región cercana a Render. Copie la cadena de conexión que recomienda su panel y mantenga sus parámetros TLS. Guárdela como DATABASE_URL solo en Render.

Una base vacía necesita migraciones y cuentas nuevas. migrate crea el esquema, no importa el SQLite anterior. Si necesita datos, planifique la migración por separado.

## 3. Crear el Web Service en Render

Conecte únicamente el repositorio requerido. Elija Web Service, runtime Python 3, rama main y compute Free.

- Build Command: bash scripts/build_render.sh
- Start Command: bash scripts/start_render.sh
- Health Check Path: /healthz/
- Auto-Deploy: Off, para que el hook de GitHub controle la publicación.
- La copia contiene .python-version con 3.12. Use la misma familia que CI y confirme compatibilidad de las dependencias.

Configure estas variables en Render antes del primer despliegue:

| Variable     | Valor                                |
| ------------ | ------------------------------------ |
| SECRET_KEY   | Una clave nueva, aleatoria y privada |
| DATABASE_URL | Cadena de Neon con TLS               |

## 4. Configurar GitHub

En Render, Settings > Deploy Hook, copie la URL. En GitHub, Settings > Secrets and variables > Actions:

- Secret: RENDER_DEPLOY_HOOK_URL = URL completa del hook.
- Variable: RENDER_APP_URL = https://SU-SERVICIO.onrender.com (sin /healthz/).

Agregue .github/workflows/cd.yml mediante PR. El archivo debe quedar en la rama predeterminada main. Proteja main con revisión y CI como en la guía anterior. Tras el merge, CI vuelve a probar el commit de main. CD publica ese head_sha, no un main que pudo avanzar.

## 5. Demostrar el ciclo

1. Cambie un texto visible de una plantilla desde feature/cd-demo. No cambie el esquema para la primera prueba.
2. Abra el PR y espere CI verde. Revise y fusione como en la guía en pareja.
3. Observe CI de main y luego CD. Un CI de PR no publica.
4. Render registra una revisión nueva. /healthz/ debe responder status ok y revision igual al SHA aprobado.
5. Entre al CRUD, cree un producto ficticio y compruebe autorización. Verifique que el producto siga tras otro despliegue.
6. En otro PR introduzca una aserción fallida. Observe que CI falla y el job deploy queda skipped. Corrija y revise antes de fusionar.

Guarden SHA, ejecución CI, ejecución CD, evento de Render y resultado funcional. El hook aceptado solo demuestra que comenzó una solicitud. El workflow espera la revisión correcta y una consulta a la base. La prueba del CRUD y sus permisos sigue siendo necesaria.
