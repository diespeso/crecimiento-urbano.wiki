##  Slope / Pendiente
1. En los terrenos altos, la probabilidad de crecimiento de urbanización es menor.
2. Si una célula se llega a acercarse a una altitud "negativa", permanecerá quieta y de ser posible cambiara de dirección.

## Excluded / Zonas de exclusión

1. Si las células intentan entrar a las zonas excluidas tanto exteriores como el mar o las mismas zonas interiores excluidas marcadas de color café sacadas de urban, serán re localizadas a otras zonas cercanas o simplemente se quedaran quietas en caso de no poder continuar.

1. Exclusión exterior: Se les ordenará no salir al "mar" y no salir a la zona café fuera de urban.

2. Exclusión interior: Se les ordenará no entrar a las zonas cafés de urban.

## Urban / Urbanización
### Primer enfoque (Células solo en patches azules)
1. Las células solo van a poder crecer dentro de las zonas urbanizadas
2. Derivada de la regla 1, al haber una concentración elevada de células en una misma zona(patches), las zonas contiguas a esta se vuelven urbanizadas.
### Segundo enfoque (Células en patches azules y verdes)
1. Si hay n numero de células en una zona urbanizada (patch azul) y aun lado hay zonas no urbanizadas (patches verdes), crea una célula en el patch de al lado y pintarlo azul.
2. Para generar células, la probabilidad de que se genere una célula en una zona no urbanizada y esta se convierta en urbanizada y se empiece a desplegar es muy baja, pero no imposible.



## Transportation / Transportación
Queda como trabajo a futuro.

## Hillshade / Azimuth