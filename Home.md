# Universidad Técnica Particular de Loja
* ## Proyecto Covid-19
* ## Integrantes: Cristian Macas - Marlon Pizarro - Junior Vásquez

# The RDF Data Cube Vocabulary
![](https://www.w3.org/TR/vocab-data-cube/images/qb-fig1.png)

## RDF y datos vinculados
- Los datos vinculados son un enfoque para publicar datos en la web, lo que permite vincular conjuntos de datos a través de referencias a conceptos comunes. El enfoque [LOD] recomienda el uso de URI HTTP para nombrar las entidades y conceptos para que los consumidores de los datos puedan buscar esos URI para obtener más información, incluidos los vínculos a otros URI relacionados. RDF [RDF-PRIMER] proporciona un estándar para la representación de la información que describe esas entidades y conceptos, y se devuelve mediante la desreferenciación de los URI.

- La posibilidad de publicar datos multidimensionales, como las estadísticas, utilizando RDF y el enfoque de datos vinculados, ofrece una serie de ventajas:

## Conjuntos de datos
- Un DataSet es una colección de datos estadísticos que corresponde a una estructura definida. Los datos de un conjunto de datos se pueden describir aproximadamente como pertenecientes a uno de los siguientes tipos:

- Observaciones
- Estos son los datos reales, los valores medidos. En una tabla estadística, las observaciones serían los valores de las celdas de la tabla.
- Estructura organizativa
- Para localizar una observación dentro del hipercubo, uno tiene al menos para conocer el valor de cada dimensión en la que se encuentra la observación, por lo que estos valores deben especificarse para cada observación. Los conjuntos de datos pueden tener una estructura organizativa adicional en forma de sectores como se describe en la sección 7.2.
- Metadatos estructurales
- Después de haber localizado una observación, necesitamos ciertos metadatos para poder interpretarla. ¿Cuál es la unidad de medida? ¿Es un valor normal o una ruptura de serie? ¿Se mide o estima el valor? Estos metadatos se proporcionan como atributos y se pueden adjuntar a observaciones individuales o a niveles superiores.
- Metadatos de referencia
- Se trata de metadatos que describen el conjunto de datos como un todo, como la categorización del conjunto de datos, su publicador y un punto de conexión SPARQL donde se puede tener acceso a él.
 - Las observaciones individuales, y los grupos de observaciones, se vuelven (web) direccionables. Esto permite a los editores y a terceros anotar y enlazar a estos datos; por ejemplo, un informe puede hacer referencia a las cifras específicas en las que se basa, lo que permite un seguimiento de procedencia de grano fino.
 - Los datos se pueden combinar de forma flexible entre conjuntos de conjuntos de conjuntos de datos (por ejemplo, encontrar todas las escuelas religiosas en áreas censales con valores altos para los indicadores nacionales relacionados con la tolerancia religiosa). Los datos estadísticos se convierten en una parte integral de la red más amplia de datos vinculados.
 - Para los editores que actualmente solo ofrecen archivos estáticos, la publicación como datos vinculados ofrece un medio de publicación flexible, no propietario y legible por máquina que admite una API web lista para usar para el acceso mediante programación.
  -Permite la reutilización de herramientas y componentes estandarizados.

# Grafo resultante Covid-19
![](https://raw.githubusercontent.com/juniorsthifler/SBC/master/GraphDB-Nodos-Covid-19.jpeg)