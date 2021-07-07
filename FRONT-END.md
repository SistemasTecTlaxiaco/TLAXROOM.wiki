# Índice 
# Contenido
###  Índice---------------------------------------------------------------------------------2
###  Lista de Figuras-----------------------------------------------------------------------3
###  Objetivo de la práctica.---------------------------------------------------------------4
###  Descripción----------------------------------------------------------------------------4
###  Procedimiento-------------------------------------------------------------------------5
###  SPRINT 1: Diseño, codificación y validación del Login del Sistema.----------------5
###  Product Backlog----------------------------------------------------------------------5
###  Sprint Plannig-------------------------------------------------------------------------6
###  Sprint Backlog-------------------------------------------------------------------------6
###  1.	Creación del proyecto en visual Studio controlando las versiones con git-------7
###  2.	Creación de la estructura con metodología MVC---------------------------------14
###  3.	Subiendo los archivos a la rama master de github-------------------------------20
###  Sprint Review-------------------------------------------------------------------------23
### SPRINT 2: Configuración de ambiente remoto Github y Heroku------------------23
###  Product Backlog	---------------------------------------------------------------------23
###  Sprint Plannig------------------------------------------------------------------------24
###  Sprint Backlog------------------------------------------------------------------------24
###  Creación del entorno remoto	--------------------------------------------------------25
###  Sprint Review--------------------------------------------------------------------------32
###  Resultados-----------------------------------------------------------------------------32
###  Login del sistema----------------------------------------------------------------------32
###  Registro al sistema--------------------------------------------------------------------34
###  Modulo inicio--------------------------------------------------------------------------34
###  Conclusión----------------------------------------------------------------------------35



# Lista de Figuras

### Ilustración 1: Historia de Usuario-------------------------------------------------------7
### Ilustración 2: Ubicar la direccion del proyecto.	---------------------------------------7
### Ilustración 3: Obteniendo ruta del repositorio TLAXROOM.	-------------------------8
### Ilustración 4: Abriendo terminal de Git en la carpeta Git.	----------------------------8
### Ilustración 5: Clonando el repositorio TLAXROOM.	----------------------------------9
### Ilustración 6: Comando git commit.	---------------------------------------------------9
### Ilustración 7: Configurando usuario.	--------------------------------------------------10
### Ilustración 8: Creando las ramas Desarrollo y Pruebas.	------------------------------10
### Ilustración 9: Viendo el estado de la rama master.	-----------------------------------11
### Ilustración 10: comando git checkout Desarrollo	------------------------------------11
### Ilustración 11: Comando git add.	-----------------------------------------------------12
### Ilustración 12: guardando cambios con git commit.---------------------------------13
### Ilustración 13: Subiendo los archivos al repositorio remoto con git push.---------13
### Ilustración 14: Creando estructura MVC.	--------------------------------------------14
### Ilustración 15: Codigo Style.css	------------------------------------------------------15
### Ilustración 16: Código del archivo conexion.php	-----------------------------------15
### Ilustración 17: Código del archivo index.php	---------------------------------------16
### Ilustración 18: Código del archivo cerrar.php.	--------------------------------------16
### Ilustración 19: Archivo login.php----------------------------------------------------17
### Ilustración 20: Código del archivo register.php	-----------------------------------18
### Ilustración 21: archivo login-vista.php	---------------------------------------------19
### Ilustración 22: vista del registro.php	----------------------------------------------20
### Ilustración 23: ejecutando Git status en la rama master	--------------------------20
### Ilustración 24: ingresando sessión.	-------------------------------------------------21
### Ilustración 25: identificando que usuario está realizando el commit.	------------21
### Ilustración 26: Ejecutando git push para subir los archivos a la rama master----22
### Ilustración 27: Archivos subidos correctamente.-----------------------------------22
### Ilustración 28:Historia de Usuario.	-------------------------------------------------24
### Ilustración 29: Creando cuenta en heroku.	-----------------------------------------25
### Ilustración 30: Creando nueva Aplicación.	----------------------------------------25
### Ilustración 31: Creación del repositorio logintlaxroom.---------------------------26
### Ilustración 32: archivos subidos al repositorio.	-----------------------------------27
### Ilustración 33: Aplicación login-tlaxroom creada.	---------------------------------27
### Ilustración 34: Conectando GitHub con Heroku.	----------------------------------28
### Ilustración 35: Conectando la aplicación al repositorio logintlaxroom.-----------28
### Ilustración 36: Vinculacion con exito.-----------------------------------------------29
### Ilustración 37: Desplegando la aplicación con la rama main.	---------------------29
### Ilustración 38: Desplegando aplicación.--------------------------------------------30
### Ilustración 39: vista desplegada  de la aplicación login-tlaxroom.----------------30
### Ilustración 40: Agregando complementos.-----------------------------------------31
### Ilustración 41: Login del sistema.	---------------------------------------------------33
### Ilustración 42: login responsivo.	---------------------------------------------------33
### Ilustración 43: Registro al sistema.-------------------------------------------------34
### Ilustración 44: Modulo inicio.-------------------------------------------------------34





