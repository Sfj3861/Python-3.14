# Python 3.14 IDE

Entorno de desarrollo web para Python, inspirado en Pydroid 3.

## Características

- Editor Python con resaltado de sintaxis y autocompletado.
- Autoindentación al pulsar Enter y tabulación con Tab.
- `Shift + Space` inserta una sangría.
- Ejecución en el navegador mediante Pyodide, sin enviar el código a un servidor.
- Consola con salida, errores y trazas.
- Gestor para instalar paquetes Python compatibles mediante micropip.

## Uso

Abre `index.html` desde un servidor web o publica el repositorio con GitHub Pages. Se necesita conexión a Internet para cargar el editor y el runtime de Python.

## Nota sobre el runtime

La aplicación muestra la versión real del intérprete cargado. La compatibilidad de paquetes depende de que existan builds para Pyodide.
