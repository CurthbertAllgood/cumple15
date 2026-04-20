# Fiesta15 Web App

Esta carpeta contiene un prototipo de aplicación web para un cumpleaños de 15 años.

## Estructura

```
fiesta15_app/
│  app.py              # Punto de entrada de Flask
│  config.py           # Configuración de Flask y base de datos
│  models.py           # Definición de modelos de datos (SQLAlchemy)
│  forms.py            # Formularios web (Flask‑WTF)
│  requirements.txt    # Dependencias de Python
│  README.md           # Este archivo
│
├─templates/           # Plantillas HTML
│   ├─ base.html       # Plantilla base con cabecera y navegación
│   ├─ index.html      # Página de inicio después del login
│   ├─ login.html      # Formulario de login por código de invitado
│   ├─ upload.html     # Formulario para subir fotos
│   ├─ gallery.html    # Galería de fotos
│   ├─ messages.html   # Lista y formulario de mensajes
│   ├─ schedule.html   # Vista del cronograma de la fiesta
│   └─ admin_schedule.html # Vista para que la cumpleañera/administrador edite el cronograma
│
├─static/              # Recursos estáticos
│   ├─ style.css       # Hoja de estilos básica
│   └─ uploads/        # Carpeta donde se guardan las fotos subidas (creada en tiempo de ejecución)
```

## Descripción general

La aplicación se desarrolla con **Flask** y utiliza **SQLite** como base de datos mediante
**SQLAlchemy**. Los invitados entran con un **código único** que se valida contra la tabla
`Guest`. Una vez logueados pueden:

* Ver un cronograma de la fiesta (`schedule`).
* Subir fotos (`upload`) que se almacenan en la carpeta `static/uploads` y se registran en la base
  de datos.
* Ver una galería de fotos (`gallery`) que muestra todas las imágenes subidas.
* Enviar y leer mensajes en un muro de mensajes (`messages`).

Existe una vista de **administración** accesible solo para la cumpleañera (o quien tenga el
campo `is_birthday` en el modelo `Guest` a `True`). Desde allí se pueden editar los eventos
del cronograma. Este ejemplo incluye un formulario simple para añadir elementos al cronograma
y una página para listarlos.

## Dependencias

Para ejecutar la aplicación necesitas Python 3.7+ y las siguientes bibliotecas:

```
Flask
Flask-WTF
Flask-SQLAlchemy
Flask-Login
```

Están listadas en `requirements.txt`. Puedes instalarlas con:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Ejecución

1. Crea el entorno virtual e instala las dependencias.
2. Ejecuta la aplicación:
   ```bash
   export FLASK_APP=app.py
   export FLASK_ENV=development  # Activa recarga automática y modo debug
   flask run
   ```
3. Abre `http://127.0.0.1:5000` en tu navegador.

## Advertencias

* Este es un prototipo básico pensado para fines educativos. No se han implementado
  funcionalidades de seguridad avanzadas ni verificación de tamaños de archivo en las subidas.
* Para un despliegue en producción se debería configurar un servidor WSGI, almacenamiento
  externo para los archivos (por ejemplo, S3 o Google Cloud Storage) y políticas de
  autenticación más robustas.