# Objetivo de la práctica.
El objetivo de esta práctica es diseñar, codificar, validar el login de un sistema con las siguientes características: Aplicación Web Responsiva, aplicar el Modelo arquitectónico MVc (Modelo Vista Controlador), Seguridad de App con sesiones en PHP y encriptación de datos.
# Descripción
El objetivo de esta práctica es diseñar, codificar, validar el login de un sistema con las siguientes características: Aplicación Web Responsiva, aplicar el Modelo arquitectónico MVc (Modelo Vista Controlador), Seguridad de App con sesiones en PHP y encriptación de datos, aplicando la metodología de desarrollo SCRUM, asi mismo implementando y configurando un ambiente local con xampp para codificar localmente y controlando las versiones con Git local. Para ello fue necesario clonar el repositorio de nuestro proyecto vincularlo con GitHub, utilizar los distintos comandos básicos para manejar versiones de la información. Finalmente se presentan los resultados obtenidos al realizar esta práctica. 

 
# Procedimiento
## SPRINT 1: Diseño, codificación y validación del Login del Sistema.
## Product Backlog
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/img1.png)



# Sprint Plannig 
Reunión de equipo de desarrollo
Plataforma y fecha: Microsoft Teams, a 30 de Abril del 2021.
Hora: 9:00-10:00 am.


Tema: Asignación de actividades que se desarrollaran durante el sprint 1, así como la definición de la tecnología para el diseño del front end  y la duración para la entrega en tiempo y forma.
Participantes

* 	Juan Carlos Chávez Santiago
*  	Reyes Barios Jaime
*  	Edith Reyes Sánchez
# Sprint Backlog
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/historia.png)

_Historia de Usuario: Programación Front End._


![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/historiaUs.png)

_Ilustración 1: Historia de Usuario_


# Creación del proyecto en visual Studio controlando las versiones con git 

Para poder crear un nuevo proyecto debemos de tener en cuenta en donde lo queremos almacenar, para esto es muy importante movernos dentro de nuestra terminal Git Bash, una vez hayamos pensado en donde queremos almacenar nuestro proyecto, debemos de saber dónde nos encontramos dentro de nuestra terminal, regularmente siempre nos ubica en nuestro escritorio.

  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/ubicargit.png)

_Ilustración 2: Ubicar la direccion del proyecto._


1.	Conectando Git Local con GitHub 
Como ya tenemos un repositorio creado llamado TlaxRoom ingresamos a GitHub nos posicionamos en la pestaña code, damos clic en el botón code para obtener la ruta y trabajar remotamente.
 
 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/obtener.png)

_Ilustración 3: Obteniendo ruta del repositorio TLAXROOM._


1.1.	Posteriormente en el escritorio creamos una carpeta llamada Git y dentro de la carpeta abrimos la terminal de Git.
 
 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/abriendoTer.png)

_Ilustración 4: Abriendo terminal de Git en la carpeta Git._


1.2.	En la terminal escribimos el comando git clone seguido de la dirección del repositorio para clonar dicho repositorio y poder trabajar remotamente en él.

 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/clonandoRep.png)
 
_Ilustración 5: Clonando el repositorio TLAXROOM._

1.3.	Una vez clonado el repositorio se procede a crear los commits para guardar los cambios cada que se realice una modificación en nuestro código.

  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/comandogit.png)

_Ilustración 6: Comando git commit._


1.4.	Con el comando git config procedemos a configurar el usuario que realizara los cambios.
 
 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/configurandoUs.png)

_Ilustración 7: Configurando usuario._


1.5.	Con el comando git Branch procedemos a crear las ramas Desarrollo y Pruebas puesto que ramas Master ya fue creada al crear el repositorio. 

  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/creandoRam.png)

