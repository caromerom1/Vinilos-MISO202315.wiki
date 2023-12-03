Estrategia de pruebas iteración 2
# 1. Aplicación bajo pruebas
## 1.1. Nombre de aplicación: **Vinilos**
## 1.2. Versión: **2.0.0**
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



Ingenierio | Funcionalidad | Actividad | Horas Dedicadas por semana | # Sprint | Total Horas |Estado |
-- | -- | -- | -- | -- | -- |--
Andrés Lombo | Se concentrara en   las funcionalidades 1,2 para   el sprint 1 | Desarrollo de pruebas E2E para verificar navegación de   lista de albumes y detalle de albumes funciona | 8 | 1 | 16 | Corrigiendo
Juan Jiménez | Se concentrara en la   funcionalidades 1,2 para   el sprint 1 | Pruebas de navegación para corroborar que muestren la   información correcta | 8 | 1 | 16 | Corrigiendo
Camilo Romero | Se   concentrará en las funcionalidades 3,4 para el sprint 2 | Desarrollo de pruebas E2E para verificar navegación de   lista de artistas y detalle de artistas funciona | 8 | 2 | 16 | En curso
Juan José Montenegro | Se   concentrará en las funcionalidades 3,4 para el sprint 2 | Pruebas de navegación para corroborar que muestren la   información correcta | 8 | 2 | 16 | En curso
Andrés Lombo | Se   concentrará en la funcionalidad 5 para el sprint 2 | Pruebas de navegación para corroborar que muestren la   información correcta | 4 | 2 | 8 | En curso
Juan   Jiménez | Se   concentrará en la funcionalidad 5 y 6 para el sprint 3 | Desarrollo de pruebas E2E para verificar navegación de   lista de coleccionistas y detalle de coleccionistas funciona | 4 | 3 | 8 | Sin iniciar
Andrés   Lombo | Se   concentrará en la funcionalidad 5 y 6 para el sprint 3 | Pruebas de navegación para corroborar que muestren la   información correcta | 4 | 3 | 8 | Sin iniciar
Camilo   Romero | Se   concentrará en la funcionalidad 7 para el sprint 3 | Desarrollo de pruebas E2E para verificar creación de   álbum | 8 | 3 | 16 | Sin iniciar
Juan José Montenegro | Se   concentrará en la funcionalidad 8 para el sprint 3 | Desarrollo de pruebas E2E para verificar asociación de   tracks con un álbum | 8 | 3 | 16 | Sin iniciar
Juan   Jiménez | Se   concentrará en la funcionalidad 8 para el sprint 3 | Pruebas de navegación para corroborar que muestren la   información correcta | 4 | 3 | 8 | Sin iniciar
Andrés   Lombo | Se   concentrará en la funcionalidad 8 para el sprint 3 | Pruebas de navegación para corroborar que muestren la   información correcta | 4 | 3 | 8 | Sin iniciar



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
**Resultados de pruebas**
| Funcionalidad  | Prueba| Resultado obtenido |
| ------------- | ------------- |------------- |
|Listar artistas| Prueba de viewModel   |_Exitoso_|
| Listar artistas| Prueba e2e de caja negra con uiautomator   | _Exitoso_|
|Consultar la información detallada de un artista| Prueba de viewModel  |_Exitoso_ |
| Consultar la información detallada de un artista|  Prueba e2e de caja negra con uiautomator   |_Exitoso_ |
|Listar coleccionistas| Prueba de viewModel   |_Exitoso_ |
| Listar coleccionistas| Prueba e2e de caja negra con uiautomator   |_Exitoso_|
| Repositorio Album | Pruebas unitarias  |_Exitoso_|
| Repositorio Coleccionista | Pruebas unitarias  |_Exitoso_|
| Repositorio Artista | Pruebas unitarias  |_Exitoso_|

### Profiling



#### Samsung A3 2016 (Android 7.0)
![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/124220935/c99ca73c-a0c4-476d-a4c1-46aa11106a07)

De el presente dispositivo se puede evidenciar que los resultados de profiling obtenidos no son los más óptimos, debido a la versión del OS, la cual no permite extraer todas las estadisticas de los recursos, sin embargo, se puede ver que el consumo de procesamiento no supera el 50%
y por el lado de la memoria, se evidencia un alto consumo por la limitación del recurso, pero, se debe tener en cuenta que por la ejecuciuón del profiling, esta aumenta aún más.

