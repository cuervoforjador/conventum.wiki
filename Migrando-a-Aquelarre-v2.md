## Nuevo ID de sistema.
El nuevo id del sistema ha cambiado de **conventum** a **aquelarre**. Para FoundryVTT, un cambio de id supone un sistema distinto. Eso significa que si tenías una partida o algún mundo preparado en el sistema anterior tendrás que migrarlo al nuevo sistema.

Pero no te preocupes. Es realmente sencillo.

## Descargar e instalar el nuevo sistema

A través de FoundryVTT podrás instalar el nuevo sistema.

![image](https://github.com/cuervoforjador/conventum/assets/77968758/1076a3ba-3303-4fe5-b3fd-fc03bf9d9875)


Buscalo como **Aquelarre** e instalaló a través del botón **Install**.

![image](https://github.com/cuervoforjador/conventum/assets/77968758/3c9bc95c-674f-4e21-b7d8-22f59a2245be)

## Cambiando el id de la partida

Una vez instales el sistema, accede a la sección de Mundos.

![image](https://github.com/cuervoforjador/conventum/assets/77968758/2dc25079-0a05-4cbf-97f5-3681f494a0f2)

Verás que tus partidas anteriores no son compatibles con el nuevo sistema. Esto se debe a que "apuntan" al viejo sistema.
 
![image](https://github.com/cuervoforjador/conventum/assets/77968758/7c9bdd80-a84d-41ac-8aff-b9975074684c)
![image](https://github.com/cuervoforjador/conventum/assets/77968758/ccff8d23-0b6d-4901-b6b9-4a8d07a5740c)

Tendrás que acceder a la carpeta local de mundos.

Si tu instancia de Foundry es local, la vía mas rapida de hacerlo es abriendo FoundryVTT y a continuación pulsando botón derecho con el ratón. 

En el desplegable que verás, puedes acceder a la carpeta de usuario a través de la opción Browser User Data.

![image](https://github.com/cuervoforjador/conventum/assets/77968758/9825a02c-8019-4d41-a4f2-909704decba3)

Accede a la carpeta de tu mundo.
Por ejemplo, para el mundo que se llama **Test** la carpeta será: 

**AppData\Local\FoundryVTT\Data\worlds\test**

En ella encontrarás el archivo de configuración world.json

![image](https://github.com/cuervoforjador/conventum/assets/77968758/46fd4494-ad0c-4fe3-b97e-f3bd8bb3c759)


Abre este archivo y cambiale el literal de **conventum** por **aquelarre**. (En minúsculas)

![image](https://github.com/cuervoforjador/conventum/assets/77968758/da0d37c7-85f7-442a-830c-e022158a15c7)

Cuando accedas a FoundryVTT verás que el mundo ha cambiado el id por el de **aquelarre.**

![image](https://github.com/cuervoforjador/conventum/assets/77968758/3b512593-ccf1-47b7-af9f-fee43bcc892f)




## Actualizando Items y Personajes.

Por último, necesitarás actualizar tanto items como Personajes. Esto se hace por macros.
Cierra todas las fichas y pantallas que tengas abiertas.

Abre la barra de macros en la parte inferior de la pantalla de juego.

![image](https://github.com/cuervoforjador/conventum/assets/77968758/1d268fed-1126-4a26-9835-1f91f08adc70)


Lanza la macro "fromConventum"

![image](https://github.com/cuervoforjador/conventum/assets/77968758/18c84c7c-12d2-464c-b517-0150e679d414)

![image](https://github.com/cuervoforjador/conventum/assets/77968758/c8934156-312a-4f81-a078-b01355cdfcac)


Espera unos segundos Y a continuación haz lo mismo para la macro "resetActions"

![image](https://github.com/cuervoforjador/conventum/assets/77968758/2bdd88eb-daef-4612-a07f-edae44e2b05f)

![image](https://github.com/cuervoforjador/conventum/assets/77968758/a2105259-182b-4e28-b148-f83e58fd4aa8)

Espera unos segundos...

Abre la ficha de cualquiera de tus personajes y accede a la sección de Acciones.
Si todo ha ido bien, deberías de ver lo siguiente.

![image](https://github.com/cuervoforjador/conventum/assets/77968758/11f2a5fc-fb14-489b-8913-dcbe90c9772f)





