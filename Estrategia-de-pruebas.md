# 1. Aplicación bajo pruebas
## 1.1. Nombre de aplicación: **Vinilos**
## 1.2. Versión: **1.0.0**
## 1.3. Descripción
Vinilos es una aplicación para personas que quieran consultar información en general sobre el mundo de la música, artistas, álbumes, premios e incluso coleccionistas con el fin de intercambiar gustos musicales, compartir álbumes para comercializar o simplemente nutrir el conocimiento sobre distintos artistas de la historia.
## 1.4. Funcionalidades Core.
* Consultar catálogo de álbumes.
* Consultar la información detallada de un álbum.
* Consultar el listado de artistas.
* Consultar la información detallada de un artista.
* Consultar listado de coleccionistas.
* Consultar la información detallada de un coleccionista.
* Crear un álbum.
* Asociar tracks con un álbum.
* Comentar un álbum.
* Agregar artistas a favoritos.
* Agregar álbum a coleccionista.
* Agregar músicos a una banda.
* Crear premios.
* Agregar un premio a un artista.
* Agregar un álbum a un artista.

## 1.5. Diagrama de arquitectura
![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/123905839/07eacb25-242b-4cd2-9388-e394de9bb2c4)
## 1.6. Diagrama de contexto
![Diagrama sin título (8)](https://github.com/caromerom1/Vinilos-MISO202315/assets/124009521/9f39f72c-4d59-4f58-9380-a50ae2202b98)
## 1.7. Modelo de datos
![ConceptualModel](https://github.com/caromerom1/Vinilos-MISO202315/assets/124009521/4fa4fa3c-2000-4713-b995-ecea6690701c)
## 1.8. Modelo de GUI
![Diagrama sin título (1)](https://github.com/caromerom1/Vinilos-MISO202315/assets/124009521/6a333c41-1aef-4e4a-afbe-180cd0d0c581)
# 2. Contexto de la estrategia de pruebas
## 2.1. Objetivos
* Garantizar la conectividad entre componentes: Identificar los problemas que se presentan cuando varios componentes interactúan.
* Validar el comportamiento y rendimiento del sistema en su conjunto:Verificar el cumplimiento de la aplicación en general.
* Definir e implementar un conjunto de pruebas unitarias: En los siguientes sprints, para garantizar que las funcionalidades core se encuentren desarrolladas correctamente, adicionalmente este conjunto de pruebas unitarias podrá ser utilizado para futuras iteraciones.

## 2.2. Duración de la iteración de pruebas
6 semanas, de lunes a sábado **(24 de octubre del 2023 al 3 de noviembre del 2023)**
8 horas de trabajo semanales por ingeniero.

## 2.3. TNT (Técnicas, Niveles y Tipos) de pruebas:
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-547d51f7-7fff-3b88-82c6-3f1848d519ef"><div dir="ltr" style="margin-left:-42.75pt;" align="left">

Nivel | Tipo | Técnica | Objetivo
-- | -- | -- | --
Integración | Funcionales, Caja blanca, Positivas, E2E | Apis de automatización (Kraken, uiautomator) | Definir e implementar una prueba de extremo a extremo
Unitarias | Funcionales, Caja blanca, Positivas | Pruebas de cobertura de código.(Kotlin) | Identificar el correcto funcionamiento de un bloque de codigo , específicamente sobre los repositorys y viemodels
Aceptación | Caja Blanca | Lenguajes de especificación.(Kraken) | Validar el comportamiento y rendimiento del sistema en su conjunto

</div></b><!--EndFragment-->
</body>
</html>

## 2.4. Distribución de esfuerzo

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ANDRES~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ANDRES~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div style='line-height:20px;margin-right:0px;overflow:hidden;padding-bottom:
0px;padding-top:0px'></div>

<body link="#0563C1" vlink="#954F72">



Ingenierio | Funcionalidad | Actividad | Horas Dedicadas por semana | # Sprint | Total Horas
-- | -- | -- | -- | -- | --
Andrés Lombo | Se concentrara en   las funcionalidades 1,2 para   el sprint 1 | Desarrollo de pruebas E2E para verificar navegación de   lista de albumes y detalle de albumes funciona | 8 | 1 | 16
Juan Jiménez | Se concentrara en la   funcionalidades 1,2 para   el sprint 1 | Pruebas de navegación para corroborar que muestren la   información correcta | 8 | 1 | 16
Camilo Romero | Se   concentrará en las funcionalidades 3,4 para el sprint 2 | Desarrollo de pruebas E2E para verificar navegación de   lista de artistas y detalle de artistas funciona | 8 | 2 | 16
Juan José Montenegro | Se   concentrará en las funcionalidades 3,4 para el sprint 2 | Pruebas de navegación para corroborar que muestren la   información correcta | 8 | 2 | 16
Andrés Lombo | Se   concentrará en la funcionalidad 5 para el sprint 2 | Pruebas de navegación para corroborar que muestren la   información correcta | 4 | 2 | 8
Juan   Jiménez | Se   concentrará en la funcionalidad 5 y 6 para el sprint 3 | Desarrollo de pruebas E2E para verificar navegación de   lista de coleccionistas y detalle de coleccionistas funciona | 4 | 3 | 8
Andrés   Lombo | Se   concentrará en la funcionalidad 5 y 6 para el sprint 3 | Pruebas de navegación para corroborar que muestren la   información correcta | 4 | 3 | 8
Camilo   Romero | Se   concentrará en la funcionalidad 7 para el sprint 3 | Desarrollo de pruebas E2E para verificar creación de   álbum | 8 | 3 | 16
Juan José Montenegro | Se   concentrará en la funcionalidad 8 para el sprint 3 | Desarrollo de pruebas E2E para verificar asociación de   tracks con un álbum | 8 | 3 | 16
Juan   Jiménez | Se   concentrará en la funcionalidad 8 para el sprint 3 | Pruebas de navegación para corroborar que muestren la   información correcta | 4 | 3 | 8
Andrés   Lombo | Se   concentrará en la funcionalidad 8 para el sprint 3 | Pruebas de navegación para corroborar que muestren la   información correcta | 4 | 3 | 8



</body>

</html>

En resumen las funcionalidades serán trabajadas en el siguiente orden:

**Sprint 1:**

Semana 1: Funcionalidades 1 y 2.

Semana 2: Funcionalidades 1 y 2.

**Sprint 2:**

Semana 3: Funcionalidades 3 y 4.

Semana 4: Funcionalidad 5.

**Sprint 3:**

Semana 5: Funcionalidad 6.

Semana 6: Funcionalidades 7 y 8.

## 4. Resultados
Tener en cuenta que todos estos test son replicables y se pueden ejecutar desde los paquetes androidTest y test.

* Resultado de prueba unitaria sobre los repositorys, se prueba que se pueda alimentar desde una fuente de datos falsa.
![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/123905839/85f56f70-6941-4591-b55f-67977f583857)
https://github.com/caromerom1/Vinilos-MISO202315/blob/develop/Test%20Results%20-%20NetworkVinylsRepositoryTest.html
* Resultado sobre los test de navegabilidad
![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/123905839/f4411d73-30c2-4eac-a22b-8df05954ae81)
https://github.com/caromerom1/Vinilos-MISO202315/blob/develop/Test%20Results%20-%20VinylsScreenNavigationTest.html

## 5. Funcionalidades y escenarios de prueba
**Listar álbumes:**
* Ingresar a la aplicación, hacer click sobre botón coleccionista para ver la lista de los álbumes.
* Ingresar a la aplicación, hacer click sobre botón coleccionista para ver la lista de los álbumes y al hacer click en un álbum ver su detalle.
* Ingresar a la aplicación, hacer click sobre botón invitado para ver la lista de los álbumes.
* Ingresar a la aplicación, hacer click sobre botón invitado para ver la lista de los álbumes y al hacer click en un álbum ver su detalle.

**Crear un álbum:**

* Como invitado quiero crear un álbum con decripción, nombre y género vacío.
* Como invitado quiero crear un álbum con descripción vacía.
* Como invitado quiero crear un álbum con un nombre que ya exista.
* Como invitado quiero crear un álbum con una fecha mayor a la actual.
* Como invitado quiero llenar los campos de descripción, nombre y género, seleccionar el botón de cancelar, volver a crear y darle crear.
* Como coleccionista quiero crear un álbum con decripción, nombre y género vacío.
* Como coleccionista quiero crear un álbum con descripción vacía.
* Como coleccionista quiero crear un álbum con un nombre que ya exista.
* Como coleccionista quiero crear un álbum con una fecha mayor a la actual.
* Como coleccionista quiero llenar los campos de descripción, nombre y género, seleccionar el botón de cancelar, volver a crear y darle crear.

**Comentar un álbum:**

* Como invitado quiero comentar el álbum con caracteres especiales.
* Como invitado quiero comentar el álbum con el campo vacío.
* Como invitado quiero comentar el álbum con mas de 200 caracteres.
* Como invitado quiero comentar el álbum con 1 caracter.
* Como invitado quiero comentar el álbum con palabras mayúsculas.
* Como invitado quiero comentar el álbum con mezcla de números, caracteres especiales y letras.
* Como coleccionista quiero comentar el álbum con caracteres especiales.
* Como coleccionista quiero comentar el álbum con el campo vacío.
* Como coleccionista quiero comentar el álbum con mas de 200 caracteres.
* Como coleccionista quiero comentar el álbum con 1 caracter.
* Como coleccionista quiero comentar el álbum con palabras mayúsculas.
* Como coleccionista quiero comentar el álbum con mezcla de números, caracteres especiales y letras.