# Kmer y Ensamble

Cómo vimos en clase, tener un genoma de referencia es clave para muchos de los análisis que queremos hacer para responder preguntas de investigación. Para ello, debemos realizar un ensamblaje. Hoy ensamblaremos el genoma de _Escherichia coli_, un organismo que nos acompaña a diario. Para esto, vamos a descargar lecturas de bases de datos públicas. Usando una de las herramientas del NCBI, en esta oportunidad [sra-tools](https://github.com/ncbi/sra-tools?tab=readme-ov-file), vamos a descargar las secuencias depositadas [aquí](https://www.ncbi.nlm.nih.gov/sra/ERX002508)


```bash
/home/class.fs/data/software/sratoolkit.3.1.0-centos_linux64/bin/prefetch ERR008613
```

Ahora con este archivo .sra podemos obtener nuestro archivo fastq. ¿Es fastq igual a fasta? Revisemos rápido cómo se ve un archivo fastq [aquí](https://www.drive5.com/usearch/manual/fastq_files.html)

Para transformar el .sra a fastq corramos la siguiente líneas

```bash
/home/class.fs/data/software/sratoolkit.3.1.0-centos_linux64/bin/fastq-dump ERR008613/ERR008613.sra
```

Ahora si, procesemos los datos

## Kmer count

El primer paso es hacer un conteo de kmeros, eso tiene muchas aplicaciones, por ejemplo podemos calcular el tamaño del genoma de un organismo. Este sigue la siguiente fórmula

$$
genome_size = (Total number of k-mers * k-mer length)/k-mer coverage (average nucleotide coverage)
$$


Vamos a calcular el número de Kmers usando el software [Jellysifh](https://github.com/gmarcais/Jellyfish). complete el siguiente script pidiendo 8 nodos

```bash
#!/bin/bash
#SBATCH -p normal # Partición (cola)
#SBATCH -N X # Número de nodos
#SBATCH -n X# Número de núcleos
#SBATCH -t 29-23:00 # Límite de tiempo (D-HH:MM)
#SBATCH -o salida.out # Salida STDOUT
#SBATCH -e error.err # Salida STDERR

module load X

jellyfish count -t 8 -C -m 55 -s 5G -o 55mer_out --min-qual-char=? /home/class.fs/data/software/ERR008613.fastq

```

Esto generará un archivo 55mer_out, que vamos a transformar en un histograma en un sesión interactiva de la siguiente manera

```bash
jellyfish histo -o 55mer_out.histo 55mer_out
```

Exploremos el archivo. Cómo ven los singletons son un montón. Remuevanlos, ¿cómo?

Ahora apliquemos la formula para calcular el tamaño del genoma asumiendo que la distribución de kmers tiene una distribución normal. 


1. Repitan el ejercicio con kmer size = 21
2. Realicen un line plot con los datos obtenidos para cada k-mer

## Ensamblando el genoma de E.coli

Ahora vamos a ensamblar el genoma de E.coli. Qué caracteristica tiene? 

Para ellos vamos a usar [SPAdes](https://github.com/ablab/spades). 

3. ¿Este ensamblador lo usan? ¿Qué tanto? ¿Para qué tipo de datos?

Vamos a correr por default usando las siguiente línea con 16 núcleos y usando la versión más reciente de SPAdes

```bash
spades.py -t 16 --12 ERR008613.fastq --careful --cov-cutoff auto -o spades_assembly_all_illumina
```

Basado en el corrido responda:

4. Es este ensamblaje perfecto? Debíamos hacer algo antes del ensamblaje? 
5. ¿Cuántos scaffolds obtuviemos? ¿Tiene sentido? 


## Visualizando el ensamblaje

Recuerden que los ensamblajes están hechos usando [De Bruijn graph](https://www.cs.jhu.edu/~langmea/resources/lecture_notes/assembly_dbg.pdf). Debido a su estructura podemos visualizarlo. Para esto usaremos el software [Bandage](https://rrwick.github.io/Bandage/). [Aquí] encontrarán un tutorial

Para visualizar el genoema de E.coli deben usar el archivo FASTG. Cómo esto tomará un tiempo. Vamos a usar un alineamiento de un transcriptoma que ensamble de novo, descarguencel archivo [aquí](https://www.dropbox.com/scl/fi/m57i6wvx412tqbugks6wi/trinity_cdhit_aminax.fasta?rlkey=jfiln1judmoq4cghjilnyjv4f&dl=0)

6. ¿Qué se puede hacer para mejor este ensamblaje?
7. Anexe imagen del grafo



