# Tabla de Contenido
### Introducción---------------------------------------------------------------------------------------4
### Objetivos------------------------------------------------------------------------------------------4
### SPRINT 1: Diseño, codificación y validación del Login del Sistema----------------------------5
### Product Backlog----------------------------------------------------------------------------------5
### Sprint Plannig-------------------------------------------------------------------------------------6
### Sprint Backlog------------------------------------------------------------------------------------6
### Seguridad de App con sesiones en PHP y encriptación de datos.-----------------------------7
### Diseño de login y bases de datos----------------------------------------------------------------8
### Diseño de tablas con campos y atributos-------------------------------------------------------10
### Procedimientos y funciones.---------------------------------------------------------------------14
### Creación del proyecto en visual Studio controlando las versiones con git--------------------15
### SPRINT 2: Configuración de ambiente remoto Github y Heroku	-----------------------------23
### Product Backlog----------------------------------------------------------------------------------23
###  Sprint Plannig------------------------------------------------------------------------------------24
### Sprint Backlog------------------------------------------------------------------------------------24
### Creación del entorno remoto--------------------------------------------------------------------25
### Conclusión----------------------------------------------------------------------------------------32


# Lista de Figuras 
* ### Ilustración 1: Historia de Usuario---------------------------------------------------------7
* ### Ilustración 2encriptación------------------------------------------------------------------7
* ### Ilustración 3 seguridad de datos----------------------------------------------------------7
* ### Ilustración 4 inicio de sesión--------------------------------------------------------------8
* ### Ilustración 5 Registro Login---------------------------------------------------------------8
* ### Ilustración 6 codificacion login-----------------------------------------------------------9
* ### Ilustración 7 Validacion de datos---------------------------------------------------------9
* ### Ilustración 8 codificación de registro----------------------------------------------------9
* ### Ilustración 9 Validacion de registro------------------------------------------------------10
* ### Ilustración 10 conexión a base de datos-------------------------------------------------10
* ### Ilustración 11 diseño de base de datos--------------------------------------------------11
* ### Ilustración 12 Tablas de base de datos--------------------------------------------------11
* ### Ilustración 13 tabla propietario----------------------------------------------------------11
* ### Ilustración 14 tablas inmuebles----------------------------------------------------------12
* ### Ilustración 15 tabla inquilinos------------------------------------------------------------12
* ### Ilustración 16 tabla contrato--------------------------------------------------------------12
* ### Ilustración 17 tabla alquiler---------------------------------------------------------------13
* ### Ilustración 18 tabla pagos-----------------------------------------------------------------13
* ### Ilustración 19 tabla costos-----------------------------------------------------------------13
* ### Ilustración 20 login registro---------------------------------------------------------------14
* ### Ilustración 21 login conectado------------------------------------------------------------14
* ### Ilustración 22 tabla login------------------------------------------------------------------14
* ### Ilustración 23 login iniciar sesión---------------------------------------------------------15
* ### Ilustración 24 acceso de usuario----------------------------------------------------------15
* ### Ilustración 25: Ubicar la direccion del proyecto.	----------------------------------------16
* ### Ilustración 26: Obteniendo ruta del repositorio TLAXROOM.--------------------------16
* ### Ilustración 27: Abriendo terminal de Git en la carpeta Git.-----------------------------17
* ### Ilustración 28: Clonando el repositorio TLAXROOM.	------------------------------------17
* ### Ilustración 29: Comando git commit.----------------------------------------------------18
* ### Ilustración 30: Configurando usuario.---------------------------------------------------18
* ### Ilustración 31: Creando las ramas Desarrollo y Pruebas.-------------------------------19
* ### Ilustración 32: Viendo el estado de la rama master.------------------------------------19
* ### Ilustración 33: comando git checkout Desarrollo--------------------------------------20
* ### Ilustración 34: Comando git add.-------------------------------------------------------20
* ### Ilustración 35: guardando cambios con git commit.-----------------------------------21
* ### Ilustración 36: Subiendo los archivos al repositorio remoto con git push.-----------21
* ### Ilustración 37: Creando estructura MVC.-----------------------------------------------22
* ### Ilustración 38:Historia de Usuario.------------------------------------------------------24
* ### Ilustración 39: Creando cuenta en heroku.--------------------------------------------25
* ### Ilustración 40: Creando nueva Aplicación.--------------------------------------------25
* ### Ilustración 41: Creación del repositorio logintlaxroom.------------------------------26
* ### Ilustración 42: archivos subidos al repositorio.---------------------------------------27
* ### Ilustración 43: Aplicación login-tlaxroom creada.-----------------------------------27
* ### Ilustración 44: Conectando GitHub con Heroku.-------------------------------------28
* ### Ilustración 45: Conectando la aplicación al repositorio logintlaxroom.------------28
* ### Ilustración 46: Vinculacion con exito.------------------------------------------------29
* ### Ilustración 47: Desplegando la aplicación con la rama main.-----------------------29
* ### Ilustración 48: Desplegando aplicación.----------------------------------------------30
* ### Ilustración 49: vista desplegada  de la aplicación login-tlaxroom.------------------30
* ### Ilustración 50: Agregando complementos.------------------------------------------31



