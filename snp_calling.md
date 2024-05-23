
# Snp calling 

Lo primero que deben hacer es crear un index a partir de su ensamblaje, para esto vamos a usar bowtie.

```
module load bowtie2/2.4.4
bowtie2-build <nombre del archivo fasta> <nombre que quiero para el output>
```
En este caso lo voy a hacer con un ensamblaje generado por Trinity llamado Trinity.fasta 

```
bowtie2-build Trinity.fasta Trinity_index
```
Esto va a generar varios archivos con el nombre Trinity_index

## Mapeo
Ahora vamos a hacer el mapeo de cada uno de nuestras secuencias a la referencia (en este caso nuestro index)

```
bowtie2 -x Trinity_index -U <nombre_secuencia>.fq.gz -S <nombre_output>.sam --no-unal
```
Esto deben hacerlo para cada una de las secuencias, el resultado va a ser un archivo .sam de cada una.

Ahora debemos ordenarlas segun el index de referencia, para eso hacemos debemos correr samtools de la siguiente manera:
```
module load samtools
samtools sort -O bam -T <nombre del output> -o <nombre del output que debe terminar en .bam> <nombre del input que es el archivo .sam>  --reference <nombre de la referencia en formato fasta>
```
En este caso yo lo voy a hacer con una secuencia llamda Sp_ds, miremos el ejemplo
```
samtools sort -O bam -T Sp_hs.sort -o Sp_hs_sort.bam Sp_hs.sam --reference Trinity.fasta
```
## VCF
Listo!! ya podemos crear nuestro vcf para esto vamos a usar bcftools
``` 
bcftools mpileup -Ou -f Trinity.fasta *.bam | bcftools call -mv -Oz -o calls.vcf
```