#### Honor 8X (Andorid 10)
![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/124220935/96203082-e731-4158-a5a3-453c48c25774)
Para este dispositivo, se puede evidenciar que el recurso de procesamiento se encuentra mas holgado, en este no hay una alta exigencia, sin embargo, por el lado de la memoria, si hay un alto consumo, que se genera principalmente por el profiling, esto se deduce, debido a que cuando se ejecuta la aplicacón si ente funciona de manera más fluida.

#### Motorola One Vision (Android 11)
<img width="2032" alt="image" src="https://github.com/caromerom1/Vinilos-MISO202315/assets/123770672/97a2d2d5-9f37-44c0-a502-942f8c3620bb">

Para este dispositivo, puede observarse que la aplicación no tiene un consumo de CPU muy elevado (no llega a superar el 20%). Sin embargo, respecto al primer dispositivo, se observa que se consume más memoria (tal vez por una limitante del otro dispositivo). Adicionalmente, se observan pocos picos de consumo de energía que se están dando cuando la aplicación está realizando fetch de los datos y renderizado de los mismos. Sin embargo, cuando está en standby, el consumo de energía es mínimo

#### Oppo a54 (Android 13)
![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/124220935/1c42665c-82ea-4e10-b6b7-577ba4e8e558)
Por último, para este dispositivo, que es el que tiene mejores recursos, se puede evidenciar que la aplicación se ejecuta de manera fluida, los recursos se encuentran bastante holgados, a demás, en este podemos ver el apartado de la enería, la cual es bastante bajo y solo incrementa en los proesos de fetchig de datos, por lo que podemos concluir que la aplicación es optima viendo la diversidad de dispositivos y el comportamiento en estos.


## 5. Funcionalidades y escenarios de prueba

**Listar artistas:**
* Ingresar a la aplicación, hacer click sobre botón coleccionista para ver la lista de los artistas.
* Ingresar a la aplicación, hacer click sobre botón invitado para ver la lista de los artistas.
* Ingresar a la aplicación, hacer click sobre botón coleccionista, hacer click al botón de menú y finalmente hacer click al botón artistas. Al encontrar la lista de artistas verificar que exista la imagen asociada y el nombre. Hacer click sobre un cantante y acceder a su detalle. Devolverse a la lista para verificar que todos los elementos poseen su imagen y nombre.
* Ingresar a la aplicación, hacer click sobre botón invitado, hacer click al botón de menú y finalmente hacer click al botón artistas. Al encontrar la lista de artistas verificar que exista la imagen asociada y el nombre. Hacer click sobre un cantante y acceder a su detalle. Devolverse a la lista para verificar que todos los elementos poseen su imagen y nombre.
* Ingresar a la aplicación, hacer click sobre botón coleccionista, acceder al detalle de un álbum, dar click sobre el botón de menú, acceder a la lista de artistas, verificar que cada artista tenga su nombre e imagen asociados. Dar click sobre un artista para ver su detalle, dar click sobre el botón de menú y verificar que se encuentren ordenados con su imagen y nombre respectivo.
* Ingresar a la aplicación, hacer click sobre botón invitado, acceder al detalle de un álbum, dar click sobre el botón de menú, acceder a la lista de artistas, verificar que cada artista tenga su nombre e imagen asociados. Dar click sobre un artista para ver su detalle, dar click sobre el botón de menú y verificar que se encuentren ordenados con su imagen y nombre respectivo.

**Consultar la información detallada de un artista:**
* Ingresar a la aplicación, hacer click sobre botón coleccionista, dar click al botón de menú para ver la lista de los artistas y hacer click en un artista para ver su detalle.
* Ingresar a la aplicación, hacer click sobre botón invitado, dar click al botón de menú para ver la lista de los artistas y al hacer click en un artista para ver su detalle.
* Ingresar a la aplicación, hacer click sobre botón coleccionista, dar click al botón de menú para ver la lista de los artistas y al hacer click en un artista para ver su detalle. Comprobar que liste su nombre, fecha de nacimiento, descripción, lista de álbumes y premios correctamente.
* Ingresar a la aplicación, hacer click sobre botón invitado, dar click al botón de menú para ver la lista de los artistas y al hacer click en un artista para ver su detalle. Comprobar que liste su nombre, fecha de nacimiento, descripción, lista de álbumes y premios correctamente.
* Ingresar a la aplicación, hacer click sobre botón coleccionista, hacer click en un álbum para ver su detalle. Dar click al botón de devolverse, dar click al botón de menú, acceder a la lista de los artistas, dar click a un artista para ver su detalle y comprobar que liste su nombre, fecha de nacimiento, descripción, lista de álbumes y premios correctamente.
* Ingresar a la aplicación, hacer click sobre botón invitado, hacer click en un álbum para ver su detalle. Dar click al botón de devolverse, dar click al botón de menú, acceder a la lista de los artistas, dar click a un artista para ver su detalle y comprobar que liste su nombre, fecha de nacimiento, descripción, lista de álbumes y premios correctamente.

