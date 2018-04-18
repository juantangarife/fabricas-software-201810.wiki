## Patrones de diseño

### Fábrica
Para la creación de eventos se manejará una **fábrica** de eventos, de esta manera, a la fábrica se le puede solicitar crear un evento y esta podrá crear salidas, foros, encuentros y posibles futuros eventos. 

### Estrategia
En cuanto a la compraventa se usará el patrón de **estrategia** para que la compraventa decida con quien se debe relacionar, si con otras comunidades o con tiendas especializadas.

### Fábrica
Finalmente en patrones de diseño, para la búsqueda de lugares de interés se usará nuevamente el patrón de fábrica, de manera que la búsqueda pueda realizarse sobre cualquier lugar de interés y una fábrica es la encargada de tomar la decisión de cuál. 

## Compilación condicional
En cuanto al calendario, que es un feature que no permite reusabilidad, se usará compilación condicional para la decisión de si debe o no incluirse al momento de la compilación.
