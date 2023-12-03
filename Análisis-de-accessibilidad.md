## Internacionalización (I18N)

A continuación, se presentan algunas vistas en los diferentes idiomas que se trabajaron funcionando con la internacionalización de Android para los diferentes strings que se usan en la aplicación.

> [!IMPORTANT]
> Se usaron únicamente dos lenguajes. Español por defecto e Inglés

> [!NOTE]
> Para probar la i18n en un dispositivo, es necesario cambiar el lenguaje del sistema operativo y la aplicación cambiará el idioma automáticamente de la misma forma que lo hace Android.

![Home - en](https://github.com/caromerom1/Vinilos-MISO202315/assets/123770672/4e4d2a4f-6121-402e-aee3-df58368f3ce5)

![Home](https://github.com/caromerom1/Vinilos-MISO202315/assets/123770672/6193f8da-1147-4cb9-a1bf-2dba3c5dad29)

![Navigation Drawer - en](https://github.com/caromerom1/Vinilos-MISO202315/assets/123770672/cecdec31-454a-485b-9d91-671d0bd543eb)

![Navigation Drawer](https://github.com/caromerom1/Vinilos-MISO202315/assets/123770672/d9d99399-4b8c-44b1-a8e0-36c88926c983)

![Album Detail - en](https://github.com/caromerom1/Vinilos-MISO202315/assets/123770672/aee76a43-f6f6-4afb-9cf3-52afb7534667)

![Album Detail](https://github.com/caromerom1/Vinilos-MISO202315/assets/123770672/e0585659-ef69-4ce0-b976-526a081941b0)

> [!NOTE]
> Puede observarse que la información que se obtiene de la API conserva el idioma en que se ingresó, esto no se modifica puesto que es una fuente de datos externa a la aplicación.

![Create Album - en](https://github.com/caromerom1/Vinilos-MISO202315/assets/123770672/9ae8f3d7-c63e-4fae-a579-b6011ce72e6a)

![Create Album](https://github.com/caromerom1/Vinilos-MISO202315/assets/123770672/5343622d-6853-463c-803e-39ded555f02d)

## Prueba de Accesibilidad con Accessibility Scanner

A continuación, se presenta el informe obtenido del `Accessibility Scanner` de Google para la aplicación. La herramienta tomó 12 pantallazos en los cuales algunos repitió las vistas que se habían analizado siendo esta la razón por la cual se omitieron algunos.

![1](https://github.com/caromerom1/Vinilos-MISO202315/assets/123770672/7fe2bf46-77c0-4a28-9681-f97ea55d2516)

> No se obtiene ninguna recomendación de la herramienta

![2](https://github.com/caromerom1/Vinilos-MISO202315/assets/123770672/f0ca84a0-107b-409a-83a0-84fbfc55e3c4)
> Se obtuvieron 7 recomendaciones. Sin embargo, todas fueron en relación al texto que existe en las imágenes de las portadas de los vinilos. Por esta razón, se omiten y no se realiza cambio alguno en la aplicación.


> [!NOTE]
> Las recomendaciones obtenidas tenían el nombre `Unexposed Text`

![3](https://github.com/caromerom1/Vinilos-MISO202315/assets/123770672/4fbd856b-5118-4823-a6e1-5935df4a9b38)

> Se observan dos recomendaciones de contraste de texto. Sin embargo, uno de estos se ignora por ser un elemento nativo del sistema el cual debe poseer una gran variedad de pruebas de parte del equipo de Android

![3 1](https://github.com/caromerom1/Vinilos-MISO202315/assets/123770672/379d7426-b003-4844-9e9e-1c66c62e6155)

> Se observa la recomendación de contraste de texto en las estrellas pero se ignora al considerarse estas como imágenes.


![6](https://github.com/caromerom1/Vinilos-MISO202315/assets/123770672/3ec3ad66-6142-46ea-8cdc-b33b16f27873)

> Se observa una recomendación de contraste de texto y esta se ignora por ser un elemento nativo del sistema el cual debe poseer una gran variedad de pruebas de parte del equipo de Android

![9](https://github.com/caromerom1/Vinilos-MISO202315/assets/123770672/fa9065c4-5240-459d-959d-db565f61031f)

> Se observa una recomendación de texto no expuesto para la palabra de salsa que puede mostrarse por ser un elemento dropdown que no siempre se observa en el sistema. Razón por la cual se ignora esta recomendación

![11](https://github.com/caromerom1/Vinilos-MISO202315/assets/123770672/1a815686-244f-4145-b78d-36e081761e6f)

> Se observa una recomendación de texto no expuesto para la palabra de Albums que puede mostrarse por ser un elemento perteneciente al navigation drawer que no siempre se observa en el sistema. Razón por la cual se ignora esta recomendación

![12](https://github.com/caromerom1/Vinilos-MISO202315/assets/123770672/182c01ca-f8b6-4d85-b9bb-7488f56df758)

> No se obtiene ninguna recomendación de la herramienta

![Category suggestions](https://github.com/caromerom1/Vinilos-MISO202315/assets/123770672/a94a90fd-fbdd-4b3e-be4a-6ef071b37598)

Se puede concluir del análisis de accesibilidad de la aplicación que se tuvo muy presente desde el diseño y desarrollo de la aplicación que cada componente cumpliera estándares de accesibilidad para así no tener que realizar cambios en esta con relación a accesibilidad


## Análisis estático con Android Studio

![Static analysis](https://github.com/caromerom1/Vinilos-MISO202315/assets/123770672/f96051a6-ac3a-4ad1-bef2-fbedab312b03)

> No se obtiene ninguna recomendación de la herramienta respecto a los cambios necesarios en accesibilidad