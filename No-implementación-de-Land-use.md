## No implementación de Land Use del modelo SLEUTH

Como ya vimos en la entrada de datos del modelo SLEUTH, Land use (como lo indica su nombre) es el uso que le damos a la tierra en nuestra ciudad. Estos terrenos se pueden clasificar como por ejemplo: Urbanos que sería en donde se encuentran las construcciones, los dedicados a la agricultura y ganadería, bosques, ríos, lagos, entre otros.
Sin embargo, en la ciudad de tijuana no hay variedad en el uso de terrenos. Como bién sabemos, Tijuana es una ciudad industrial y bastante poblada al ser una ciudad fronteriza también. En 2015 los datos de la INEGI arrojaron que el 96,2% de la población es urbana, con un apenas 3,8% de la gente viviendo en zonas rurales.
![Tijuana](https://github.com/Pepelink99/Primer-cosa/blob/master/Grafica%201.PNG)

Teniendo esto en cuenta es más sencillo el ver porque no hay variedad en el uso de suelo, a lo mucho en zonas bastantes retiras de la ciudad (donde se encuentra la poblacion rural) se pueden encontrar pequeñas poblaciones que aun se dedican a la ganaderia. Sin embargo esta solo representa una muy pequeña parte de toda la ciudad como se puede ver en la imagen satelital de Tijuana.
![Imagen_Satelital_de_Tijuana](https://github.com/Pepelink99/Primer-cosa/blob/master/Tijuana.png)

Por lo que analizando la distribución de terreno en Tijuana llegamos a la conclusión de descartar el Land use, ya que podemos generalizar el Land Use como el Urban en uno solo, ya que como mencionamos anteriormente, la mayor parte de la ciudad esta urbanizada, y el pequeño porcentaje rural son los que se dedican en menor medida al uso de su terreno para otras cuestiones. Por lo que optamos simplemente en clasificar a Tijuana en zonas urbanizadas y no urbanizadas, de modo que sea más facil de manipular la información y el modelo de la ciudad sea más sencillo.

**Fuentes consultadas:**
- Consejo Nacional de Población (CONAPO) 2012. Proyecciones de la población de México 2010-2050, México, D.F. 2008. Proyecciones de la población de México, de las entidades federativas, de los municipios y de las localidades 2005-2050.