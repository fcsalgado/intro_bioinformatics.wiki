# **Parcial 1**

Este parcial lo responderán en un archivo de texto dónde consignarán el código de cada punto y lo deben guardar de la siguiente forma `parcial1_nombrecompleto.txt`, además con los archivos resultantes deben armar un zip con la siguiente estructura `parcial1_nombrecompleto.zip`. Quedan prohibídas las búsquedas en Google y otras fuentes. Las únicas fuentes de consulta son las aquí suministradas.

Acceda al cluster, descargando la llave aquí [suministrada](https://raw.githubusercontent.com/fcsalgado/bioinformatics_urosario/master/files/class.fs.pem) y usando el username: class.fs , puerto: 37022, hostname: login01-hpc.urosario.edu.co

Deben crear una subcarpeta dentro de la carpeta Parcial1 con la siguiente estructura `parcial1_nombrecompleto`

## **Punto 1**

1. Haciendo uso de las herramientas suministradas, descarguen del siguiente [archivo](https://raw.githubusercontent.com/fcsalgado/bioinformatics_urosario/master/files/archivos_parcial/list_files.txt) usando `wget` utilicen el argumento `-i` seguido del nombre de archivo para bajar una lista de secuencias.

También descarguen una secuencia *query* de este [enlace](https://raw.githubusercontent.com/fcsalgado/bioinformatics_urosario/master/files/archivos_parcial/query.fasta).

2. Haciendo uso de expresiones regulares modifiquen el encabezado *fasta* de todas las secuencias, de tal manera que solo quede el nombre del gene, la familia, género, epiteto específico separado por guiones bajos. Anexe la expresión de búsqueda y remplazo en su archivo de respuesta

3. Construya una base de datos tipo Blastn con las lista de secuencias descargadas

4. Usando la secuencia query realice un Blast para saber la identidad de la especie y gen. Anexe el código

5. Interprete el resultado del BLAST de acuerdo a los parámetros visto en clase.


## **Punto 2**

1. Descargue usando las herramientas vistas en clase el siguiente [archivo](https://raw.githubusercontent.com/fcsalgado/bioinformatics_urosario/master/files/archivos_parcial/archivo1.csv)

2. Dígame cuantas filas, número de caracteres y columnas tiene. Anexe código

3. Modifique la palabra chrom por Cromosoma y replace las comas `,` por tabs `\t`. guárdelo en un archivo de nombre `result_file.bed`.

4. Escriba un pipeline que me permita seleccionar las columnas 1 y 3, eliminar el encabezado y además saber cúantas veces el siguiente patrón "no_coding" se repite

5. Elimine las filas con ese patrón

6. Separe de manera independiente cada uno de los cromosomas. Si realiza un loop para responder este punto tiene un extra de 0.3


## **Punto 3**

1. Comprima la carpeta con todos los archivos resultantes que están en el cluster.

2. Descarguela a su computador.

3. Transfieran su archivo zip a la siguiente dirección `/Users/fabian/Documents/Parcial1` del siguiente servidor username:fabian, hostname:10.131.90.246, clave:lupepe19

¡Buena suerte! :muscle: :wave:

**Ayuda**

[Lista de expresiones regulares](http://practicalcomputing.org/files/PCfB_Appendices.pdf)

[Manual de BLAST](https://www.ncbi.nlm.nih.gov/books/NBK279690/)
