## Slope / Pendiente
Se trata del nivel de elevación del terreno.


![](http://www.ncgia.ucsb.edu/projects/gig/About/abImages/in_slope.gif)

**Idea: Podríamos implementar una breed de células especifica para representar los valores de altitud. (ver _breed_ en la documentación de Netlog)**

## Land Use / Uso de Tierra
En el modelo SLEUTH original se toman como diferentes clasificaciones del tipo de terreno. Según J. Andersen
los tipos más importantes son (sólo se enlistarán los relevantes al proyecto):
* Urbano / construcciones.
* Dedicados a agricultura.
* Cuerpos de agua.
* Bosques.

En el modelo original cada tipo de terreno se muestra con un color en escala de grises diferente, con valores del 0 al 100.

[Documento](https://pubs.usgs.gov/pp/0964/report.pdf)
de clasificación de uso de suelo de SLEUTH.

![](http://www.ncgia.ucsb.edu/projects/gig/About/abImages/in_landUse.gif)

## Excluded / Zonas de exclusión.
Son zonas donde no es posible poblar o resulta menos probable que se presente un asentamiento, en el modelo original de Sleuth se define con colores en la escala de grises, con valores de 0 a 100. Para el caso particular de Tijuana nuestras zonas de exclusión son:
* El mar.
* La frontera con EUA.
* Un radio razonable fuera de la ciudad.

![](http://www.ncgia.ucsb.edu/projects/gig/About/abImages/in_excluded.gif)

## Urban / Urbanización.
Es la capa más importante del modelo. Se trata de una clasificación binaria entre no urbanizado y urbanizado.

![](http://www.ncgia.ucsb.edu/projects/gig/About/abImages/in_urban.gif)

## Transportation / Transporte.
En la simulación del modelo, las rutas de transporte tienden a atraer el desarrollo urbano cercas de ellas. 
El alto crecimiento urbano en una zona puede provocar la aparición de una nueva ruta de transporte / urbanización.

![](http://www.ncgia.ucsb.edu/projects/gig/About/abImages/in_road.gif)

## Hillshade / Azimuth.
En el modelo SLEUTH original esta capa sirve para dar contexto espacial a los datos.
Es un mapa de profundidad del terreno, parecido a SLOPE.

![](http://www.ncgia.ucsb.edu/projects/gig/About/abImages/in_hillshade.gif)