**Comentar Álbum:**
* Ingresar a la aplicación, hacer click sobre botón coleccionista para ver la lista de álbumes, hacer click sobre un álbum aleatorio, llenar el campo de comentario con un texto aleatorio de 200 caracteres, dar click en el botón save, verificar que el comentario ha sido creado. Volver a la lista de álbumes. Abrir el mismo álbum y verificar que el comentario haya quedado guardado.
* Ingresar a la aplicación, hacer click sobre botón invitado para ver la lista de álbumes, hacer click sobre un álbum aleatorio, llenar el campo de comentario con un texto aleatorio de 200 caracteres, dar click en el botón save, verificar que el comentario ha sido creado. Volver a la lista de álbumes. Abrir el mismo álbum y verificar que el comentario haya quedado guardado.
* Ingresar a la aplicación, hacer click sobre botón coleccionista para ver la lista de álbumes, hacer click sobre un álbum aleatorio, llenar el campo de comentario con caracteres especiales, dar click en el botón save, verificar que el comentario ha sido creado. Volver a la lista de álbumes. Abrir el mismo álbum y verificar que el comentario haya quedado guardado.
* Ingresar a la aplicación, hacer click sobre botón invitado para ver la lista de álbumes, hacer click sobre un álbum aleatorio, llenar el campo de comentario con caracteres especiales, dar click en el botón save, verificar que el comentario ha sido creado. Volver a la lista de álbumes. Abrir el mismo álbum y verificar que el comentario haya quedado guardado.
* Ingresar a la aplicación, hacer click sobre botón coleccionista, para ver la lista de álbumes, hacer click sobre un álbum aleatorio, llenar el campo de comentario con caracteres especiales y números, dar click en el botón save, verificar que el comentario ha sido creado. Volver a la lista de álbumes. Abrir el mismo álbum y verificar que el comentario haya quedado guardado.
* Ingresar a la aplicación, hacer click sobre botón invitado, para ver la lista de álbumes, hacer click sobre un álbum aleatorio, llenar el campo de comentario con caracteres especiales y números, dar click en el botón save, verificar que el comentario ha sido creado. Volver a la lista de álbumes. Abrir el mismo álbum y verificar que el comentario haya quedado guardado.
* Ingresar a la aplicación, hacer click sobre botón coleccionista, para ver la lista de álbumes, hacer click sobre un álbum aleatorio, dejar vacío el campo comentario, dar click en el botón save, verificar que el comentario no ha sido creado. Volver a la lista de álbumes. Abrir el mismo álbum y verificar que no exista ningún comentario.
* Ingresar a la aplicación, hacer click sobre botón invitado, para ver la lista de álbumes, hacer click sobre un álbum aleatorio, dejar vacío el campo comentario, dar click en el botón save, verificar que el comentario no ha sido creado. Volver a la lista de álbumes. Abrir el mismo álbum y verificar que no exista ningún comentario.
* Ingresar a la aplicación, hacer click sobre botón coleccionista, para ver la lista de álbumes, hacer click sobre un álbum que ya tenga un comentario, llenar el campo de comentario con un texto aleatorio de 20 caracteres, dar click en el botón save, verificar que el comentario ha sido creado. Volver a la lista de álbumes. Abrir el mismo álbum y verificar que los dos comentarios existan.
* Ingresar a la aplicación, hacer click sobre botón invitado, para ver la lista de álbumes, hacer click sobre un álbum que ya tenga un comentario, llenar el campo de comentario con un texto aleatorio de 20 caracteres, dar click en el botón save, verificar que el comentario ha sido creado. Volver a la lista de álbumes. Abrir el mismo álbum y verificar que los dos comentarios existan.