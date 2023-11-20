## Evidencia de buenas practicas de consumo de memoria
Para el catching de las imagenes utilizamos las bibliotecas que nos ofrece coil-kt .
![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/123905839/590ef184-50fc-4581-9dc2-25d212f386ff)

En cada imagen que cargamos en el aplicativo utilizamos el composable AsyncImage.

![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/123905839/fa0858d9-4cfc-4b3d-8e19-ebe6ea4b093b)

En la documentación oficial de Android se nos dice que , se hace manejo del cache para no cargar la imagen varias veces.

![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/123905839/7900b5ee-bee5-4b8a-9a6f-8d78f32c5c9e)

## Evidencia de uso de buenas prácticas para evitar ANRs

* Cada llamado a algún servicio de la aplicación esta respaldado por corrutinas.
* ![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/123905839/da276b0a-5227-4966-bcef-1b333dbc1628)
* Todas los llamados a repositorys están en un bloque try catch para manejar un estado de los componentes, LOADING, SUCCESS , ERROR.
* ![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/123905839/b72c4655-dd87-4466-84d8-7b14ea77e19c)

Esto nos permite tanto mostrar una pantalla de carga cuando se esta haciendo una petición , tanto como una pantalla de error en caso de que no se encuentre el recurso.

* ## Evidencia de buenas practicas de consumo de memoria
Para el catching de las imagenes utilizamos las bibliotecas que nos ofrece coil-kt .
![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/123905839/590ef184-50fc-4581-9dc2-25d212f386ff)

En cada imagen que cargamos en el aplicativo utilizamos el composable AsyncImage.

![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/123905839/fa0858d9-4cfc-4b3d-8e19-ebe6ea4b093b)

En la documentación oficial de Android se nos dice que , se hace manejo del cache para no cargar la imagen varias veces.

![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/123905839/7900b5ee-bee5-4b8a-9a6f-8d78f32c5c9e)

## Evidencia de uso de buenas prácticas para evitar ANRs

* Cada llamado a algún servicio de la aplicación esta respaldado por corrutinas.
* ![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/123905839/da276b0a-5227-4966-bcef-1b333dbc1628)
* Todas los llamados a repositorys están en un bloque try catch para manejar un estado de los componentes, LOADING, SUCCESS , ERROR.
* ![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/123905839/b72c4655-dd87-4466-84d8-7b14ea77e19c)

Esto nos permite tanto mostrar una pantalla de carga cuando se esta haciendo una petición , tanto como una pantalla de error en caso de que no se encuentre el recurso.

* ![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/123905839/da276b0a-5227-4966-bcef-1b333dbc1628)
* ![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/123905839/f390c8bd-0e4c-4866-8fe2-0b4c7f721fd9)


## Diagrama de arquitectura
> NOTA: Se añaden las clases para desacoplar el Servicio de la libreria retrofit para ello crean las clases VinylsApiServiceImpl y VinylsApiServiceAdapter, de acuerdo a la reunión con el tutor.
Url de Draw.io https://drive.google.com/file/d/1RvCFzWjVyPyBKlQugZ1hkrJW5Z_GdfD2/view?usp=sharing

![image](https://github.com/caromerom1/Vinilos-MISO202315/assets/123905839/9ad6390a-e074-4ae6-962b-4b607725945c)

## Diagrama de contexto

![Diagrama de contexto](https://github.com/caromerom1/Vinilos-MISO202315/assets/124009521/9f39f72c-4d59-4f58-9380-a50ae2202b98)


## Modelo de datos

![Modelo de datos](https://github.com/caromerom1/Vinilos-MISO202315/assets/124009521/4fa4fa3c-2000-4713-b995-ecea6690701c)

## Modelo de GUI

![Modelo de GUI](https://github.com/caromerom1/Vinilos-MISO202315/assets/124009521/6a333c41-1aef-4e4a-afbe-180cd0d0c581)