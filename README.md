## Ejecutar el ejemplo en Windows

Con Python 3.12 o posterior, instala las dependencias en un entorno virtual. Si ya tienes uno activo, puedes omitir los dos primeros comandos.

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

En el `.env` de la raíz, mantén tu `SECRET_KEY` local y configura los siguientes valores para la práctica por HTTP en tu equipo. Si creas el archivo desde cero, genera una clave con `python -c "import secrets; print(secrets.token_urlsafe(50))"` y guárdala en `SECRET_KEY`.

```dotenv
DEBUG=True
ALLOWED_HOSTS=127.0.0.1,localhost
SECURE_SSL_REDIRECT=False
SESSION_COOKIE_SECURE=False
CSRF_COOKIE_SECURE=False
CORS_ALLOWED_ORIGINS=http://127.0.0.1:5500
CSRF_TRUSTED_ORIGINS=http://127.0.0.1:5500
```

```powershell
python manage.py migrate
python manage.py runserver 127.0.0.1:8000
```

Desde otra terminal, con el entorno virtual activo y en la raíz del proyecto, sirve el HTML estático.

```powershell
python -m http.server 5500 --bind 127.0.0.1 --directory cliente_api
```

Abre `http://127.0.0.1:5500/` en el navegador. Usa `127.0.0.1` para ambas direcciones. Los puertos distintos permiten probar solicitudes entre orígenes y el host compartido permite usar la cookie de sesión en este ejemplo. CORS autoriza al HTML a leer las respuestas de `/api/`. Para iniciar sesión, crear productos y cerrar sesión, Django también comprueba `X-CSRFToken`.

## Código para revisar

| Archivo                                            | Qué muestra                                                                                                                               |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `productos/api.py`                                 | `IsAuthenticated`, filtro por usuario, asignación del propietario en el servidor y login de sesión con CSRF.                              |
| `productos/serializers.py` y `productos/models.py` | Campos permitidos, `id` y `owner` de solo lectura, precio y stock no negativos.                                                           |
| `cliente_api/app.js`                               | Consumo con `fetch`, cookies de sesión, tiempo de espera, rechazo de redirecciones y validación del estado HTTP y de los datos recibidos. |

La colección está en `/api/productos/` (`GET` y `POST`). Cada producto tiene una ruta `/api/productos/<id>/` (`GET`, `PUT`, `PATCH` y `DELETE`).
