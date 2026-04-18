# PokeDex - Paso a Paso del Despliegue (Azure)

En este archivo se encuentra el paso a paso detallado de como se desplego la aplicacion **Pokedex-Angular** en **Azure**, 

Links:
- [Pagina Desplegada](https://app-pokedex-prod.azurewebsites.net/)
- [SecurityHeaders](https://securityheaders.com/?q=https://app-pokedex-prod.azurewebsites.net/&followRedirects=on)

----------

## Paso 1: Cambiar la direccion de la imagenes

Un error comun cuando se hace la build es no modificar la ruta de las imagenes que viene por defecto, resultando en que las imagenes de los pokemon no son encontradas en la aplicacion. 

Para cambiar esto nos dirigimos al archivo **environment.prod.ts** en la carpeta raiz del proyecto
 
```text
pokedex-angular/
└── src/
    └── environments/
        └── environment.prod.ts	<--- Archivo a modificar
```
Dentro del archivo modificamos la variable **imagesPath**, se cambia de **'/pokedex-angular/assets/images'** a **'/assets/images'**, debido a que en el build, **assets** esta en la carpeta raiz.

## Paso 2: Compilar Pokedex-Angular

Dentro de la carpeta raiz del proyecto, hacemos la build del proyecto para poder desplegarlo en la nube
```bash
npm run build
```

La build se generar en la carpeta **dist** del la carpeta raiz del proyecto:
```text
pokedex-angular/
└── dist/
    └── pokedex-angular/ <---- Build
```


## Paso 3: Entrar a la pagina de Azure

Estando en la pagina de Azure, abrimos Cloud Shell y esperamos a que tengamos acceso. Una vez se tiene acceso, escribimos los comando presentados en los siguentes pasos.

----------

## Paso 4: Crear el grupo de recursos

```bash
az group create --name rg-pokedex-prod --location east-us

```

----------

## Paso 5: Crear el plan de App Service

```bash
az appservice plan create --name sp-pokedex-prod --resource-group rg-pokedex-prod --sku F1

```
> **Nota**: --sku es el plan que se va a elegir, siendo F1 el gratuito


----------

## Paso 6: Crear la Web App

```bash
az webapp create --name app-pokedex-prod --resource-group rg-pokedex-prod --plan sp-pokedex-prod

```

----------

## Paso 7: Crear el archivo `web.config`

Crear el archivo `web.config` dentro de la carpeta de salida del build:

```xml
<?xml version="1.0"?>
<configuration>
  <system.webServer>
    <staticContent>
      <mimeMap fileExtension=".js" mimeType="application/javascript" />
      <mimeMap fileExtension=".mjs" mimeType="application/javascript" />
    </staticContent>
    <httpProtocol>
      <customHeaders>
        <add name="Strict-Transport-Security" value="max-age=31536000; includeSubDomains" />
        <add name="X-Content-Type-Options" value="nosniff" />
        <add name="X-Frame-Options" value="DENY" />
        <add name="Referrer-Policy" value="strict-origin-when-cross-origin" />
        <add name="Content-Security-Policy" value="default-src 'self';
          script-src 'self' 'unsafe-hashes' 'sha256-<HASH_INLINE_SCRIPT>' 'sha256-<HASH_EVENT_HANDLER>';
          style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
          style-src-elem 'self' 'unsafe-inline' https://fonts.googleapis.com;
          font-src 'self' https://fonts.gstatic.com;
          img-src 'self' data: https://raw.githubusercontent.com https://pokeapi.co https://assets.pokemon.com;
          connect-src 'self' https://pokeapi.co https://beta.pokeapi.co;" />
      </customHeaders>
    </httpProtocol>
    <rewrite>
      <rules>
        <rule name="AngularRouting" stopProcessing="true">
          <match url=".*" />
          <conditions logicalGrouping="MatchAll">
            <add input="{REQUEST_FILENAME}" matchType="IsFile" negate="true" />
            <add input="{REQUEST_FILENAME}" matchType="IsDirectory" negate="true" />
          </conditions>
          <action type="Rewrite" url="/index.html" />
        </rule>
      </rules>
    </rewrite>
  </system.webServer>
</configuration>

```
>**Nota**: El archivo web.config presentado es uno de muestra, se modifica y se ajusta dependiendo de las necesidades
----------

## Paso 8: Desplegar la build


Comprimimos la build y subimos el archivo zip de la build a la terminal en la opcion Manage Files > Upload, despues se ejecuta el siguiente comando:
```bash
az webapp deploy --resource-group rg-pokedex-prod --name app-pokedex-prod --src-path ./pokedex-angular.zip --type zip
```
> **Nota**: en el --src-path, le damos la direccion del archivo zip que se ha subido (el cual se encuentra en la raiz de la consola)



## Errores comunes y soluciones

###  `You do not have permission to view this directory or page`

**Causa:** Azure no encuentra `index.html` en la raíz de `wwwroot/`.  
**Solución:** Empaquetar el zip desde dentro de la carpeta del build (ver Paso 7).

----------

###  `GET /runtime.xxxx.js 500 Internal Server Error`

**Causa:** IIS no tiene registrado el tipo MIME para archivos `.js`.  
**Solución:** Agregar la sección `<staticContent>` en el `web.config` con los MIME types de `.js` y `.mjs`.

----------

### Assets apuntan a `/nombre-proyecto/assets/` en lugar de `/assets/`

**Causa:** `--base-href` no estaba configurado al compilar, o hay rutas absolutas hardcodeadas en el CSS/SCSS.  
**Solución:** Compilar con `npm run build -- --base-href /` y buscar/reemplazar rutas hardcodeadas en el código fuente.

----------

### Errores de Content Security Policy (CSP)

#### Script inline bloqueado

```
Executing inline script violates CSP directive 'script-src'

```

**Solución:** Obtener el hash del script desde la consola del navegador y agregarlo a `script-src`:

```javascript
// Ejecutar en la consola del navegador para obtener el hash
crypto.subtle.digest('SHA-256', new TextEncoder().encode('contenido_del_script'))
  .then(b => console.log(btoa(String.fromCharCode(...new Uint8Array(b)))))

```

Luego agregar `'sha256-HASH_OBTENIDO='` a `script-src` en el `web.config`.

#### Event handler inline bloqueado (`onload="this.media='all'"`)

**Causa:** Angular genera este handler para la carga lazy de CSS.  
**Solución:** Agregar `'unsafe-hashes'` y el hash del handler a `script-src`. Obtener el hash:

```javascript
crypto.subtle.digest('SHA-256', new TextEncoder().encode("this.media='all'"))
  .then(b => console.log(btoa(String.fromCharCode(...new Uint8Array(b)))))

```

#### API externa bloqueada

```
Connecting to 'https://api.example.com' violates CSP directive 'connect-src'

```

**Solución:** Agregar el dominio de la API a `connect-src` en el `web.config`.

#### Fuente de Google bloqueada

```
Loading stylesheet 'https://fonts.googleapis.com/...' violates CSP

```

**Solución:** Agregar a `style-src` y `style-src-elem`:

```
https://fonts.googleapis.com

```

Y a `font-src`:

```
https://fonts.gstatic.com

```

#### Imágenes externas bloqueadas

```
Loading image 'https://assets.example.com/...' violates CSP directive 'img-src'

```

**Solución:** Agregar el dominio a `img-src` en el `web.config`.

----------


