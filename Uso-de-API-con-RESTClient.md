Aprenderemos cómo usar las API del sistema con un cliente REST. En esta ocasión usaremos la extensión RESTClient para Firefox que entrega dicha funcionalidad [Descárgalo aquí](https://addons.mozilla.org/en-US/firefox/addon/restclient/)

Se cubren los siguientes puntos:

1. GET en endpoint sin autorización
2. POST de credenciales de logueo
3. Endpoints con autorización: uso del token

**Preparativos**

Primero poblaremos nuestra base de datos y crearemos un usuario administrador. Inicia el servicio de MongoDB escribiendo en la línea de comandos.

```console
λ mongod
```

Ahora dirígete a la raíz del proyecto y ejecuta `npm run createAdmin`, deberías ver una salida como la siguiente:
```console
λ npm run createAdmin

> users@0.0.0 createAdmin path\to\project\users
> node -r dotenv/config ./scripts/createAdmin.js

? Full name: adminName
? Email: admin@mail.com
? Password: [hidden]
? Please confirm password: [hidden]
Success, user created.
```

De la misma forma crearemos un `shadowUser`:

```console
λ npm run addShadowUser

> users@0.0.0 addShadowUser path\to\project\users
> node -r dotenv/config ./scripts/addShadowUser.js

? Email: shadow_user@mail.com
Success, email: shadow_user@mail.com
```

Si exploramos la base de datos (con [Robo3T](https://robomongo.org/) por ejemplo) notaremos que existe un administrador, una compañía a la cual pertenece y el `shadowUser` que hemos creado.

**1. GET en endpoint sin autorización**

Obtendremos a través del endpoint `/api/shadow/users/:email` el token de autorización de nuestro `shadowUser`.

De ahora en adelante necesitaremos el backend ejecutándose.

```console
λ npm run dev

> users@0.0.0 dev path\to\project\users
> node -r dotenv/config ./bin/www

[services:mongodb] 2018-5-11 20:58:21.772 - INFO: Trying to connect to MongoDB URI: mongodb://localhost:27017/testdb
[www] 2018-5-11 20:58:21.920 - INFO: Listening on port 3000
[services:mongodb] 2018-5-11 20:58:22.993 - INFO: MongoDB connected and ready.
```

Abrir RESTClient y configurarlo como en la imagen:
![apiUsage01.png](https://github.com/casgroup-dev/wikiResources/blob/master/users/apiUsage/apiUsage01.png)

Al hacer click en SEND obtendrás una respuesta como la siguiente:
![apiUsage02.png](https://github.com/casgroup-dev/wikiResources/blob/master/users/apiUsage/apiUsage02.png)

**2. POST de credenciales de logueo**

En esta ocasión veremos como entregar datos a través del BODY http y modificar el HEADER:

Le entregaremos nuestras credenciales de usuario en formato json e elegiremos POST como método. Debes reemplazar el campo `"password"` por la que tú hayas usado:
![apiUsage03.png](https://github.com/casgroup-dev/wikiResources/blob/master/users/apiUsage/apiUsage03.png)



 


