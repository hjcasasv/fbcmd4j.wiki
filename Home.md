## Tabla de contenidos
* [Acerca de](#acerca-de)
* [Proyecto](#proyecto)
* [Guías](#gu%C3%ADas)

## Acerca de
**fbcmd4j** es un cliente de Facebook en línea de comando desarrollado por Hector Casas con fines educativos para la materia de Computación en Java.

Se utilizo la libreria Facebook4j para realizar la conexion con el API de Facebook en java y Log4j 2 para la creacion de los Logs sobre los errores y/o excepciones que tenga la aplicacion.

## Proyecto
### Diagrama de flujo
Debido a que tuve varios problemas al importar mi diagrama de flujo al wiki, dejare un enlace que los dirigiria al diagrama de flujo ubicado en mi dropbox
[Clic aqui para ver el diagrama de flujo](https://photos-6.dropbox.com/t/2/AADoIxu2B-3_INkTwcL1byRyzgaDq58aFPxezR7tBa0eUA/12/117846250/jpeg/32x32/1/_/1/2/evidencia%202.jpg/EOSt9VoYtNs1IAIoAg/6BT6Ebk3jUnctxnCis1BY0c-kAjxuqHEzXsVxSw2QPM?size=2048x1536&size_mode=3)

### Clases
**org.fbcmd4j.Main**  
Clase principal la cual muestra el menú para la interacción con el usuario, la cual consta de 5 opciones.
* Configurar Tokens
* News Feed
* Publicar Estado
* Publicar Link
* Salir


*Variables*
* `Logger logger` Instancia de la clase de Log4j2.
* `String CONFIG_DIR` Nombre de la carpeta de configuración.
* `String CONFIG_FILE` Nombre del archivo de configuración.

*Métodos*
* `void main(String[] args)` Método principal que se encarga de la interacción con el usuario.
* `void askToSaveFile(String fileName, ResponseList<Post> posts, Scanner scan)` Método que pregunta al usuario si desea guardar los posts obtenidos así como la cantidad a guardar.

**org.fbcmd4j.utils.Utils**  
Clase encargada de llevar a cabo la conexión con el API de Facebook.

*Variables*
* `Logger logger` Instancia de la clase de Log4j2.

*Métodos*
* `Properties loadConfigFile(String folderName, String fileName` Método que carga o inicializa las propiedades del archivo `fbcmd4j.properties`.
* `void configTokens(String folderName, String fileName, Properties props, Scanner scanner)` Método encargado de obtener el 'acces_token' para permitir la conexión con Facebook.
* `void saveProperties(String folderName, String fileName, Properties props)` Genera el archivo de configuración.
* `Facebook configFacebook(Properties props)` Método que se encarga de inicializar la conexión con Facebook utilizando las propiedades dentro del archivo de configuración.
* `void printPost(Post p)` Imprime la información de un Post.
* `void postStatus(String msg, Facebook fb)` Publica un estado por parte del usuario en Facebook.
* `void postLink(String link, Facebook fb)` Publica un link por parte del usuario en Facebook.
* `String savePostsToFile(String fileName, List<Post> posts)` Guarda la información de los Posts dentro de un archivo de texto.


## Guías
**Clonar el repositorio**  
```
git clone https://github.com/hjcasasv/fbcmd4j.git
```

**Importar a Eclipse**  
1. Dar clic en `File -> Import -> Existing Projects into Workspace`.
2. Seleccionar la carpeta raíz donde se clonó el proyecto.

**Configuración de las propiedades**  
Dentro del archivo `fbcmd4j.properties` se puede modificar la configuración de la conexión al API de Facebook
1. `oauth.appId` Id de la aplicación, generado por Facebook.
2. `oauth.appSecret` Clave secreta de la aplicación, generado por Facebook.
3. `oauth.permissions` Permisos que necesita la aplicación para acceder a cierta información de Facebook.
4. `oauth.accessToken` Token de acceso del usuario.

**Exportar .jar**  
1. Dar clic derecho al proyecto en Eclipse.
2. Seleccionar `Export -> Runnable JAR file`.

**Ejecutar .jar**  
1. Abrir la carpeta `bin`.
2. Abrir la terminal (*utilizar privilegios de administrador en Windows*).
3. Navegar a la carpeta `fbcmd4j/bin` donde se encuentra el archivo `fbcmd4j.jar`.
4. Ejecutar el comando `java -jar fbcmd4j.jar`.
