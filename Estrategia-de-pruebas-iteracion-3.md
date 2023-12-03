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
6 semanas, de lunes a sábado **(24 de octubre del 2023 al 3 de diciembre del 2023)**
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
Andrés Lombo | Se concentrara en   las funcionalidades 1,2 para   el sprint 1 | Desarrollo de pruebas E2E para verificar navegación de   lista de albumes y detalle de albumes funciona | 8 | 1 | 16 | Finalizado
Juan Jiménez | Se concentrara en la   funcionalidades 1,2 para   el sprint 1 | Pruebas de navegación para corroborar que muestren la   información correcta | 8 | 1 | 16 | Finalizado
Camilo Romero | Se   concentrará en las funcionalidades 3,4 para el sprint 2 | Desarrollo de pruebas E2E para verificar navegación de   lista de artistas y detalle de artistas funciona | 8 | 2 | 16 | Finalizado
Juan José Montenegro | Se   concentrará en las funcionalidades 3,4 para el sprint 2 | Pruebas de navegación para corroborar que muestren la   información correcta | 8 | 2 | 16 | Finalizado
Andrés Lombo | Se   concentrará en la funcionalidad 5 para el sprint 2 | Pruebas de navegación para corroborar que muestren la   información correcta | 4 | 2 | 8 | Finalizado
Juan   Jiménez | Se   concentrará en la funcionalidad 5 y 6 para el sprint 3 | Desarrollo de pruebas E2E para verificar navegación de   lista de coleccionistas y detalle de coleccionistas funciona | 4 | 3 | 8 | Finalizado
Andrés   Lombo | Se   concentrará en la funcionalidad 5 y 6 para el sprint 3 | Pruebas de navegación para corroborar que muestren la   información correcta | 4 | 3 | 8 | Finalizado
Camilo   Romero | Se   concentrará en la funcionalidad 7 para el sprint 3 | Desarrollo de pruebas E2E para verificar creación de   álbum | 8 | 3 | 16 | Finalizado
Juan José Montenegro | Se   concentrará en la funcionalidad 8 para el sprint 3 | Desarrollo de pruebas E2E para verificar asociación de   tracks con un álbum | 8 | 3 | 16 |Finalizado
Juan   Jiménez | Se   concentrará en la funcionalidad 8 para el sprint 3 | Pruebas de navegación para corroborar que muestren la   información correcta | 4 | 3 | 8 |Finalizado
Andrés   Lombo | Se   concentrará en la funcionalidad 8 para el sprint 3 | Pruebas de navegación para corroborar que muestren la   información correcta | 4 | 3 | 8 | Finalizado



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
|Consultar la información detallada de un coleccionista| Prueba de viewModel   |_Exitoso_|
|Consultar la información detallada de un coleccionista| Prueba e2e de caja negra con uiautomator   | _Exitoso_|
|Crear Álbum| Prueba de viewModel  |_Exitoso_ |
|Crear Álbum|  Prueba e2e de caja negra con uiautomator   |_Exitoso_ |
|Comentar Álbum| Prueba de viewModel   |_Exitoso_ |
| Comentar Álbum| Prueba e2e de caja negra con uiautomator   |_Exitoso_|
| Repositorio Álbum | Pruebas unitarias  |_Exitoso_|
| Repositorio Coleccionista | Pruebas unitarias  |_Exitoso_|
| Repositorio Artista | Pruebas unitarias  |_Exitoso_|

### Profiling



#### Samsung A3 2016 (Android 7.0)

### Profiling Iteración 2

![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/124220935/bce48a17-8109-4ab0-bfb6-cbea5c94ec08)

### Profiling Iteración 3

![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/124220935/7613856d-7129-4b94-a7af-1049d3ce7cf5)

