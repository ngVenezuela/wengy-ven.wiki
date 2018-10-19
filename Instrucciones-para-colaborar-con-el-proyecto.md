Bienvenidos.

Aquí se va a explicar paso a paso como configurar un ambiente de producción para probar al bot y que les simplifique la vida a los futuros colaboradores.

**Guía actualizada para version v3.2.3**


1. Lo primero que debemos hacer, es hacer un [fork](https://help.github.com/articles/fork-a-repo/).

    1.1 Descargamos e instalamos [NodeJS v7.6.0 en adelante](https://nodejs.org/)

    1.2 Descargamos e instalamos [ngrok](https://ngrok.com/download)

    1.3 Descargamos e instalamos [redis](https://redis.io/download)

2. Luego clonamos el fork que hicimos en nuestro repositorio, tendremos una carpeta para trabajar que se llama `wengy-ven`.

3. Ingresamos al directorio de la carpeta `wengy-ven` y ejecutamos el siguiente comando en nuestra consola:

    ```npm install```

4. Creamos un nuevo archivo en la carpeta `config` llamado `config.js`.

    4.1 Copiamos el contenido del archivo `config.sample.js` al archivo nuevo que creamos: `config.js`

5. Creamos un bot de telegram para hacer pruebas, siguiendo los pasos [acá descritos](https://core.telegram.org/bots#3-how-do-i-create-a-bot)

    5.1 Al crear el bot, este nos dará un token de acceso, éste, lo utilizamos para colocarlo en el key 
    `botToken` del objeto 
    config.community.telegram en `config.js`.
    Asimismo,colocamos tambien el nombre del bot (el que termina en bot) en el key `botUsername`, y configuramos el 
    puerto de escucha de nuestro servidor express de tal manera de 
    que nos quedaría algo así:

    ```
        const config = {
          community: {
            telegram: {
              link: '',
              botToken: '392483209:AAHnpq6UcN4mBirX_ze3dGU_mcZkgva-OLA',
              botUsername: 'LeoTestsBot',
              ...
            },
            ...
          },
          server: {
            url: 'MY_HTTPS_SERVER', // esta url la cambiaremos más adelante
            port: 9000 // puede ser cualquier puerto que esté libre, va a ser el puerto que utilicemos con nuestro mini-servidor en express y configurado con `ngrok`
          },
          ...
        }
    ```
    5.2 [Creamos un grupo](https://telegram.org/faq#q-how-do-i-create-a-group) en telegram, para hacer pruebas.

    5.3 Luego de crear el bot y el grupo, vamos al perfil del bot y lo agregamos al grupo de pruebas que acabamos 
    de crear, como se indica en la siguiente imagen (En la opción "Agregar a grupo" o "Add to group"):

    ![Agregar bot a un grupo](http://i.imgur.com/lyi2Dxf.png)

6. Iniciamos `ngrok` en el puerto que definimos en `config.server.port`, colocándonos en el directorio donde lo descargamos y descomprimimos con el siguiente comando:

    `./ngrok http 9000`

    Nota: Lo que básicamente estamos haciendo es _diciéndole_ a Telegram que cuando haya un *update* en nuestro 
    grupo, le envíe una petición http a nuestro servidor en *ngrok*, que a la vez la redirecciona a nuestro 
    entorno local, y la podemos escuchar con express, más adelante.

    Debería verse algo como esto:

    ![ngrok](http://i.imgur.com/nXer9FM.png)

    Editamos nuevamente nuestro archivo de configuración, para editar el `config.server.url` (La URL que está con el protocolo HTTPS) y debería estarnos quedando parecido a esto:

    ```
    const config = {
      community: {
        telegram: {
          link: '',
          botToken: '392483209:AAHnpq6UcN4mBirX_ze3dGU_mcZkgva-OLA',
          botUsername: 'LeoTestsBot',
          ...
        },
        ...
      },
      server: {
        url: 'https://6d007a90.ngrok.io',
        port: 9000
      },
      ...
    }
    ```

7. Verificamos que nuestro servidor en redis este activo con el comando  `redis-server` (esto iniciará el servidor con las opciones por defecto: 

```
url= 'redis://localhost',
port= 6379
```

Por lo tanto nuestro key `config.redisOptions` con esas opciones o cualquier otra que hubieramos configurado con [redis-server](https://redis.io/topics/config), nos quedaría el archivo de configuración algo así:

```
const config = {
  community: {
    telegram: {
      link: '',
      botToken: '392483209:AAHnpq6UcN4mBirX_ze3dGU_mcZkgva-OLA',
      botUsername: 'LeoTestsBot',
      ...
    },
    ...
  },
  server: {
    url: 'https://6d007a90.ngrok.io',
    port: 9000
  },
  redisOptions: {
    url: 'redis://localhost',
    port: 6379
  }
  ...
}
```

8. A partir de aquí, tendremos que obtener el `groupId` para configurarlo en nuestro archivo de configuración `config.js`, vamos a nuestro grupo y ejecutamos el siguiente comando:

    ```/groupId```

    Y obtendremos una respuesta como la siguiente:

    ![Comando /groupId](http://i.imgur.com/O7BnUqY.png)

    De momento nuestro archivo de configuración, debería estar quedando más o menos así:

    ```
    const config = {
      community: {
        telegram: {
          link: '',
          botToken: '392483209:AAHnpq6UcN4mBirX_ze3dGU_mcZkgva-OLA',
          botUsername: 'LeoTestsBot',
          groupId: -165387746
        },
        ...
      },
      server: {
        url: 'https://6d007a90.ngrok.io',
        port: 9000
      },
      redisOptions: {
        url: 'redis://localhost',
        port: 6379
      }
      ...
    }
    ```

9. Para correr el bot, ejecutamos: `npm run dev:watch`.
10. Hacemos nuestros cambios para nuevas características y/o bugs que se encuentren en [https://github.com/ngVenezuela/wengy-ven/issues](https://github.com/ngVenezuela/wengy-ven/issues)
11. Antes de hacer algún commit, ejecutamos `npm run lint` y `npm run test` y verificamos que no exista ningún error.

(Opcional)

Si queremos probar la integración de [api.ai](https://api.ai/), tendrás que:

1. [Crear un agente](https://docs.api.ai/docs/get-started#step-1-create-agent)
2. [Obtener token de acceso de cliente](https://docs.api.ai/docs/authentication) y colocarlo en el `config.integrations.apiAI.clientAccessToken`
3. Entrenarlo para que responda a tus pruebas

Si queremos probar la integración de Twitter, tendrás que:

1. Entrar a [Twitter Apps](https://apps.twitter.com/), iniciar sesión y crear una aplicación nueva para las pruebas.
2. [Sigue estos pasos](https://dev.twitter.com/webhooks/access-tokens) para crear tus tokens de accesos y poder colocarlo en `config.integrations.twitter`.
3. Cambiar el id de twitter al que se le desea monitorear los tuits (preferiblemente una cuenta de pruebas) en `config.integrations.twitter.id`, éste se puede obtener en: <http://gettwitterid.com/>

Si queremos probar los releases de los repositorios que estamos monitoreando (en config.integrations.githubReleases):

1. Registrarse en [Superfeedr](https://superfeedr.com)
2. Creamos una subscripción por cada release del repo que deseemos monitorear (usaremos como ejemplo el repo de angular).

    2.1. En el campo `topic url` colocamos el feed del release de angular:   https://github.com/angular/angular/releases.atom

    2.2  En el campo `subscription format` seleccionamos json (este es el formato en el que superfeedr convierte el feed)

    2.3  En el campo `suubscription webhook url` colocamos el campo que está en nuestro config, `config.server.url`
  y le damos clic al botón "Create" que crea la suscripción. De momento, superfeedr verifica estos feeds cada 15 minutos, para que se tome en cuenta al momento de hacer las pruebas.

Si queremos probar la integración de Github, tendrás que:

1. Entra con tu cuenta de github a [Generar un token](https://github.com/settings/tokens).
2. Cambiar el token generado por el que está en nuestro config `config.integrations.github.accesToken`.