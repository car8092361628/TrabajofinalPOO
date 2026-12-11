# Sistema de artículos con Python y POO

Aplicación de escritorio de práctica para gestionar artículos desde una interfaz Tkinter y una base de datos MySQL.

## Archivos

- `formularioarticulos.py`: interfaz con pestañas para cargar artículos, consultar por código y mostrar el listado completo.
- `articulos.py`: operaciones de acceso a datos utilizadas por el formulario.

## Requisitos

- Python 3 con Tkinter disponible.
- El conector de MySQL requerido por `articulos.py`.
- Un servidor MySQL y una base de datos con el esquema que espera el código. El repositorio no incluye un script de creación del esquema.

## Ejecución

```bash
python formularioarticulos.py
```

Antes de ejecutarlo, revisa la configuración de conexión de forma local y prepara la base de datos. No publiques contraseñas ni claves en el repositorio.
