# Alineamientos pareados

Ya tenemos una idea general de los que son los alineamientos pareados. Si quien profundizar un poco más les recomienda darle una lectura [esto](http://www.icb.usp.br/~biocomp/aulas/Dayhoff.pdf). Allí profundizan más en las matrices Dayhoff. 

Considerando que lo que nos intera es lo práctico. Empecemos: 

## Discusión teórica

1. Muchas secuencias de ADN y aminoácidos tienen dominios separados. Considera una proteína que tiene un dominio que evoluciona rápidamente y otro dominio que evoluciona más lentamente. Al hacer un alineamiento pareado con otra proteína o secuencia de ADN, ¿harías dos alineamientos por separado utlizando matrices distintas? (Por ejemplo PAM40 y PAM250) o ¿harías un solo alineamiento seleccionando una única matriz intermedia? ¿Por qué?

2. Si queremos comparar cualquier par de proteínas, hay una matriz de sustitución “correcta” que debamos escoger? ¿Por qué o por qué no? ¿Hay alguna forma de saber cuál es la matriz más apropiada para intentar dicha comparación?

3. Explica brevemente en tus palabras las diferencias entre los algoritmos de Needleman-Wunsch (1970) y Smith-Waterman (1981). 

## NCBI en detalle

Sigamos estos pasos:

1. Búsca la proteína _hba1_ en el NCBI protein. Seleccione aquella que corresponde al humano de (GeneID 3039), 142 AAs. Descarga el Fasta o copia código de acceso
2. Repite lo anterior para la proteina  β-globina hbb (GeneID 3043), 147 AAs
3. Usemos blast para hacer la comparación entre este par de secuencias. Igresene a [BLASTP](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE=Proteins&PROGRAM=blastp&BLAST_PROGRAMS=blastp&PAGE_TYPE=BlastSearch&BLAST_SPEC=blast2seq&DATABASE=n/a&QUERY=&SUBJECTS=). Verifiquen que la casilla _Align two or more sequences_ está seleccionada. 
4. Pega una secuencia en _Query sequence_ y la otra en _subject sequence_

*Preguntas:*

1. Explora las diferentes pestañas de los resultados en la parte inferior.
2. ¿Cuál es el porcentaje de identidad de las dos secuencias según este resultado? Adjunta el alineamiento en formato de texto y como matriz puntual (dot plot). No cierres la pestaña aún.
3. haz click en _Edit search_, en la parte baja (Algorithm parameters) cambia la matriz y comenta sobre los resultados de estos cambios. ¿Son muy diferentes entre sí? Muy similares? ¿Por qué crees que los resultados tienen este comportamiento?

## Matrices de substitución y alineamiento en R

1. Abran R o Rstudio

2. Instalen Bioconductor

```R
if (!requireNamespace("BiocManager", quietly = TRUE))
install.packages("BiocManager")
```

3. Instalemos el paquete que usaremos hoy, [Biostrings](https://kasperdanielhansen.github.io/genbioconductor/html/Biostrings.html)

```R
BiocManager::install("Biostrings")
```

4. Carguemos el paquete y los datos de la matriz que usaremos 

```R
library(Biostrings)
data(BLOSUM50) 
```

5. Alineamiento con la matriz y parámentros deseados. Ene ste caso BLOSUM50, gapOpening=0, gapExtension= -8

```R
n_alin <- pairwiseAlignment(AAString("PAWHEAE"),
AAString("HEAGAWGHEE"),
substitutionMatrix = BLOSUM50,
gapOpening = 0, gapExtension = -8)
```

6. Resultados y ver alineamientos

```R
n_alin

compareStrings(n_alin)
```

Preguntas a resolver:

1. ¿Cuál es el efecto de usar otras matrices en lugar de BLOSUM50? Utilice 
2. ¿Cuál es el efecto de aumentar la penalidad de apertura para este alineamiento?
3. ¿Cuál es el efecto de aumentar la penalidad de extensión para este alineamiento?