# Investigación del ".gitignore"
El archivo .gitignore es una herramienta importante en Git que te permite especificar qué archivos y directorios no deben ser rastreados ni incluidos en tu repositorio. Los archivos listados en .gitignore serán ignorados por Git, lo que significa que no se incluirán en los commits ni se enviarán al repositorio remoto. Esto es útil para evitar agregar archivos generados automáticamente, archivos temporales, archivos de configuración local y otros elementos que no son esenciales para la colaboración en el repositorio.

Aquí está cómo funciona el .gitignore:

- Crear o Modificar el Archivo .gitignore: Debes crear un archivo llamado .gitignore en el directorio raíz de tu repositorio (si aún no existe). En este archivo, puedes listar los patrones de archivos o directorios que deseas ignorar. Cada patrón se coloca en una línea separada.

- Especificar Patrones de Ignorados: Los patrones en el archivo .gitignore pueden ser nombres de archivos, extensiones de archivo o patrones más complejos. Puedes usar asteriscos * para representar cualquier conjunto de caracteres y barras diagonales / para separar directorios.

- Reglas de Coincidencia: Las reglas en el .gitignore se aplican de arriba hacia abajo. Si un archivo coincide con un patrón en .gitignore, se considera ignorado y no se rastreará ni se incluirá en los commits. Puedes usar ! para negar un patrón, lo que significa que se seguirá rastreando a pesar de estar en .gitignore.

- Efecto en los Comandos Git: Después de configurar el .gitignore, los archivos y directorios que coincidan con los patrones no serán considerados por los comandos de Git, como git add para preparar cambios o git commit para confirmar cambios. Estos archivos no se incluirán en los commits ni se reflejarán en el estado del repositorio.

En resumen, el archivo .gitignore te permite controlar qué archivos y directorios son ignorados por Git, lo que ayuda a mantener tu repositorio limpio y a evitar la inclusión de archivos innecesarios en los commits y en la colaboración.
