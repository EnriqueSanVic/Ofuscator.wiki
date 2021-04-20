INFORMACIÓN:

Esta herramienta de encriptación sirve para ofuscar las variables y nombres de los códigos fuente de un proyecto por medio de un sistema de sustitución de variables automático con unas variables generadas por un algoritmo de binarios.
Lo que se consigue es que todas las variables tengan la misma longitud (Siempre que las cadenas de caracteres de los binarios también tengan la misma longitud) y estén formadas por una combinación de dos cadenas de caracteres o caracteres individuales actuando como binarios en la encriptación.

El algoritmo que genera las variables de sustitución es secreto e irreversible. Este proceso aporta seguridad a tus códigos y ejecutables, dificultando la tarea de hacer de ingeniería inversa para de-compilar ejecutables o identificar las variables con facilidad.
Este programa admite cualquier extensión de ficheros siempre que estos sean de texto plano y cualquier cantidad de códigos fuente y número de variables.

INSTRUCCIONES DE USO:

-Pulsa el botón SELECCIONAR y escoge uno o muchos códigos fuente en la ventana del navegador de archivos, si no coges todos los que deseas la primera vez no pasa nada, puedes agregar más después.

-Pulsa el botón ABRIR en (Archivo de variables). Inserta los nombres de las variables que quieres ofuscar de los códigos fuente separándolas por saltos de línea. ejemplo:

	nombreVariableA
	nombreVariableB
	nombreVariableC
        ...

-Guarda el archivo desde el editor.

-Rellena los campos de los binarios con dos cadenas de caracteres que son las que tomará el algoritmo para generar las
variables de sustitución. La recomendación es usar caracteres del tipo: l y I dado que son confusos visualmente. Pero también admite cadenas de caracteres.

-Si se usa la función(Todo en una línea). Hay que ser saber que a la hora de compilar el código fuente pocos lenguajes de programación van a permitir escribir todo en una sola línea. Y aun siendo esto posible, puede que el programador tenga que variar un poco la estructura después del ofuscado para evitar los elementos con una sintaxis de cierre no definida. El código fuente no tiene que tener cometarios para que la compilación con esta opción se pueda realizar, sobre todo los comentarios de "solo apertura".

-Pulsa el botón de (OFUSCAR).

-El programa generará los archivos con nombre: (NombreDelArchivoOriginal)_ofuscado.(extensión del archivo original) que contendrán los códigos fuente ya ofuscados.

-También generará un archivo combi.sig con las combinaciones de variables que se han generado para la ofuscación.

Programa creado por Enrique Sánchez Vicente.