# Sistema de Inventario para Librería (Django)

Aplicación web en Django para la gestión de inventario, autores, bodegas y paneles administrativos/bodeguero.

## Configuración local

1. Instala las dependencias:
   ```bash
   pip install -r libreriaV2_copia_de_la_copia/requirements.txt
   ```
2. Configura las variables de entorno usando `.env.example` como guía (`DJANGO_SECRET_KEY`, `DATABASE_URL` o parámetros `DB_*`).
3. Ejecuta las migraciones y el servidor:
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```
