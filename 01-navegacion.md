# 01 - Navegación y manejo de archivos

Comandos básicos para moverme por la terminal y gestionar archivos y carpetas en Linux.

## `ls`

Investigando supe que viene del inglés (*list*) y probando veo que me suelta unos nombres correspondientes a los archivos del directorio en el que estoy. Ahora estoy en el directorio `/home/david` y me muestra diversos archivos como: `Imágenes`, `Descargas`, `Música`, `Escritorio` y otros más.

- **`ls -a`:** Usé este comando y observé que no solo estaban los archivos de antes, sino que había archivos nuevos como `.bash_history`, `.config`, `.ssh` y otros más. Me pareció curioso que empezaran con un punto e investigando aprendí que estos son archivos ocultos que no se ven por defecto en la interfaz gráfica.
- **`ls -l`:** Al ejecutar este comando en la terminal veo que me muestra los mismos archivos que cuando escribí `ls`, pero con la diferencia de que me brinda unos datos antes con un texto que al principio no entendí. Investigando aprendí que realmente seguían una estructura fija y que mi trabajo era solo leerla e interpretarla. Aquí dejaré un ejemplo visual:

<img width="740" height="305" alt="Captura de pantalla 2026-12-31 161417" src="https://github.com/user-attachments/assets/27f52540-641a-41d8-a3ff-7be6dde98da2" />

Ahora voy a enfocarme solo en el archivo `Documentos`. Este tiene la siguiente forma:

```text
drwxr-xr-x 2 david david 4096 Dec 30 09:12 Documentos
```

Empezamos analizando la primera parte: `drwxr-xr-x`. A primera vista no parece tener sentido, sin embargo, esta primera parte sigue una estructura general que se puede leer por bloques de esta manera:

| `d` | `rwx` | `r-x` | `r-x` |
| :---: | :---: | :---: | :---: |
| *tipo* | *tú (dueño)* | *tu grupo* | *otros usuarios* |

Ahora, ya mencionado esto, vamos a analizarlo por sus respectivas partes:

- **Primer bloque:** Este nos indica el tipo de archivo que es, o sea, si es un directorio, un archivo de texto, un enlace o cualquier otro tipo de archivo.

**Aquí pongo los 7 tipos principales de archivos en Linux:**

| Símbolo (`ls -l`) | Tipo de archivo | Descripción y ejemplos |
| :---: | :--- | :--- |
| `-` | Archivo regular (ordinario) | Los archivos comunes que contienen datos, texto o código. Incluye documentos `.txt`. |
| `d` | Directorio | Lo que comúnmente conocemos como "carpetas". Son archivos especiales que contienen una lista de nombres de otros archivos y sus referencias (inodos). |
| `l` | Enlace simbólico (symlink) | Equivalente a un acceso directo. Apunta a la ruta de otro archivo o directorio. Si se borra el archivo original, el enlace queda "roto". |
| `c` | Dispositivo de caracteres | Representa hardware que procesa datos carácter por carácter (en flujo continuo, sin almacenamiento en búfer de bloques), como el teclado, el ratón, el puerto serie (`/dev/ttyS0`) o la terminal (`/dev/tty`). |
| `b` | Dispositivo de bloques | Representa hardware que lee y escribe datos en bloques de tamaño fijo y permite acceso aleatorio, como discos duros, SSDs o memorias USB (por ejemplo, `/dev/sda`, `/dev/nvme0n1`). |
| `p` | Tubería con nombre (FIFO / Named pipe) | Un canal que permite la comunicación entre dos procesos distintos en tiempo real. Funciona bajo la regla *First In, First Out* (el primero que entra es el primero que sale). |
| `s` | Socket | Permite la comunicación bidireccional entre procesos (IPC), ya sea dentro del mismo equipo o a través de la red. |

- **Segundo bloque:** Aquí se ven tres letras (`rwx`) que significan que tenemos permiso de lectura (***R**ead*), escritura (***W**rite*) y ejecución (*e**X**ecute*). En caso de que no tengamos alguno de estos permisos, será reemplazado por un guion (`-`).
- **Tercer y cuarto bloque:** Se interpretan de la misma manera que el segundo bloque, solo que en lugar de representar los permisos del dueño (*tú*), el tercero representa los permisos de tu mismo grupo y el cuarto representa los permisos de otros usuarios.

---

### El resto de los datos

- **Número de enlaces (`2`):** A simple vista no parece tan complejo ya que veo solo un número. Su función es indicar la cantidad de enlaces duros (*hard links*) que apuntan hacia ese archivo.
  > *Nota: Esto de los links es muy importante para ciberseguridad y me di cuenta de que no he abarcado un tema al respecto. Para arreglarlo, voy a añadir un nuevo tema antes de `Redes en Linux` para profundizar en ello.*
- **Propietario y grupo (`david` `david`):** Son el propietario (*owner*) y el grupo (*group*) respectivamente.
- **Tamaño (`4096`):** Este número se repite en las carpetas porque representa el peso en bytes del archivo o directorio (el peso de los metadatos del directorio en sí, pero no el peso total de las fotos o archivos que lleva dentro), y esto varía dependiendo del tipo de archivo. Por ejemplo, un archivo de texto corto tendrá un menor número en comparación con otros archivos. (*Como a veces el número es gigantesco, un truco para verlo en kilobytes (`K`), megabytes (`MB`) o gigabytes (`GB`) es usar el comando `ls -lh`.*)
- **Fecha y hora (`Dec 30 09:12`):** El penúltimo grupo creo que es más que obvio (*en realidad, antes de investigar, me confundí pensando que era la fecha de creación* :sweat_smile:). Este indica la **última fecha en la que el archivo fue modificado**.
- **Nombre (`Documentos`):** El último dato indica el nombre del archivo o directorio.

---

Ufff, ha sido mucha información en un solo momento :face_with_spiral_eyes: (*¡y eso que solo llevo un solo comando!*). También he de decir que no solo es un reto aprender los conceptos, sino buscar las palabras y redactarlo en Markdown (*que también es un lenguaje nuevo para mí*), pero la verdad es que es bastante intuitivo y de fácil aprendizaje.