***

# Introducción

En este trabajo se presentará la documentación detallada del Login para Back-end, en la cual se pondrán todos los factores importantes para nuestro   desarrollo de proyecto basándonos  de un diseñó para  hacer funcional y codificar  las funciones y partes que contendrá un  login  a la cual se presentara al cliente para la validación , igual la creación de base de datos con tablas correspondientes que se utilizaran y realizar la conexión con el login  de esta maneara para tener un login  funcional  para el cliente o usuario .
En este trabajo nos basados de dos sprint para hacer más fácil y rápido el trabajo, también se realiza la validación por parte del cliente y líder del proyecto, para que así nuestro proyecto tenga una funcionalidad, eficacia y diseño adecuado de acuerdo a la necesidad que se tiene


# Objetivos 
Diseñar, codificar, validar el login de un sistema aplicando  el Modelo arquitectónico MVc (Modelo Vista Controlador), Seguridad de App con sesiones en PHP y encriptación de datos.




# SPRINT 1: Diseño, codificación y validación del Login del Sistema.
# Product Backlog
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/img1.png)



# Sprint Plannig 
Reunión de equipo de desarrollo
Plataforma y fecha: Microsoft Teams, a 30 de Abril del 2021.
Hora: 9:00-10:00 am.
Tema: Asignación de actividades que se desarrollaran durante el sprint 1, así como la definición de la tecnología para el diseño del front end  y la duración para la entrega en tiempo y forma.
Participantes
 •	Juan Carlos Chávez Santiago
 •	Reyes Barios Jaime
 •	Edith Reyes Sánchez
# Sprint Backlog
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/historia.png)

_Historia de Usuario: Programación Front End._


![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/historiaUs.png)

_Ilustración 1: Historia de Usuario_
***
# Seguridad de App con sesiones en PHP y encriptación de datos.
1-Se muestra el código de la seguridad y encriptación de la contraseña de los usuarios en una base de dato 
 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/encriptacion.png)

_Ilustración 2encriptación_

1.1-Como resultado de la encriptación y seguridad de datos se muestra el ejemplo en la siguiente ilustración donde es encriptado las contraseñas en el base de datos
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/seguridad.png)
 
Ilustración 3 seguridad de datos



#  Diseño de login y bases de datos 

2-Se diseña el login para la parte de inicio de sección de usuarios para arrendar cuartos 

 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/login1.png)

_Ilustración 4 inicio de sesión_

2-.1e muestra la parte de registro del login para los usuarios almacenando los registros en la base de datos 
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/loginregis.png)

_Ilustración 5 Registro Login_

