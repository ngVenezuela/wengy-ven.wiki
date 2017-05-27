Bienvenidos.

Aquí se va a explicar paso a paso como configurar un ambiente de producción para probar al bot y que les simplifique la vida a los futuros colaboradores.


1. Lo primero que debemos hacer, es hacer un [fork](https://help.github.com/articles/fork-a-repo/).

    1.1 Descargamos e instalamos [NodeJS](https://nodejs.org/)
    1.2 Descargamos e instalamos [ngrok](https://ngrok.com/download)

2. Luego clonamos el fork que hicimos en nuestro repositorio, tendremos una carpeta para trabajar que se llama `wengy-ven`.

3. Ingresamos al directorio de la carpeta `wengy-ven` y ejecutamos el siguiente comando en nuestra consola:

    ```npm install```

    3.1 Adicionalmente ejecutamos estos comandos:

        npm install -g nodemon eslint eslint-config-airbnb

        npm install -g eslint-plugin-import eslint-plugin-jsx-a11y eslint-plugin-react

4. Creamos un nuevo archivo en la carpeta `config` llamado `config.js`.

    4.1 Copiamos el contenido del archivo `config.sample.js` al archivo nuevo que creamos: `config.js`

5. Creamos un bot de telegram para hacer pruebas, siguiendo los pasos [acá descritos](https://core.telegram.org/bots#3-how-do-i-create-a-bot)

    5.1 Al crear el bot, este nos dará un token de acceso, éste, lo utilizamos para colocarlo en el key 
    `telegramToken` del objeto 
    config en `config.js`.
    Asimismo,colocamos tambien el nombre del bot (el que termina en bot) en el key botUsername, y configuramos el 
    puerto de escucha de nuestro servidor (con **ngrok**) (más adelante se explica esto) de tal manera de 
    que nos quedaría algo así:

    ```
        const config = {
          telegramToken: '392483209:AAHnpq6UcN4mBirX_ze3dGU_mcZkgva-OLA',
          botUsername: 'LeoTestsBot',
          server: {
            url: 'MY_HTTPS_SERVER', // ej: 'https://9c386d7d.ngrok.io'
            port: 9000 // puede ser cualquier puerto que esté libre, va a ser el puerto que utilicemos con nuestro mini-servidor en express
          },
          ...
        }
    ```
    5.2 [Creamos un grupo](https://telegram.org/faq#q-how-do-i-create-a-group) en telegram, para hacer pruebas.

    5.3 Luego de crear el bot y el grupo, vamos al perfil del bot y lo agregamos al grupo de pruebas que acabamos 
    de crear, como se indica en la siguiente imagen:

    ![Agregar bot a un grupo](https://raw.githubusercontent.com/ngVenezuela/wengy-ven/master/images/add-bot-to-group.jpg)

6. Iniciamos `ngrok`, colocándonos en el directorio donde lo descargamos y descomprimimos con el siguiente comando:

    `./ngrok http 80`

    Nota: Lo que básicamente estamos haciendo es _diciéndole_ a Telegram que cuando haya un *update* en nuestro 
    grupo, le envíe una petición http a nuestro servidor en *ngrok*, que a la vez la redirecciona a nuestro 
    entorno local, y la podemos escuchar con express, más adelante.

    Debería verse algo como esto:

    ![ngrok](http://i.imgur.com/nXer9FM.png)

7. A partir de aquí, tendremos que obtener el `groupId` para configurarlo en nuestro archivo de configuración (config.js), vamos a nuestro grupo y ejecutamos el siguiente comando:

    ```/groupId```

Y obtendremos una respuesta como la siguiente:

    ![comando](http://i.imgur.com/zqDXCKl.png)