_Ilustración 8: Creando las ramas Desarrollo y Pruebas._


1.6.	Posteriormente con el comando git status veremos el estado de la rama master, como observamos los archivos creados aún no se ha agregado al área de trabajo.
 
 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/viendoEst.png)

_Ilustración 9: Viendo el estado de la rama master._


1.7.	Procedemos a agregar estos archivos a la rama Desarrollo, para eso salimos de la rama master y con el comando git checkout Desarrollo accedemos.
 
 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/gitchek.png)

_Ilustración 10: comando git checkout Desarrollo_


1.8.	Con el comando git add . agregamos los archivos al área de trabajo de la rama Desarrollo.
 
 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/gitadd.png)

_Ilustración 11: Comando git add._


1.9.	Posteriormente con el comando git commit guardamos los cambios de los archivos creados y también los cambios posteriores.

  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/guardandocambio.png)

_Ilustración 12: guardando cambios con git commit._


1.10.	Posteriormente procedemos subir los archivos a la rama desarrollo en el servidor remoto.
 
 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/subiendoarch.png)

_Ilustración 13: Subiendo los archivos al repositorio remoto con git push._

2.	Creación de la estructura con metodología MVC


  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/mvc.png)

_Ilustración 14: Creando estructura MVC._


2.1.	Código css del login
El archivo contiene los estilos necesarios para los estilos de los documentos login y registro.
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/codigostyle.png)

_Ilustración 15: Codigo Style.css_

2.2.	Código del archivo conexión.php
El archivo contiene el código que se encarga de realizar la conexión a nuestra base de datos llamada tlax, en él se pasan los parámetros como el servidor, nombre de la base de datos, usuario y contraseña.
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/codigoconexion.png)

_Ilustración 16: Código del archivo conexion.php_

2.4.	Código del archivo index.php
El archivo contiene el código que se encarga de verificar si ya existe una sesión abierta y en caso de sea verdadero mandara a llamar la vista del módulo principal y en caso contrario le indicara al usuario que inicie sesión mandando a llamar la vista del login.
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/index.png)

_Ilustración 17: Código del archivo index.php_

2.5.	Código del archivo cerrar.php
El archivo contiene el código que se encarga de verificar si ya existe una sesión abierta y en caso de sea verdadero destruye la sesión y nos manda a llamar al archivo index.php para volver a inciar si es el caso.
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/codigoerror.png)

_Ilustración 18: Código del archivo cerrar.php._


2.6.	Código del archivo login.php
El archivo contiene el código que se encarga de realizar el inicio de sesión pasando la petición al archivo index.php, el código también solicita los datos como usuario y contraseña a través del método post del formulario login, también se observa que realiza la encriptación de la contraseña con sha5 posterior hace una consulta a la base de datos si el usuario ingresado existe en caso de ser verdadero le muestra la pagina de bienvenida o el modulo principal en caso contrario mostrara un mensaje que el usuario no existe.g
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/archivologin.png)

_Ilustración 19: Archivo login.php_

2.7.	Código del archivo register.php
El archivo contiene el código que se encarga de registrar a un usuario al sistema verificando que no este creado ya si se cumple con esta condición entonces permitirá guardar o insertar los datos en la base de datos.
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/codigoregistro.png)

_Ilustración 20: Código del archivo register.php_

2.8.	Código del archivo login-vista.php
El archivo contiene el código que muestra la interfaz del login, diseñado con HTML, CSS y JavaScript, como se observa con el meta viewport se define que sea una interfaz responsiva, así mismo aquí se definen los botones, campos y enlaces para navegar en la interfaz del login. 
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/loginvista.png)

_Ilustración 21: archivo login-vista.php_

2.9.	Código del archivo register-vista.php
El archivo contiene el código que muestra la interfaz del registro, diseñado con HTML, CSS y JavaScript, como se observa con el meta viewport se define que sea una interfaz responsiva, así mismo aquí se definen los botones, campos y enlaces para registrar algún usuario o en su caso un enlace para iniciar sesión si el usuario lo requiere.
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/vistaregistro.png)

_Ilustración 22: vista del registro.php_

3.	Subiendo los archivos a la rama master de github
3.1.	Con el comando git status identificamos que archivos sufrieron algún cambio y necesitan ser guardados.
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/gitstatus.png)

_Ilustración 23: ejecutando Git status en la rama master_

