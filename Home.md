# Deriva genética y mutación

## Deriva genética

Aunque ya sabemos varias cosas sobre la deriva genética. Debemos hacer algunas observaciones. Repitamos el ejercicio de la clase anterior con 100 réplicas por 100 generaciones, calculemos el cambio en la media y varianza (Desviación estandar) a través del tiempo

Pero....Primero revisemos si nuestra simulación se ajusta un poco a lo predicho por [Buri, 1956](https://onlinelibrary.wiley.com/doi/10.1111/j.1558-5646.1956.tb02864.x)


    #Intalen la libreria plot3D
    install.packages("plot3D")
    library(plot3D)
    ##Tranformemos nuestra matriz
    z<-table(c(row(X)), unlist(X))
    #Hagamos el plot
    hist3D(z=ensayo, border="black")


¿Qué concluimos de esta gŕafica?

Ahora si, veamos cómo cambia la varianza y la media en la generaciones. ¿Se les ocurre alguna gráfica?

<details>
  <summary>Posible respuesta</summary>


    X = data.frame(X/N.chrom)
    X$mean<-apply(X,1,mean)
    X$sd<-apply(X,1,sd)

    ggplot()+geom_line(data=X,aes(x = 1:100, y = mean),col="red") +geom_line(data=X,aes(x = 1:100, y = sd),col="blue") + ylim(0,1)+labs(title="Simulaciones de Deriva Genetica", x="Generacion",
</details>

## Mutación

Esta formula:
![formula](http://www.sciweavers.org/upload/Tex2Img_1597618253/render.png)

y esta otra: ![formula](http://www.sciweavers.org/upload/Tex2Img_1597681297/render.png)


Las vamos a usar en en este ejercicio para calcular que tan rápido se puede fijar una nueva mutación en dos situaciones diferentes. Para ello utilizaremos la función *mutation* que se encuentra de el script *mutation.R*. Este script tiene cuatro argumentos:


    u=tasa de mutación de p a q
    v=tasa de mutación de q a p
    pin=Frecuencia inicial
    pf=Frecuencia final



Ahora simulemos dos escenarios:

1. Mutación de p a q con una tasa 10E-6 y de q a p con una tasa 10E-7. Iniciando con una frecuecia de p=1.0.

Responda:

  * ¿Cuál es la frecuencia de equilibrio?
  * ¿Cuántas generaciones de tarda en llegar a ese equilibrio?

2. Solo existen mutaciones de p a q con una tasa 10E-6. Y la frecuencia final es la frecuencia en equilibrio del ejercicio anterior.

Responda:

* ¿Cuántas generaciones de tarda en llegar a ese equilibrio?, ¿Cambia con respecto al ejercicio anterior?
* ¿Qué puedo concluir de estos tiempos al compararlos con deriva genética?

## Heterocigosidad y deriva

¿Qué sucede con la Heterocigosidad bajas los efectos de la deriva genética?

Lo vamos a descubrir usando las funciones que se encuentran en un script *hetero.R* que es una modificación del original escrito por [Graham Coop](https://github.com/cooplab/popgen-notes/blob/master/Rcode/Genetic_drift/WF_loss_of_het.R)

En este script encontraremos la función *wf* que tiene como argumentos:


    N=Número de individuos
    ngens=Número de generaciones
    p0=Frecuencia inicial de p
    mu=Tasa de mutación


Para generar replicas de nuestra simulaciones la podemos hacer de la siguiente manera:

`my.sims<-replicate(40,wf(N=100, ngens=500,p0=0.5,mu=0))`

Grafiquemos este primer intento:

`ploting_het(my.sims,ngens=500)`

¿Qué observamos?

Ahora ustedes van a responder lo siguiente:

1.¿Cómo afecta nuestros cálculos si incluimos una tasa de mutqación de 10E-8
2.¿Qué observación hace sobre la frecuencia p a través del tiempo?
3.¿Cómo afecta la frecuencia inicial los cálculos de heterocigosidad?

Anexe evidencia


## Balance mutación/deriva

### Ejercicio gráfico
Para el análisis visual, vamos a usar la función *simulate.pop* diseñada por [Graham coop](https://github.com/cooplab/popgen-notes/blob/master/Rcode/Loss_of_heterozyg_varying_pop.R). Esta función está en el script *simulate_pop.R*

Usando esta función diagramemos una población baja deriva genética con dos alelos:

`simulate.pop(N.vec= rep(5,15), const.RS=TRUE,  mutation= FALSE, for.class= TRUE, initial.state="two.alleles")`

Con todos los alelos diferentes:

`simulate.pop(N.vec=rep(5,15), const.RS=TRUE,  mutation= FALSE, for.class= TRUE, initial.state="all.diff"`

Y con todos alelos diferentes simulando uno y dos cuellos de botella:

`single.crash<- c(rep(10,5),rep(3,2),rep(10,5))`
`repeated.crash<- c(rep(10,5),rep(3,2),rep(10,5),rep(3,2),rep(10,5))`

`simulate.pop(N.vec=single.crash, const.RS=TRUE,  mutation= FALSE, for.class= TRUE, initial.state="all.diff")`

`simulate.pop(N.vec=single.crash, const.RS=TRUE,  mutation= FALSE, for.class= TRUE, initial.state="all.diff")`

¿Qué diferencias observamos?

Ahora simulemos dos alelos con tres tasas de mutación: 0.01,0.05,0.1.


    simulate.pop(N.vec=rep(5,30), const.RS=TRUE,  mutation= TRUE, mut.rate=  0.1, for.class= TRUE, initial.state="two.alleles")
    simulate.pop(N.vec=rep(5,30), const.RS=TRUE,  mutation= TRUE, mut.rate=  0.01, for.class= TRUE, initial.state="two.alleles")
    simulate.pop(N.vec=rep(5,30), const.RS=TRUE,  mutation= TRUE, mut.rate=  0.05, for.class= TRUE, initial.state="two.alleles")

¿Qué patrón vemos?




## Balance selección/deriva

Para esta sección usaremos el paquete de R *learnPopGen* [(Revell, 2019)](https://onlinelibrary.wiley.com/doi/full/10.1002/ece3.5412) para entender el equilibrio que existe entre deriva/selección. Para ello deberán usar la función *drift.selection*. ¿Qué harán entonces?

Deberán cambiar las variables: tamaño poblacional y frecuencia incial de p0. Utilice un tamaño poblacional de 10, 100, y 1000; tome valores de p0 de 0.1 y 0.5. Mantenga la selección cómo está en el siguiente ejemplo:

`drift.selection(p0=0.1, Ne=1000, w=c(2,1,1), ngen=400, nrep=10)`

Me contarán anexando las gráficas y tratando de usar bibliografía cómo estas variables afectan la relación entre deriva y selección natural

