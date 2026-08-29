# Diseño de Sistemas — Backend FastAPI

Proyecto de prácticos de Diseño de Sistemas. Backend con FastAPI.

## Requisitos

- Python 3.10+
- pip
- Fedora / Linux (los comandos usan bash)

## 1. Clonar el repositorio

```bash
git clone https://github.com/Diego-bit-droid/diseno_de_sistemas_Diego_aubone.git
cd diseno_de_sistemas_Diego_aubone
```

## 2. Crear el entorno virtual

Solo la primera vez:

```bash
python -m venv .venv
```

## 3. Instalar dependencias

```bash
.venv/bin/pip install -r requirements.txt
```

Si todavía no existe el archivo:

```bash
.venv/bin/pip install "fastapi[standard]"
.venv/bin/pip freeze > requirements.txt
```

## 4. Activar el entorno virtual

Cada vez que abrís una terminal nueva, desde la raíz del repo:

```bash
source .venv/bin/activate
```

O con la ruta completa (útil si estás en otra carpeta):

```bash
source "/home/diego/Documents/diseno de sistemas/diseno_de_sistemas_Diego_aubone/.venv/bin/activate"
```

Si está activo, el prompt muestra `(.venv)` al principio.

Para desactivarlo:

```bash
deactivate
```

## 5. Levantar la API

Ir a la carpeta del ejercicio y ejecutar:

```bash
cd u1_ej_8_integrador/app
python -m fastapi dev main.py
```

Salida esperada:

```
🌐 Server started at http://127.0.0.1:8000
   Documentation at http://127.0.0.1:8000/docs
```

- API: http://127.0.0.1:8000
- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

El modo `dev` recarga automáticamente al guardar cambios.

Para frenar el servidor: `Ctrl + C`.

## Estructura

```
diseno_de_sistemas_Diego_aubone/
├── .venv/                    # entorno virtual (no se sube a git)
├── requirements.txt
└── u1_ej_8_integrador/
    └── app/
        └── main.py           # punto de entrada de la API
```
