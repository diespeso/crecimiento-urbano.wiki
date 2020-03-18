Wiki del proyecto **Simulación de Crecimiento Urbano en Tijuana**

Este proyecto se basa en el modelo SLEUTH: http://www.ncgia.ucsb.edu/projects/gig/About/abGrowth.htm

La simulación del crecimiento urbano se basa en los aspectos:

#  Entrada de datos.
## Slope / Pendiente
Se trata del nivel de elevación del terreno.


![](http://www.ncgia.ucsb.edu/projects/gig/About/abImages/in_slope.gif)

**Idea: Podríamos implementar una breed de células especifica para representar los valores de altitud. (ver _breed_ en la documentación de Netlog)**

## Land Use / Uso de tierra.
Se refiere a las diferentes clasificaciones en las que puede caer una área de terreno. Las cuales según [este documento de J. Anderson](https://pubs.usgs.gov/pp/0964/report.pdf) son:

![](http://www.ncgia.ucsb.edu/projects/gig/About/abImages/in_landUse.gif)

* Urbano / construcciones.
* Tierras de cultivo.
* Bosques.
* Agua.
* Humedales.
* Tundra.
* Hielos perpetuos.

## Excluded / Zonas de exclusión.
Son zonas donde no es posible poblar o resulta menos probable que se presente un asentamiento, en el modelo original de Sleuth se define con colores en la escala de grises, con valores de 0 a 100. Para el caso particular de Tijuana nuestras zonas de exclusión son:
* El mar.
* La frontera con EUA.
* Un radio razonable fuera de la ciudad.

![](http://www.ncgia.ucsb.edu/projects/gig/About/abImages/in_excluded.gif)

##Transportation.


