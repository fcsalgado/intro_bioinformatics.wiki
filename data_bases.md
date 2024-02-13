# Bases de datos

Estamos en la era de los datos, pero ¿Dónde están esos datos?. Hay miles, dependiendo del organismo, tipo de molécula, etc. [Aquí](https://www.oxfordjournals.org/nar/database/c/) pueden encontrar un pequeña lista. 

Vamos a navegar por la base de datos más importante de datos bioinformáticos y ustedes explorarán algo más.

## NCBI

Primero, exploremos la página del [NCBI](https://www.ncbi.nlm.nih.gov/). Búsquen el nombre de su especie favorita en todas las bases de datos. Yo buscaré la mía

Durante este tutorial, aprenderemos a usar la interfaz de [NCBI](https://www.ncbi.nlm.nih.gov/) para recuperar una proteína de interés. Vamos a buscar la Proteína GAL4 de la levadura y usarla cómo ejemplo.

Primero, vamos a abrir la página de inicio de NCBI y podemos ver una lista de las bases de datos admitidas. Hagan clic en el enlace "Proteína: base de datos de secuencias". En el cuadro de consulta, escriban Gal4. ¿Qué encontraron?

No sobra decir que la cantidad de resultados es demasiada para lo que buscamos: el genoma de la levadura _Saccharomyces cerevisiae_ contiene ~6.000 genes codificantes y solo uno de ellos codifica la proteína Gal4. Una primera razón es que no impusimos ninguna restricción al organismo. Una segunda razón es que, al escribir Gal4 en el cuadro de consulta, le pedimos a NCBI que devolviera todas las proteínas que contenían esta cadena en cualquier campo (nombre, descripción, etc.). Por lo tanto, nuestra respuesta incluye algunas proteínas relacionadas con Gal4, por ejemplo, porque interactúan con esta proteína, o porque se usó un fragmento de Gal4 para construir proteínas híbridas.

### Hablemos de operadores lógicos.

Se puede obtener una primera mejora imponiendo algunas palabras adicionales en la consulta. Por ejemplo, podríamos encontrar las palabras "Saccharomyces" y "cerevisiae", además de "Gal4". Para esto, podemos usar los operadores lógicos AND, OR y NOT.

Intentémoslo.

Al combinar Gal4 y 'Saccharomyces cerevisiae' en la consulta, ya obtuvimos alguna mejora, y se redujo el número de resultados. Sin embargo, seguimos obteniendo una serie de proteínas que no se corresponden directamente con Gal4, sino que se devuelven porque las tres palabras de nuestra consulta se encontraron en algún campo (nombre, descripción, organismo, etc.).

### Aplicar filtros en un campo específico puede refinar la selección.

Hagan clic en el enlace avanzado debajo del cuadro de consulta. Seleccionen el campo "Nombre del gen" y escriban Gal4, al darle buscar van a ver que en el cuadro de consulta aparece un texto estructurado gal4[Gene Name], esto significa que podemos especificar filtros utilizando estos corchetes []. ¿Cómo le agregamos el organismo?

Vamos a escribir en la barra de búsqueda: gal4[Gene Name] AND Saccharomyces cerevisiae[ORGN].

Ahora utilicen las opciones de búsqueda avanzada para encontrar secuencias de la proteína GAL4 añadidas en los últimos 30 días únicamente en GenBank.

### Explorar resultados

Volvamos al primer filtro de búsqueda que teníamos antes de agregar la fecha y especificar GenBank. Ahora que hemos seleccionado un número razonablemente bajo de proteínas, podemos identificar la que estábamos buscando: Gal4p de Saccharomyces cerevisiae. La lista de resultados debe incluir un registro con el número de acceso. ¿Cuál es?

Miren el registro completo y toda la información que se nos da de la proteína y descárguenla en formato FASTA.

### Entrez

Cómo se imaginarán, todas estas búsquedas las podemos hacer desde la terminal. Para ello necesitamos instalar un programa diseñado por el NCBI llamado [Entrez](https://www.ncbi.nlm.nih.gov/books/NBK179288/). Vamos a instalarlo y ver cómo se usa. 

Hay muchas opciones, pero la que más nos interesan son _esearch_ y _efetch_, que normalmente actúan en conjunto. Miremos en _Nucleotide_ cuántos resultados obtenemos para _Jie14 16s_. Ahora usemos _esearch_ para hacer la bísqueda en la terminal. 

```bash
esearch -db nucleotide -query "Jie14 16s"
```

¿Qué obtuvieron?

Ahora necesitamos obtener el resultado en un formato útil. Para eso debemos asociar este output a _efetch_. Así:

```bash
esearch -db nucleotide -query "Jie14 16s" | efetch -format fasta
```

¿Qué podemos concluir de este corrido?

Para más información sobre inputs deben ir al manuel de [Entrez](https://www.ncbi.nlm.nih.gov/books/NBK179288/)

## Taller

1. Usando Entrez descargue las secuencias del gen 16s usandas en este [paper](https://www.sciencedirect.com/science/article/abs/pii/S1055790315002997)

2. Explore la base de datos del [EMBL/EBI](https://www.ebi.ac.uk/ebisearch/srs.ebi) y usando la proteína Gal4p responda: 

* ¿Cuántos resultados obtienen en una búsqueda de la proteínas?
* Descarguen las secuencias en formato FASTA de la proteína Gal4 que cumplan las siguientes condiciones:

    Sean de S. cervisae.
    Tengan una estructura 3D publicada.
    Hayan sido publicadas en el 2023.

Enviar a mi correo archivos y líneas de comando. 