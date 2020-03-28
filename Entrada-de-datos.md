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

## No implementación de Land Use del modelo SLEUTH

Como ya vimos en la entrada de datos del modelo SLEUTH, Land use (como lo indica su nombre) es el uso que le damos a la tierra en nuestra ciudad. Estos terrenos se pueden clasificar como por ejemplo: Urbanos que sería en donde se encuentran las construcciones, los dedicados a la agricultura y ganadería, bosques, ríos, lagos, entre otros.
Sin embargo, en la ciudad de tijuana no hay variedad en el uso de terrenos. Como bién sabemos, Tijuana es una ciudad industrial y bastante poblada al ser una ciudad fronteriza también. En 2015 los datos de la INEGI arrojaron que el 96,2% de la población es urbana, con un apenas 3,8% de la gente viviendo en zonas rurales.
![Tijuana](https://github.com/Pepelink99/Primer-cosa/blob/master/Grafica%201.PNG)

Teniendo esto en cuenta es más sencillo el ver porque no hay variedad en el uso de suelo, a lo mucho en zonas bastantes retiras de la ciudad (donde se encuentra la poblacion rural) se pueden encontrar pequeñas poblaciones que aun se dedican a la ganaderia. Sin embargo esta solo representa una muy pequeña parte de toda la ciudad como se puede ver en la imagen satelital de Tijuana.
![Imagen_Satelital_de_Tijuana](https://github.com/Pepelink99/Primer-cosa/blob/master/Tijuana.png)

Por lo que analizando la distribución de terreno en Tijuana llegamos a la conclusión de descartar el Land use, ya que podemos generalizar el Land Use como el Urban en uno solo, ya que como mencionamos anteriormente, la mayor parte de la ciudad esta urbanizada, y el pequeño porcentaje rural son los que se dedican en menor medida al uso de su terreno para otras cuestiones. Por lo que optamos simplemente en clasificar a Tijuana en zonas urbanizadas y no urbanizadas, de modo que sea más facil de manipular la información y el modelo de la ciudad sea más sencillo.

**Fuentes consultadas:**
- Consejo Nacional de Población (CONAPO) 2012. Proyecciones de la población de México 2010-2050, México, D.F. 2008. Proyecciones de la población de México, de las entidades federativas, de los municipios y de las localidades 2005-2050.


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

