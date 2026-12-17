# Sistema de Inventario para Librería (Django)

Aplicación web en Django para la gestión de inventario, autores, bodegas y paneles administrativos/bodeguero.

El repositorio tiene dos versiones de la misma aplicación:

- `libreria-local/`: para correr en tu PC. Usa SQLite por defecto o una base configurada con los parámetros `DB_*`.
- `libreria-render/`: preparada para desplegar en Render (incluye `Procfile` y `requirements.txt`, y lee la base desde `DATABASE_URL`).

## Configuración local

1. Instala las dependencias:
   ```bash
   pip install -r libreria-render/requirements.txt
   ```
2. Configura las variables de entorno usando `.env.example` como guía (`DJANGO_SECRET_KEY`, `DATABASE_URL` o parámetros `DB_*`).
3. Ejecuta las migraciones y el servidor:
   ```bash
   cd libreria-local
   python manage.py migrate
   python manage.py runserver
   ```

## Despliegue en Render

Configura `libreria-render` como *Root Directory* del servicio. El `Procfile` inicia la app con `gunicorn libreria.wsgi`.