3.2.	Con el comando git add . agregamos los archivos o los cambios al área de trabajo.
Si no hemos ingresado sesión a GitHub nos pedirá el acceso, completamos los requisitos y damos clic en sign in.
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/ingresarsecion.png)

_Ilustración 24: ingresando sessión._

3.3.	Ejecutamos el comando git commit ‘subiendo login’ para guardar los cambios.

![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/indentificando%20usuario.png)
 
_Ilustración 25: identificando que usuario está realizando el commit._


3.4.	Ejecutamos el comando git push para subir los archivos finalmente al repositorio TLAXROOM y en su rama master. Ingresamos nuestra contraseña para dar autorización y que puedan ser subidos al repositorio.

 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/ejecutandogitpush.png)

_Ilustración 26: Ejecutando git push para subir los archivos a la rama master._
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/archivosubidos.png)

_Ilustración 27: Archivos subidos correctamente._
 
# Sprint Review
### Final del Sprint 1

![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/finalsp.png)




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

_Ilustración 28:Historia de Usuario._


## Creación del entorno remoto

1.	Creación de cuenta nueva app en Heroku.
Comenzamos ingresando con usuario y contraseña en Heroku, para posteriormente crear una nueva aplicación. Para ello damos clic en el botón créate new app.
 
  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/creandoHeruk.png)

_Ilustración 29: Creando cuenta en heroku._
1.2.	Ingresar el nombre de la aplicación, la región y dar clic en el botón Create app.
 
  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/nuevaapp.png)

_Ilustración 30: Creando nueva Aplicación._


2.	Creación de un nuevo repositorio nombrado como logintlaxroom el cual se vinculará con Heroku.
 
  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/creacionRepo.png)

_Ilustración 31: Creación del repositorio logintlaxroom._

2.1.	Subiendo archivos al repositorio logintlaxroom.
Para ello clonamos nuestro repositorio que se encuentra en la organización SistemaTecTlaxiaco. Y posteriormente realizamos los commits en el nuevo repositorio.
 
  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/archivosSubid.png)

_Ilustración 32: archivos subidos al repositorio._


3.	Vinculación de Git Hub con Heroku para desplegar el dominio del sistema a desarrollar.
Para ello dar clic en la sección de GitHub, para poder vincular a nuestro repositorio.

  ![]( https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/applicacionlogin.png)

_Ilustración 33: Aplicación login-tlaxroom creada._


2.2.	Damos clic en el botón Connect to GitHub.
 
  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/conectandoGithub.png)

_Ilustración 34: Conectando GitHub con Heroku._

2.3.	Se procede a buscar el repositorio para vincularlo a la aplicación creada, encontrado el repositorio dar clic en el botón Connet.
 
  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/conectandoapp.png)

_Ilustración 35: Conectando la aplicación al repositorio logintlaxroom._


2.4.	En la siguiente imagen observamos que la vinculación se realizó con éxito.
 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/vinculacionexit.png)

_Ilustración 36: Vinculacion con exito._

2.5.	Posteriormente procedemos a habilitar implementaciones automáticas desde la rama principal o main.
 
  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/desplegandoapp.png)

_Ilustración 37: Desplegando la aplicación con la rama main._


2.6.	La imagen siguiente muestra que las implementaciones se realizaron correctamente.
 
  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/desplenadoAPPP.png)

_Ilustración 38: Desplegando aplicación._

2.7.	Desplegamos la aplicación para observar si se implementó con éxito.

   ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/vistadesplegada.png)

_Ilustración 39: vista desplegada  de la aplicación login-tlaxroom._



2.8.	Procedemos a agregar el complemento jawsDB Maria para conectar a la base de datos remotamente.

   ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/agregandoCompl.png)

_Ilustración 40: Agregando complementos._
2.9.	Nos dirigimos a la pestaña resources y observamos que ya se agrego el complemento para conectar a base de datos.

  ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/complementoagregado.png)



# Sprint Review
### Final del Sprint 2
 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/Desarrollo/IMAGENES/finalsp2.png)

# Resultados
Login del sistema 
El sistema cuenta con un login sencillo en donde los administradores pueden ingresar con un correo y contraseña previamente asignado, solo se tendrá el apartado de usuario y de contraseña, así como el botón enviar, si los datos no son correctos muestra un mensaje de error, los campos están previamente validados, así mismo en caso de ser un usuario normal se podrá registrar y acceder con su email o usuario y contraseña.