2.2 se hace la codificación del login la parte principal del contenido que se mostrara para el usuario para iniciar sesión 
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/codificacion.png)

_Ilustración 6 codificacion login_


2.3 Esta codificación es la validación de inicio de sesión de un usuario del login con la base de datos 
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/validacion.png)

_Ilustración 7 Validacion de datos_


2.4 La parte del registro de usuario codificado con un formulario para los datos a ingresar del usuario 

 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/codificacionregis.png)

_Ilustración 8 codificación de registro_


2.5 En esta codificación se muestra la validación de los datos de registro del login con la verificación de la tabla en la base de datos para almacenar datos de los usuarios 

 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/validacionregis.png)

_Ilustración 9 Validacion de registro_


2.6 Se realiza la conexión del login con la base de datos del proyecto para hacer funcional los registros de usuarios 
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/conexion.png)

_Ilustración 10 conexión a base de datos_


# Diseño de tablas con campos y atributos

3 -La base de datos es diseñada haciendo uso de la entidad relación para la conexión de las tablas en la base de dato

 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/disenob.png)

_Ilustración 11 diseño de base de datos_

3.1 Para la implementación de las tablas en base de datos se usa phpmyadmin xaamp para crear tablas que se utilizaran para realizar el proyecto. Para ello se crearon 9 tablas con sus correspondientes   columnas y atributos 
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/tabla.png)

_Ilustración 12 Tablas de base de datos_


3.2 Se crea la tabla con el nombre propietario que esa se utilizara para aquellos usuarios que ofrecen rentar cuartos o habitaciones incluyendo los siguientes registros 
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/tablapro.png)

_Ilustración 13 tabla propietario_


3.4 Se crea una tabla llamada inmuebles que contiene informaciones inmuebles que cuentan los cuartos o habitaciones con los siguientes registros de datos
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/tablainmu.png)

_Ilustración 14 tablas inmuebles_

3.5 La tabla de inquilinos es para almacenar datos de personas que buscan hacer y rentar un cuarto o habitación, así como los datos que se muestra en la ilustración 

 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/tablainq.png)

_Ilustración 15 tabla inquilinos_


3.6 Tabla de contrato es donde se guardará la información de cada inquilino que desea rentar una habitación o cuarto
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/tablacontr.png)

_Ilustración 16 tabla contrato_




3.7 Registros de alquiler en esta tabla se inserta información del inquilino que rentaran  un cuarto
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/tablaalquiler.png)

_Ilustración 17 tabla alquiler_


3.8 Tabla de pagos se registran información de los pagos a realizar de la habitación 

 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/tablapagos.png)

_Ilustración 18 tabla pagos_


3.9 Tabla de costos son donde se almacenarán los costos de dichas habitaciones a rentar 
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/tablacosto.png)

_Ilustración 19 tabla costos_




# Procedimientos y funciones.

4.Se realiza la prueba de la conexión de la base de datos con el login realizado 
Haciendo un registro con los siguientes datos 

 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/loginregistro.png)

_Ilustración 20 login registro_


4.1 Se muestra una conexión exitosa de registro de datos 

 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/loginconectado.png)

_Ilustración 21 login conectado_

4.2 Se muestra en la tabla de login los datos almacenados del registro de usuario 

 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/tablalogin.png)

_Ilustración 22 tabla login_

4.3 Una vez registrado el usuario se inicia sesión para verificar la prueba de conexión
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/logininiciar.png)

_Ilustración 23 login iniciar sesión_

4.4 Nos muestra que se ha iniciado exitosamente la sesion del usuario 

 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/loginAcceso.png)

_Ilustración 24 acceso de usuario_




# Creación del proyecto en visual Studio controlando las versiones con git 

Para poder crear un nuevo proyecto debemos de tener en cuenta en donde lo queremos almacenar, para esto es muy importante movernos dentro de nuestra terminal Git Bash, una vez hayamos pensado en donde queremos almacenar nuestro proyecto, debemos de saber dónde nos encontramos dentro de nuestra terminal, regularmente siempre nos ubica en nuestro escritorio.

  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/ubicargit.png)

