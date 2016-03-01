### Interfaces
***


Splash Screen: Con el icono de nuestra aplicacion (Diseño mas atractivo). 
Menu Settings: Ventana de dialogo settings cambiada por menu settings horizontal "Drop-Left". Integrado unicamente en MainMenuScreen hasta poder hacer mas pruebas y asegurarnos de que el release a todas las pantallas es 100% fiable. 
Iconos Menu Settings: Diseño de nuevos iconos (LogOut, Action camera,edit friends).
Ventana Login: implementada. (Le hemos introducido una animacion al texto principal)
Ventana Sign Up: implementada.
Ventana Messagge:Implementada,se envian mensajes a nuestros amigos
Ventana Grid:Implementada,se muestran los gravatar de nuestros amigos 
Large_Layouts: Todas las pantallas han sido adaptadas para su correcto funcionamiento en tablets (el layout shop esta en fase de pruebas).

## Optimización
Ahora cada drawable dispone de 4 versiones para optimizar el funcionamiento (hdpi, mdpi, xhdpi, xxhdpi).

## Funcionalidad

Custom Class (FontsOverride):Permite cambiar la fuente usada en las interfaces de manera facil y rapida.
Custom Class (ProgressWheel):ProgressWheel para la SplashScreen. (Patri)
Logueo: Logueo en la nube con Parse.com añadido.
Registro: Logeo en la nube con Parse.com 
SharedPreferences: Uso de SharedPreferences para poder guardar los archivos escogidos en todo momento y poder determinar el comportamiento de algunos elementos en función de la situación.

## Pruebas

Menu Settings: Cambios continuos de activities mezclando combinaciones de settings y salida y entrada a la app continuas para verificar que el  sistema de logueo se comportan como deberian.

Loggin In/Out: Logeos y deslogeos combinados con reinicios de la App y revisiones del stack para comprobar el correcto funcionamiento del sistema.

## Recursos

Strings: Externalización de strings para facilitar la internacionalización de la aplicación en un futuro.
Signed Apk: Creada signed apk






