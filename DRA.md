![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/main/IMAGENES/PORTADA1.jpg)


# Contenido
## Lista de figuras	2
## Introducción	3
## Participantes en el proyecto	3
## Alcance De La Arquitectura	3
## Objetivos De La Arquitectura	4
## Interfaz Gráfica (Mokups)	4
## Diagrama De Clases	11
## Diagrama De Secuencia	12
## Vista de Datos (Diagrama Relacional)	13
## Modelo Vista Controlador	15
## Resultado	17
## Conclusión	18
## Bibliografía	18




# Lista de figuras
### Ilustración 1 --------------------------------Página principal	4
### Ilustración 2---------------------------------Login de usuario	5
### Ilustración 3--------------------------------Registro de usuario	6
### Ilustración 4--------------------------------Categoria de sistema	6
### Ilustración 5--------------------------------Búsqueda por filtros	7
### Ilustración 6 -------------------------------Apartado de rommies	8
### Ilustración 7--------------------------------Información de Roomie	8
### Ilustración 8--------------------------------Sección de favoritos	9
### Ilustración 9 -------------------------------Sección de búsqueda de cuarto	9
### Ilustración 10 ------------------------------Publicación de habitación	10
### Ilustración 11 ------------------------------Opción de usuario	10
### Ilustración 12--------------------------- ---Detalles de administración	11
### Ilustración 13---------- --------------------Diagrama de clases o modelo de dominio del sistema.	11
### Ilustración 14-------------------------------Diagrama de secuencias de la clase Arrendador.	12
### Ilustración 15-------------------------------Diagrama de secuencia de la clase Arrendatario.	12
### Ilustración 16-------------------------------Diagrama Relacional	13
### Ilustración 17-------------------------------Diagrama de componentes	13
### Ilustración 18-------------------------------Diagrama de casos Usuario-Arrendador -uso	14
### Ilustración 19-------------------------------Diagrama de estados de Administrador	14
### Ilustración 20-------------------------------Diagrama de despliegue	15
### Ilustración 21-------------------------------modelo vista	15
### Ilustración 22-------------------------------Resultado	17

# # 

# Índice de tablas
### Tabla 1------------ integrantes de equipo	3


# Introducción 

En este trabajo se presentará la documentación detallada de la arquitectura, en la cual se pondrán todos los factores importantes para nosotros en el desarrollo de proyecto basándonos en los requisitos y la validación por parte del cliente y líder del proyecto, para que así nuestro proyecto tenga una funcionalidad, eficacia y diseño adecuado de acuerdo a la necesidad que se tiene.

## Participantes en el proyecto
## Tabla 1 integrantes de equipo
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/main/IMAGENES/Rol_page-0001.jpg)
	
 

## Alcance De La Arquitectura
El sistema será inicialmente implementado en la web para así posteriormente se pueda generar una aplicación móvil multiplataforma (iOS Android), en esto cabe recalcar para poder usar la plataforma debe haber un registro para almacenarla en la base de datos. La arquitectura se empleará en un ambiente cliente/servidor, en un modelo de aplicación distribuida, en la cual consiste en que las tareas fijadas anteriormente se reparten entre los arrendadores, servidores que demandan el sistema.


## Objetivos De La Arquitectura
-	Funcionalidad: Ha sido diseñado de que satisfagan las necesidades implícitas o explícitas de los usuarios, al ser utilizado bajo condiciones específicas
-	Mantenible: Que cumpla con su función y permitir futuras mejoras.
-	Confiablidad: No debe causar conflictos entre administrador arrendatario.
-	Eficiencia: El sistema debe solo ocupar   recursos necesarios del sistema.
-	Portabilidad: Por el diseño en MYSQL, PHP Y CSS, ocupa muy poco espacio en la memoria, lo cual es eficiente.
### Interfaz Gráfica (Mokups)
La página principal donde muestra las opciones en este caso buscar o publicar un cuarto el inicio de sesión y la región en la que nos ubicamos
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/main/IMAGENES/MOCS1.jpg)


Para poder arrendar o renta un cuarto se necesita crear una cuenta puede vincularse a la de Facebook o la de Google 
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/main/IMAGENES/Mocs2.jpg)


Posteriormente se procede a llenar el formulario para poder registrarse en el sistema entre ellos el nombre apellidos edad sexo correo contraseñas.

![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/main/IMAGENES/Mocs3.jpg)

Se presenta la tabla donde podemos visualizar los apartados de filtros cuartos roomies favoritos y el usuario con sus opciones
 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/main/IMAGENES/mocs4.jpg)



Ilustración 4categoria de sistema

Se muestra la busqueda por filtros uno de ellos que se busca cuarto y el presupuesto con el que se cuenta ademas de que tipo de cuartos se encuentran y si se aceotan mascotas

 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/main/IMAGENES/mocs5.jpg)

Ilustración 5búsqueda por filtros



Ahora se muestra el apartado de roomies donde se encuentra disponible el precio ubicación y junto con ello el costo

 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/main/IMAGENES/mocs6.jpg)

Ilustración 6 apartado de rommies


En el apartado de los cuartos se selecciona y se muestra la descripción del roomie lo servicios que tiene el cuarto su ubicación y la opción de llamar o mandar mensaje

 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/main/IMAGENES/mocs7.jpg)

Ilustración 7 información de Roomie


Se muestra la opción de favoritos estos van alojados en los mas vistos por el usuario o recomendaciones que se tiene por el publico

 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/main/IMAGENES/mocs8.jpg)

Ilustración 8sección de favoritos


Se muestra el apartado de buscar donde se selecciona la zona y el pago máximo por mes además de selección de que quiere que contenga la habitación normas entre otras cosas

 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/main/IMAGENES/mocs9.jpg)

Ilustración 9 Sección de búsqueda de cuarto


Se muestra la opción de publicar habitación donde y se registra la ubicación que características y normas tiene y alguna descripción extra

 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/main/IMAGENES/mocs10.jpg)

Ilustración 10 publicación de habitación


Se muestra las opciones de usuario que se tiene una de ella los mensajes publicaciones siguiendo ayuda y salir
 ![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/main/IMAGENES/mocs11.jpg)

Ilustración 11 opción de usuario




Aquí se puede acceder el administrador para previas modificaciones del cuarto los inquilinos y usuarios arrendadores que se tienes quejas costos y las utilidades del propietario

![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/main/IMAGENES/mocs12.jpg)



Aquí se puede acceder el administrador para previas modificaciones del cuarto los inquilinos y usuarios arrendadores que se tienes quejas costos y las utilidades del propietario
![](https://github.com/SistemasTecTlaxiaco/TLAXROOM/blob/main/IMAGENES/mocs13.jpg)



