# 01 - Navegacion y manejo de archivos  

Comandos básicos para moverme por la terminal y gestionar archivos y carpetas en Linux.

## `ls`
Investigando supe que viene del ingles (list) y probando veo que me suelta unos nombres correspondientes a los archivos del directorio en el que estoy. Ahora estoy en el directorio `/home/david` y me muestra diversos archivos como: `Imágenes`, `Descargas`, `Música`, `Escritorio` y otros más.
- `ls -a`:Use este comando y observe que no solo estaban los archivos de antes sino que habia archivos nuevos como `.bash_history`, `.config`, `.ssh` y otros más, me parecio curioso que empezaran con un punto e investigando aprendí que estos son archivos ocultos que no se ven en la interfaz gráfica.
- `ls -l`:Este comando al ejecutarlo en la terminal veo que me muestra los mismos archivos que cuando escribi `ls` pero con la diferencia de que me brinda unos datos antes con un texto que al principío no entendí, pero investigando aprendi que realmente seguian una estructura fija y que mi trabajo era solo leerla e interpretarla, aqui dejare un ejemplo visual:
 
<img width="740" height="305" alt="Captura de pantalla 2026-12-31 161417" src="https://github.com/user-attachments/assets/27f52540-641a-41d8-a3ff-7be6dde98da2" />

Ahora voy a enfocarme solo en el archivo `Documentos`. Este tiene la siguiente forma:

`drwxr-xr-x 2 david david 4096 Dec 30 09:12`

Empezamos analizando la primera parte: `drwxr-xr-x`, esta a primera vista no parece tener sentido ni nada. Sin embargo esta primera parte sigue una estructura general.
La cual es la siguiente:
- **Primera letra:** esta nos indica el tipo de archivo que es, ósea, si es un directorio, un archivo de texto, un enlace o cualquier otro archivo.
**Aquí pongo lo principales 7 tipos de archivos en Linux:**
| Símbolo(`ls -l`) | Tipo de archivo | Descripción y ejemplos |
| :--- | :---: | ---: |
| `-` | Archivo regular(ordinario) | Los archivos comunes que contienen datos, texto o código. Incluye decumentos `.txt` |
| `d` |  Directorio | Lo que comúnmente conocemos como "carpetas". Son archivos especiales que contienen una lista de nombres de otros archivos y sus referencias (inodos). | 
| `l` | Enlace simbólico(symlink) | Equivalente a un acceso directo. Apunta a la ruta de otro archivo o directorio. Si se borra el archivo original, el enlace queda "roto". | 
| `c` | Dispositivo de carácteres | Representa hardware que procesa datos carácter por carácter (en flujo continuo, sin almacenamiento en búfer de bloques), como el teclado, el ratón, el puerto serie (/dev/ttyS0) o la terminal (/dev/tty). |
| `b` | Dispositivo de  bloques | 