_Ilustración 25: Ubicar la direccion del proyecto._


1.	Conectando Git Local con GitHub 
Como ya tenemos un repositorio creado llamado TlaxRoom ingresamos a GitHub nos posicionamos en la pestaña code, damos clic en el botón code para obtener la ruta y trabajar remotamente.
 
 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/obtener.png)

_Ilustración 26: Obteniendo ruta del repositorio TLAXROOM._


1.1.	Posteriormente en el escritorio creamos una carpeta llamada Git y dentro de la carpeta abrimos la terminal de Git.
 
 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/abriendoTer.png)

_Ilustración 27: Abriendo terminal de Git en la carpeta Git._


1.2.	En la terminal escribimos el comando git clone seguido de la dirección del repositorio para clonar dicho repositorio y poder trabajar remotamente en él.

 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/clonandoRep.png)
 
_Ilustración 28: Clonando el repositorio TLAXROOM._

1.3.	Una vez clonado el repositorio se procede a crear los commits para guardar los cambios cada que se realice una modificación en nuestro código.

  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/comandogit.png)

_Ilustración 29: Comando git commit._


1.4.	Con el comando git config procedemos a configurar el usuario que realizara los cambios.
 
 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/configurandoUs.png)

_Ilustración 30: Configurando usuario._


1.5.	Con el comando git Branch procedemos a crear las ramas Desarrollo y Pruebas puesto que ramas Master ya fue creada al crear el repositorio. 

  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/creandoRam.png)

_Ilustración 31: Creando las ramas Desarrollo y Pruebas._


1.6.	Posteriormente con el comando git status veremos el estado de la rama master, como observamos los archivos creados aún no se ha agregado al área de trabajo.
 
 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/viendoEst.png)

_Ilustración 32: Viendo el estado de la rama master._


1.7.	Procedemos a agregar estos archivos a la rama Desarrollo, para eso salimos de la rama master y con el comando git checkout Desarrollo accedemos.
 
 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/gitchek.png)

_Ilustración 33: comando git checkout Desarrollo_


1.8.	Con el comando git add . agregamos los archivos al área de trabajo de la rama Desarrollo.
 
 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/gitadd.png)

_Ilustración 34: Comando git add._


1.9.	Posteriormente con el comando git commit guardamos los cambios de los archivos creados y también los cambios posteriores.

  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/guardandocambio.png)

_Ilustración 35: guardando cambios con git commit._


1.10.	Posteriormente procedemos subir los archivos a la rama desarrollo en el servidor remoto.
 
 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/subiendoarch.png)

_Ilustración 36: Subiendo los archivos al repositorio remoto con git push._



2.	Creación de la estructura con metodología MVC


  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/mvc.png)

_Ilustración 37: Creando estructura MVC._




# SPRINT 2: Configuración de ambiente remoto Github y Heroku
### Product Backlog

  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/productblak.png)

### Sprint Plannig 
Reunión de equipo de desarrollo
Plataforma y fecha: Microsoft Teams, a 15 de Mayo del 2021.
Hora: 9:00-10:00 am.
Tema: Asignación de actividades que se desarrollaran durante el sprint 2, así como la definición de la tecnología para el diseño del front end y la duración para la entrega en tiempo y forma.
Participantes

* •	Juan Carlos Chávez Santiago
* •	Reyes Barios Jaime
* •	Edith Reyes Sánchez

### Sprint Backlog

  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/segundosprint.png)
	
 Historia de Usuario: Programación Front End.

   ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/fronend.png)

_Ilustración 38:Historia de Usuario._


## Creación del entorno remoto

1.	Creación de cuenta nueva app en Heroku.
Comenzamos ingresando con usuario y contraseña en Heroku, para posteriormente crear una nueva aplicación. Para ello damos clic en el botón créate new app.
 
  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/creandoHeruk.png)

