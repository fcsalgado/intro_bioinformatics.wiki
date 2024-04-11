# **Parcial 1**

Este parcial lo responderán en un archivo markdown, dónde consignarán el código, respuestas e imagenes de cada punto. Además con los archivos resultantes deben armar un zip con la siguiente estructura `parcial_nombrecompleto.zip`. Quedan prohibidas las búsquedas en Google y otras fuentes. Las únicas fuentes de consulta son las suministradas aquí.

Pasos antes de comenzar a resolver el parcial: 

1. Acceder al cluster en un ventana terminal
2. Crear una subcarpeta dentro de la carpeta parcial_bioinfo con la siguiente estructura `parcial_nombrecompleto`

## **Punto 1** (Valor 1.5)

**En su computador**

1. Haciendo uso de las herramientas suministradas, descarguen del NCBI las secuencias correspondientes al Popset:1776322181

También descarguen una secuencia *query* de este [enlace](https://raw.githubusercontent.com/fcsalgado/intro_bioinformatics/master/files/archivos_parcial/query.fasta).

2. Haciendo uso de expresiones regulares modifique el encabezado *fasta* de todas las secuencias, de tal manera que solo quede el código de la secuencia, el nombre del gen, género y epíteto específico separado por guiones bajos. Anexe la expresión de búsqueda y reemplazo en su archivo de respuesta.

**En el cluster**

3. Construya una base de datos tipo Blastn con las lista de secuencias descargadas.

4. Usando la secuencia query realice un Blast para saber la identidad de la especie y gen. Anexe el código y resultados del blast

5. Interprete el resultado del BLAST de acuerdo a los parámetros vistos en clase.

6. Todos los archivos resultantes deben estar en su carpeta en el cluster

## **Punto 2** (Valor 1.5)

1. Concatene las secuencias del Popset (descargadas en el punto 1) y el query en un solo archivo fasta.

2. Cargue estas secuencias al cluster

2. Realice un alineamiento múltiple utilizando el programa de su preferencia (Adjunte el código o los pasos seguidos en el archivo de respuesta).

3. Descargue el alineamiento

4. Visualice e interprete

## **Punto 3** (Valor 1.0)

1. Descargue usando las herramientas vistas en clase el siguiente [archivo](https://github.com/fcsalgado/intro_bioinformatics/blob/master/files/archivos_parcial/archivo1.csv)

2. Dígame cuántas filas, número de caracteres y columnas tiene. Anexe código.

3. Modifique la palabra chrom por Cromosoma y reemplace las comas `,` por tabs `\t`, remueva la primera fila y guarde el resultado en un archivo llamado `result_file.bed`. Todo esto en una sola línea

4. Guarde las filas que contengan el patrón `coding` en un archivo con el nombre `result_file_coding.bed`


## **Punto 4** (Valor 1.0)

Considerando el siguiente [archivo de conteo](https://github.com/fcsalgado/intro_bioinformatics/blob/master/files/archivos_parcial/kmer_histo.txt) para un tamaño de kmer=21, responda: 

1. En palabras sencillas y cortas cuénteme por qué son importantes los kmer y para qué se usan
1. Tamaño del genoma de la especie del archivo de conteo suministrado
2. Anexe histograma de frecuencias en su archivo markdown de respuesta (Puede usar R)


## Para terminar

Suba el archivo markdown junto con el archivo zip al link the eaulas

**Ayuda**

Para comprimir la carpeta usen la siguiente línea: 

```bash
tar -zcvf archive.tar.gz carpeta/ 
```

[Lista de expresiones regulares](http://practicalcomputing.org/files/PCfB_Appendices.pdf)

[Manual de BLAST](https://www.ncbi.nlm.nih.gov/books/NBK279690/)

[Manual Entrez](https://www.ncbi.nlm.nih.gov/books/NBK179288/)

