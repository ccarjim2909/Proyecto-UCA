# Practica QFluentWidgets

Este proyecto responde al enunciado del PDF `QFluentWidgets.pdf`.

Incluye:

- Dos manuales académicos en `docs/manual_python_gui.md` y `docs/manual_qfluentwidgets.md`.
- Una aplicación CRUD de escritorio con PyQt5, QFluentWidgets y SQLite.
- Una estructura sencilla para poder ampliarla o subirla a un repositorio.

## Instalacion

> En este equipo no habia Python disponible en terminal, asi que no he podido ejecutar la aplicacion aqui. En un entorno con Python 3.10+:

```powershell
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
```

## Ejecucion

```powershell
python src\main.py
```

La base de datos se crea automaticamente en `data/academia.db`.

## Estructura

```text
.
|-- docs/
|   `-- manual_qfluentwidgets.md
|-- src/
|   |-- database.py
|   `-- main.py
|-- data/
|   `-- .gitkeep
|-- requirements.txt
`-- README.md
```

## Funcionalidad del CRUD

- Crear alumnos.
- Listar alumnos en una tabla.
- Buscar por texto.
- Filtrar por curso.
- Editar el alumno seleccionado.
- Eliminar con confirmacion.
- Cambiar entre tema claro y oscuro.

