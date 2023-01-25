# Web Api con ASP.NET CORE 6
## Sobre Web API
### Métodos HTTP
* GET - Obtiene el/los recurso(s) del servidor.
* POST - Registra el/los recurso(s) en el servidor.
* PUT - Actualiza el/los recurso(s) en el servidor.
* DELETE - Eliminar el/los recurso(s) en el servidor.
### Estructura de una petición
* Método HTTP - URI - Protocolo HTTP
* GET - /api/autor - HTTP/1.1
* POST - /api/autor/save - HTTP/1.1

![Captura de pantalla 2023-01-13 143827](https://user-images.githubusercontent.com/70674603/212405372-590c1a54-961b-471f-ab51-a24e14bb827a.png)

### Códigos de estado.
![image](https://user-images.githubusercontent.com/70674603/212410062-bd21916e-6282-4363-9492-c71c4bde6465.png)

* https://developer.mozilla.org/es/docs/Web/HTTP/Status

### Controladores y Acciones.
![image](https://user-images.githubusercontent.com/70674603/212999646-52c0369a-b616-4f87-b090-c7d389255470.png)
> Los Endpoints no deben tener la misma ruta y a la vez ser del mismo tipo.

### Tipos de Dato de Retorno.
* Específico.
* ActionResult.
* IAciontResult.

### Programación Asíncrona.
![image](https://user-images.githubusercontent.com/70674603/213058583-528fe706-6d4b-4bfd-b18f-042b4480d23b.png)

![image](https://user-images.githubusercontent.com/70674603/213058940-30a4610d-2314-4b44-8fc8-69cf55b7b3b7.png)

![image](https://user-images.githubusercontent.com/70674603/213059363-9fdbe1aa-4e14-4605-bffb-eb914f3627ee.png)

> [Programación asíncrona.](https://buom.store/programacion-asincrona-conceptos-y-cuando-usar/)

### Model Binding
* Mapeo de datos. Por ejemplo `{id:int}/{param2?}` con `int id, string param2`, tal y como se muestra en el siguiente método.

  ![image](https://user-images.githubusercontent.com/70674603/213495014-b5cd66e0-3f16-4afd-980d-1d210a8bec34.png)

* [FromRoute] : Indica que el parámetro se recibe desde la ruta en la url de la petición.

  ![image](https://user-images.githubusercontent.com/70674603/213497033-505913cb-6e61-4788-98ca-ef3a40170dcd.png)

* [FromBody] : Indica que el parámetro se recibe desde el cuerpo de la petición.

  ![image](https://user-images.githubusercontent.com/70674603/213497191-1352dfa4-c083-4602-9589-2cb5845fb604.png)

* [FromHeader] : Indica que el parámetro se recibe desde la cabecera de la petición.
  
  ![image](https://user-images.githubusercontent.com/70674603/213503704-5bff406d-da90-44db-b714-ad84085e1753.png)
  
  ![image](https://user-images.githubusercontent.com/70674603/213503373-50b482ea-0576-4105-a960-60ef5da95deb.png)

### Tiempo de vida de los servicios.
* Transient, crea una nueva instancia de la clase.
* Scoped, usa la misma instancia en el mismo contexto http.
* Singleton, usa la misma instancia, aunque el contexto http sea distinto.
> Diferencias, [link](https://www.c-sharpcorner.com/article/differences-between-scoped-transient-and-singleton-service/)

> Cuando usar, [link](https://blog.almarag.com/scoped-vs-singleton-vs-transient-cual-usar/)

### Logger
* Existen tipos de mensajes en log, los siguientes están ordenador de mayor a menor severidad.
![image](https://user-images.githubusercontent.com/70674603/214093983-ca889af6-4d5f-45e0-a908-c4fdde79702b.png)

* La configuración sobre estos mensajes se realiza en el archivo "appsettings.Development.json".
![image](https://user-images.githubusercontent.com/70674603/214095037-60fdde5b-bd54-4f20-80ab-3a4531c84605.png)

* Logger en middleware personalizado, clase "Startup.cs".
![image](https://user-images.githubusercontent.com/70674603/214103965-a6a21b91-cbf1-4e46-860f-2fbfa0928fc8.png)

* Clase "Program.cs".
![image](https://user-images.githubusercontent.com/70674603/214103789-8372dba8-7912-4b7f-a246-2c2680483c14.png)

* En el archivo "appsettings.Development.json" agregar el siguiente código `"WebAPI": "Information",`.
![image](https://user-images.githubusercontent.com/70674603/214104249-c54429f8-86a3-41e8-94c5-4c4c2a12a5e5.png)

## Primer Proyecto
* [Creando Web API.](https://github.com/Space-18/Web_Api-ASP.NET_CORE-6-/wiki/001.-Creando-primer-proyecto-Web-Api.)
* [Ejecutando Web API.](https://github.com/Space-18/Web_Api-ASP.NET_CORE-6-/wiki/002.-Ejecutando-primer-proyecto.)
* [Usando el Debugger.](https://github.com/Space-18/Web_Api-ASP.NET_CORE-6-/wiki/003.-Uso-del-debugger.)
* [Clase Startup.cs](https://github.com/Space-18/Web_Api-ASP.NET_CORE-6-/wiki/004.-Configurando-la-clase-Startup.)
* [Base de datos.](https://github.com/Space-18/Web_Api-ASP.NET_CORE-6-/wiki/005.-Creando-base-de-datos-(SQL-Server).)
* [Métodos Get y Post.](https://github.com/Space-18/Web_Api-ASP.NET_CORE-6-/wiki/006.-Get-y-Post.)
* [Métodos Put y Delete.](https://github.com/Space-18/Web_Api-ASP.NET_CORE-6-/wiki/007.-Put-y-Delete.)
* [Relacion entre entidades.](https://github.com/Space-18/Web_Api-ASP.NET_CORE-6-/wiki/008.-Relaci%C3%B3n-entre-entidades.)
* [Validaciones.](https://github.com/Space-18/Web_Api-ASP.NET_CORE-6-/wiki/009.-Validaciones.)
* [Filtros.](https://github.com/Space-18/Web_Api-ASP.NET_CORE-6-/wiki/010.-Filtros)
* [AutoMapper y DTO.](https://github.com/Space-18/Web_Api-ASP.NET_CORE-6-/wiki/011.-AutoMapper-y-DTO.)