Welcome to the fbcmd4j wiki!

**Acerca de 👍 **

fbcmd4j es un Cliente de comando en línea realizado por Miguel Tolentino el cual utiliza la libreria facebook 4j con diversos métodos y funciones, como lo son:

Obtener el NewsFeed del usuario que ejecuta la aplicación con la posibilidad de guardar las últimas N
publicaciones en un archivo de texto.

Obtener el Wall del usuario que ejecuta la aplicación con la posibilidad de guardar las últimas N publicaciones en
un archivo de texto.

Publicar un estado en el Wall del usuario que ejecuta la aplicación.

Publicar un Link en el Wall del usuario que ejecuta la aplicación.

**Proyecto**:![](https://ibb.co/zVb7nhK)

**Clases**

Variables

Logger login log4j
String CON_D Configuración carpeta
String CON_A Configuración archivo
userId   Id de usuario
Int op    variable para seleccionar el caso a utilizar

Métodos

Properties load configFile
save Properties   guardar configuraciónes
printPost      Mostrar post
postStatus     Actualizar post
savePostToFile Almacenar la información del post en ela rchivo
getFeed    obtener el feed
GetPost    Obtener el post
ResponseList  

Guía

**Configuración de Aplicacion**

Verificar que se tiene la versión de Java más reciente

(En mi caso)

Trabajar en Eclipse
Importar Archivo
Seleccionar carpeta en donde se va a almacenar

Realizar conexion de comando Facebook y computadora mediante la terminal

Para poder crear un Jar ejecutable este debe compilar sin errores
Seleccionar la carpeta del proyecto
Oprimir Exportar
Seleccionar Java Executable
Seleccionar a qué direccion de memoria se va a guardar
Exportar

