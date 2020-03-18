Wiki del proyecto **Simulación de Crecimiento Urbano en Tijuana**

Este proyecto se basa en el modelo SLEUTH: http://www.ncgia.ucsb.edu/projects/gig/About/abGrowth.htm

La simulación del crecimiento urbano se basa en los aspectos:

#  Entrada de datos.
## Slope / Pendiente
Se trata del nivel de elevación del terreno.

**Idea: Podríamos implementar una breed de células especifica para representar los valores de altitud. (ver _breed_ en la documentación de Netlog)**

## Land Use / Uso de tierra.
Se refiere a las diferentes clasificaciones en las que puede caer una área de terreno. Las cuales según [este documento de J. Anderson](https://pubs.usgs.gov/pp/0964/report.pdf) son:

* Urbano / construcciones.
* Tierras de cultivo.
* Bosques.
* Agua.
* Humedales.
* Tundra.
* Hielos perpetuos.

## Excluded

