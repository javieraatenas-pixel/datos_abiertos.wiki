# 1. Estructura de los Datos Abiertos

Los Datos Abiertos deben cumplir con las siguientes características:

- **Completos**: deben incluir todos los elementos que permitan exportarlos, utilizarlos en línea y sin conexión, integrarlos y agregarlos con otros recursos y divulgarlos en la red.  
- **Tempestivos**: deben proporcionarse condiciones para acceder y utilizar los datos de forma rápida e inmediata.  
- **Accesibles**: deben estar a disposición del mayor número posible de usuarios, sin barreras de uso y preferiblemente sin recurrir a plataformas propietarias. No deben requerir suscripción, pago, registro o solicitud.  
- **Legibles desde la computadora (machine-readable)**: deben poder procesarse automáticamente por un ordenador.  
- **En formatos no propietarios**: deben estar codificados en formatos abiertos y públicos, sin control exclusivo por parte de empresas u organizaciones.  
- **Libres de licencias restrictivas**: no deben limitar su uso, difusión o distribución.  
- **Reutilizables**: deben permitir su integración y reutilización para crear nuevas aplicaciones y servicios de utilidad pública o procomún.  
- **Buscables / estudiables**: deben ser fácilmente identificables en la red mediante catálogos indexables por motores de búsqueda.  



# 2 Raw Data o datos en crudo

En el ámbito de los Datos Gubernamentales Abiertos, es deseable que la información se publique en formatos abiertos y legibles por máquina.

Sin embargo, si la alternativa es **publicar datos que no cumplen completamente los requisitos o no publicarlos**, la lógica de los Datos Abiertos favorece la publicación.

A esto se le denomina **“Raw Data Now”** (puesta a disposición de datos en crudo).  

Incluso si los datos se publican en formato “raw” (en crudo), es preferible distribuirlos. Si los datos resultan suficientemente interesantes, la comunidad podrá transformarlos posteriormente en datos abiertos mediante procesos como el **data scraping** (literalmente, “rascar datos”).



# 3 Formatos y tipologías de datos

A continuación se presenta un resumen de los principales formatos utilizados para la creación, archivo y distribución de datos:

## CSV (Comma Separated Values)
Formato textual que separa valores mediante comas.  
- Facilita la importación y exportación hacia hojas de cálculo y bases de datos.  
- Es compacto y adecuado para grandes volúmenes de datos estructurados.  
- Requiere documentación adecuada (metadatos), ya que sin ella puede ser difícil interpretar las columnas.

## Hojas de cálculo
Ejemplo: Excel.  
- Permiten estructurar datos con descripciones de columnas.  
- Pueden incluir fórmulas o funciones difíciles de gestionar externamente.

## Bases de datos
- Permiten acceso directo y consultas específicas.  
- Facilitan la extracción selectiva de datos.  
- Requieren buena documentación de su estructura.  
- Pueden presentar problemas de seguridad en accesos remotos.

## RDF (Resource Description Framework)
- Lenguaje que define cómo representar información en la web.  
- Permite a las computadoras comprender el contexto y significado de los datos.  
- Favorece la interoperabilidad e integración entre fuentes distintas.

## HTML (HyperText Markup Language)
- Lenguaje de marcado para documentos web.  
- Permite generar enlaces e hipertextos.  
- Gran cantidad de datos está disponible en este formato.

## XML (eXtensible Markup Language)
- Lenguaje flexible para intercambio de datos.  
- Conserva la estructura de los datos.  
- Permite incluir documentación sin interferir en su lectura.

## JSON
- Formato sencillo y fácil de leer para múltiples lenguajes de programación.  
- Más fácil de procesar automáticamente que otros formatos.

## Documentos de texto (Word, PDF)
- Útiles para mostrar ciertos tipos de datos.  
- Bajo coste de compartición.  
- No mantienen adecuadamente la estructura de datos ni permiten fácil procesamiento automático.

## Texto simple (.txt)
- Fácilmente legible por computadoras.  
- No incluye estructura interna, lo que obliga a desarrollar analizadores específicos.

## Imagen escaneada (TIFF, JPEG)
- Poco adecuada para datos estructurados.  
- Útil para visualizar documentos no creados electrónicamente.

## Formatos propietarios
- Utilizados por sistemas especializados.  
- Pueden generar dependencia del proveedor.  
- Se recomienda, en general, utilizar formatos no propietarios.



# 4 Las 5 estrellas de Tim Berners-Lee

Para clasificar los formatos de datos, Tim Berners-Lee propuso un modelo de 5 niveles:

## ★ Una estrella
- Datos disponibles en línea en cualquier formato.  
- Ejemplo: imágenes (.gif, .jpg, .png), documentos Word o PDF.  
- Son legibles e imprimibles, pero no permiten procesamiento estructurado.

## ★★ Dos estrellas
- Datos estructurados en formato propietario.  
- Ejemplo: Microsoft Excel (.xls).  
- Requieren software propietario para su procesamiento.

## ★★★ Tres estrellas
- Datos estructurados en formato no propietario.  
- Ejemplo: .csv.  
- Permiten procesamiento sin software propietario.  
- Constituyen el formato básico de datos abiertos.

## ★★★★ Cuatro estrellas
- Datos estructurados en formato no propietario.  
- Identificables mediante URL.  
- Utilizables directamente en línea (por ejemplo, bases de datos conectables).

## ★★★★★ Cinco estrellas
- Datos abiertos conectados (Linked Open Data - LOD).  
- Además de cumplir los requisitos anteriores,  
- Incluyen enlaces a otros conjuntos de datos.  
- Permiten integración semántica entre diferentes fuentes.