Realizando una comparación del profiling de esta iteración, se puede observar que la aplicación consumió más memoria, esto, debido a que se realizó la prueba incluyendo las funcionalidades desarrolladas en esta iteración. Es por esto que si se compara con el perfilamiento de la iteración pasada, se duplica el uso de memoria, mientras que el procesamiento se mantuvo inferior al 50% de la capacidad del dispositivo, y con picos eventuales que se producen durante el fetching de datos y el renderizado de listas. En este dispositivo en particular, se puede evidenciar que no es posible capturar las obturaciones en la pantalla, debido a que la versión del OS no es compatible con esa caracteristica a la hora de realizar la depuración.


#### Motorola One Vision (Android 11)

##### Profiling Iteración 2

![Profiling - Iteración 2](https://github.com/caromerom1/Vinilos-MISO202315/assets/123770672/97a2d2d5-9f37-44c0-a502-942f8c3620bb)

##### Profiling Iteración 3

![Profiling - Iteración 3](https://github.com/caromerom1/Vinilos-MISO202315/assets/123770672/23d96c2e-f3c9-45a8-ae98-c0e6c1af416a)

Realizando la comparación entre los perfilamientos de la segunda y la tercera iteración, encontramos que en esta ultima iteración se aumentó 
considerablemente el uso de memoria, sin embargo, puede observarse que el incremento es progresivo. Esto se debe principalmente a que se están renderizando más imágenes ya que existen mas registros en la API y por ende hay que renderizar más imágenes. Adicionalmente, la libreria que se usa para el renderizado de las imágenes asíncronas (Coil), realiza caché de estas y este se guarda en la memoria del dispositivo.


#### Oppo a54 (Android 11)

### Profiling Iteración 2

![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/124220935/61c74243-314b-4eab-81b8-d915cb47b802)

### Profiling Iteración 3

![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/124220935/41a3f312-3978-4c00-ac0e-3cbf08b96691)


Realizando la comparación entre los perfilamientos de la iteración 2 y la iteración 3, podemos encontrar que hubo una variación curioza en el uso de la memoria, algo muy similar a lo que sucedió con el dispositivo anterior, en este dispositivo tambien tenemos un uso elevado de memoria, sim embargo, para esta iteración donde se implementaron las 8 funcionalidades completas, se hace un uso más exigente del fetching de datos, y a su ves una mayor renderización de elementos, ya que se ingresaron más registros a la base de datos de la aplicación.

### Vivo v21 (Android 13)

![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/124220935/ee4cd40c-eec2-4809-aaeb-c3b6352a99e1)

Por último, tenemos este dispositivo, el cual es nuevo para esta iteración en el cual se realizó el profiling, y se encontró un uso de memoria mas constante, sin embargo, poco a poco va aumentando, esto es algo que se ve en los dispositivos anteriores, y sucede por el fetching y renderizado de los elementos. por otro lado, la cpu se ve realmente holgada, y tiene ciertos picos que no superan ni el 40% de uso.


## 5. Funcionalidades y escenarios de prueba

**Consultar información detallada de un coleccionista:**
* Ingresar a la aplicación, hacer click sobre botón coleccionista para ver la lista de los coleccionista, seleccionar un coleccionista al azar y verificar la consistencia de los datos.
* Ingresar a la aplicación, hacer click sobre botón invitado para ver la lista de los coleccionista, seleccionar un coleccionista al azar y verificar la consistencia de los datos.
* Ingresar a la aplicación, hacer click sobre botón coleccionista, hacer click al botón de menú y finalmente hacer click al botón coleccionistas. Al encontrar la lista de coleccionistas verificar que exista la imagen asociada y el nombre. Hacer click sobre un coleccionista y acceder a su detalle. Devolverse a la lista para verificar que todos los elementos poseen su imagen y nombre.
* Ingresar a la aplicación, hacer click sobre botón invitado, hacer click al botón de menú y finalmente hacer click al botón coleccionistas. Al encontrar la lista de coleccionistas verificar que exista la imagen asociada y el nombre. Hacer click sobre un coleccionista y acceder a su detalle. Devolverse a la lista para verificar que todos los elementos poseen su imagen y nombre.
* Ingresar a la aplicación, hacer click sobre botón coleccionista, acceder al detalle de un álbum, dar click sobre el botón de menú, acceder a la lista de coleccionistas, verificar que cada coleccionista tenga su nombre e imagen asociados. Dar click sobre un coleccionista para ver su detalle, dar click sobre el botón de menú y verificar que se encuentren ordenados con su imagen y nombre respectivo.
* Ingresar a la aplicación, hacer click sobre botón invitado, acceder al detalle de un álbum, dar click sobre el botón de menú, acceder a la lista de coleccionistas, verificar que cada coleccionista tenga su nombre e imagen asociados. Dar click sobre un coleccionista para ver su detalle, dar click sobre el botón de menú y verificar que se encuentren ordenados con su imagen y nombre respectivo.

**Crear un álbum**
* Ingresar a la aplicación, hacer click sobre botón coleccionista, dar click al botón de menú para ver la lista de los álbumes y hacer click en el ícono de agregar, llenar los campos nombre con un texto random de 10 caracteres, descripción con un texto random de 20 caracteres, seleccionar una fecha aleatoria, y agregar un texto aleatorio en género de 10 caracteres, dar click en save.
* Ingresar a la aplicación, hacer click sobre botón invitado, dar click al botón de menú para ver la lista de los álbumes y hacer click en el ícono de agregar, llenar los campos nombre con un texto random de 10 caracteres, descripción con un texto random de 20 caracteres, seleccionar una fecha aleatoria, y agregar un texto aleatorio en género de 10 caracteres, dar click en save.
* Ingresar a la aplicación, hacer click sobre botón coleccionista, dar click al botón de menú para ver la lista de los álbumes y hacer click en el ícono de agregar, llenar los campos nombre con un texto random de 10 caracteres, descripción dejarla vacía, seleccionar una fecha aleatoria, y agregar un texto aleatorio en género de 10 caracteres, dar click en save.
* Ingresar a la aplicación, hacer click sobre botón invitado, dar click al botón de menú para ver la lista de los álbumes y hacer click en el ícono de agregar, llenar los campos nombre con un texto random de 10 caracteres, descripción dejarla vacía, seleccionar una fecha aleatoria, y agregar un texto aleatorio en género de 10 caracteres, dar click en save.
* Ingresar a la aplicación, hacer click sobre botón coleccionista, dar click al botón de menú para ver la lista de los álbumes y hacer click en el ícono de agregar, campo nombre vacío, descripción con un texto random de 200 caracteres, seleccionar una fecha aleatoria, y agregar un texto aleatorio en género de 10 caracteres, dar click en save.
* Ingresar a la aplicación, hacer click sobre botón invitado, dar click al botón de menú para ver la lista de los álbumes y hacer click en el ícono de agregar, campo nombre vacío, descripción con un texto random de 200 caracteres, seleccionar una fecha aleatoria, y agregar un texto aleatorio en género de 10 caracteres, dar click en save.
* Ingresar a la aplicación, hacer click sobre botón coleccionista, dar click al botón de menú para ver la lista de los álbumes y hacer click en el ícono de agregar, dejar todos los campos vacíos, darle click en save, dar cancelar, volver a seleccionar el ícono de agregar, llenar los campos nombre con un texto random de 10 caracteres, descripción con un texto random de 20 caracteres, seleccionar una fecha aleatoria, y agregar un texto aleatorio en género de 10 caracteres, dar click en save.
* Ingresar a la aplicación, hacer click sobre botón invitado, dar click al botón de menú para ver la lista de los álbumes y hacer click en el ícono de agregar, dejar todos los campos vacíos, darle click en save, dar cancelar, volver a seleccionar el ícono de agregar, llenar los campos nombre con un texto random de 10 caracteres, descripción con un texto random de 20 caracteres, seleccionar una fecha aleatoria, y agregar un texto aleatorio en género de 10 caracteres, dar click en save.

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