_Ilustración 39: Creando cuenta en heroku._
1.2.	Ingresar el nombre de la aplicación, la región y dar clic en el botón Create app.
 
  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/nuevaapp.png)

_Ilustración 40: Creando nueva Aplicación._


2.	Creación de un nuevo repositorio nombrado como logintlaxroom el cual se vinculará con Heroku.
 
  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/creacionRepo.png)

_Ilustración 41: Creación del repositorio logintlaxroom._

2.1.	Subiendo archivos al repositorio logintlaxroom.
Para ello clonamos nuestro repositorio que se encuentra en la organización SistemaTecTlaxiaco. Y posteriormente realizamos los commits en el nuevo repositorio.
 
  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/archivosSubid.png)

_Ilustración 42: archivos subidos al repositorio._


3.	Vinculación de Git Hub con Heroku para desplegar el dominio del sistema a desarrollar.
Para ello dar clic en la sección de GitHub, para poder vincular a nuestro repositorio.

  ![]( https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/applicacionlogin.png)

_Ilustración 43: Aplicación login-tlaxroom creada._


2.2.	Damos clic en el botón Connect to GitHub.
 
  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/conectandoGithub.png)

_Ilustración 44: Conectando GitHub con Heroku._

2.3.	Se procede a buscar el repositorio para vincularlo a la aplicación creada, encontrado el repositorio dar clic en el botón Connet.
 
  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/conectandoapp.png)

_Ilustración 45: Conectando la aplicación al repositorio logintlaxroom._


2.4.	En la siguiente imagen observamos que la vinculación se realizó con éxito.
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/vinculacionexit.png)

_Ilustración 46: Vinculacion con exito._

2.5.	Posteriormente procedemos a habilitar implementaciones automáticas desde la rama principal o main.
 
  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/desplegandoapp.png)

_Ilustración 47: Desplegando la aplicación con la rama main._


2.6.	La imagen siguiente muestra que las implementaciones se realizaron correctamente.
 
  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/desplenadoAPPP.png)

_Ilustración 48: Desplegando aplicación._

2.7.	Desplegamos la aplicación para observar si se implementó con éxito.

   ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/vistadesplegada.png)

_Ilustración 49: vista desplegada  de la aplicación login-tlaxroom._



2.8.	Procedemos a agregar el complemento jawsDB Maria para conectar a la base de datos remotamente.

   ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/agregandoCompl.png)

_Ilustración 50: Agregando complementos._
2.9.	Nos dirigimos a la pestaña resources y observamos que ya se agrego el complemento para conectar a base de datos.

  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/complementoagregado.png)
  
# Conclusión 

Una vez de haber desarrollado la documentación de  Login para Back-end,, podemos concluir con una buen desarrollo y codificación del login ,con el alcance que tendrá, además se presentan los componentes necesarios para tener una buena conexión con la base de datos para que sea funcional e interactivo con el cliente al igual que sea fácil de interactuar  con funcionalidad de sus botones como el registro y el acceso del usuario ,el registro del usuario es relacionado un gestor de base de datos, con sus componentes necesario para la captura y almacenamiento de datos del usuario teniendo en cuenta la seguridad y encriptación de datos  
La encriptación es el proceso de ofuscar datos mediante el uso de una clave o contraseña que consigue quienes accedan a ellos sin la password adecuada, no puedan encontrar ninguna utilidad en los mismos, puesto que resulta imposible descifrar su contenido. en el caso de que el ordenador host de la base de datos estuviese mal configurado y un hacker llegase a obtener datos confidenciales, Al plantearse la encriptación de datos hay que tener en cuenta que:


* El cifrado no resuelve los problemas de control de acceso.
* Esta opción sí que mejora la seguridad, al limitar la pérdida de datos incluso si se omitieran esos controles.
* Se tomo en cuenta todo para el desarrollo del login.







