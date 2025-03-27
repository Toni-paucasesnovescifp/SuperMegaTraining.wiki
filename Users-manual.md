**# Welcome to the SuperMegaTraining wiki!**

1. Introducción
2. Requisitos del SO
3. Instalación y configuración
4. Uso de la aplicación
* Inicio de sesión
* Gestión de usuarios
* Gestion de workouts
* Gestión de exercices
* Volver a la pantalla principal
5. Cerrar sesión en el aplicativo
6. Información adicional del aplicativo
7. Cerrar el aplicativo
8. Problemas y como solucionarlos
9. FAQ

***

## 1 - Introducción
SuperMegaTraining es una aplicación de gestión de clientes donde poder asignar de forma fácil y sencilla ejercicios a workouts para tus usuarios.

## 2 - Requisitos del SO
 - 4 GB de RAM
 - 10 MB de espacio de almacenamiento libre
 - Java instalado
 - Un IDE como por ejemplo Netbeans

## 3 - Instalación y configuración
- Realizar un "Git clone https://github.com/Toni-paucasesnovescifp/SuperMegaTraining.git" en la ruta donde quieres tener el repositorio.
- Arrancar el Main del aplicativo

## 4 - Uso de la aplicación
* Inicio de sesión

Para iniciar sesión haz click sobre la flecha dentro del circulo en la página de inicio de sesión de la aplicación.

![image](https://github.com/user-attachments/assets/a7eb6f69-a2c2-4468-8d8f-665afeca32c5)

En la ventana que se abre introduce tu usuario y contraseña.

![image](https://github.com/user-attachments/assets/ab977ff8-f060-4004-b844-7a76fa4daca8)

Si el inicio de sesión es correcto la pantalla principal se mostrará y ya estarás listo para empezar a gestionar tus usuarios desde el aplicativo.

![image](https://github.com/user-attachments/assets/4f25e800-53b2-452e-8b3c-f23633e01bc0)

### * Gestión de usuarios

Para crear, modificar o eliminar un usuario, desde la pantalla principal, haz click sobre el usuario a gestionar ayudándote del cuadro de búsqueda si es necesario (CRUD por implementar).

### * Gestion de workouts

Para crear, modificar o eliminar un workout de un usuario, desde la pantalla principal, haz click sobre el usuario a gestionar.

Verás la lista de workouts asignados al usuario seleccionado y las opciones para añadir, borrar o modificar este justo debajo.

![image](https://github.com/user-attachments/assets/181bfa2f-04bc-4cf2-bb2f-172609221d07)

#### - Añadir un workout

Al hacer click sobre el botón "Añadir Workout" se abre un cuadro de dialogo donde debemos introducir;
* El comentario que tendrá el workout
* La fecha en la que asignar el workout al usuario
* La hora del workout

![image](https://github.com/user-attachments/assets/77d4486e-1069-4b43-b4fe-f8bbd5accb91)

Selecciona "Afegir" para crearlo en la BBDD o "Sortir" para cancelar.

![image](https://github.com/user-attachments/assets/18ccac4a-3e3b-40f9-82d0-dd2f99d85bd2)

#### - Borrar un workout

Haz click sobre el botón "Borrar Workout" y acepta el cuadro de dialogo para proceder con la eliminación o cancelar para salir de la operación;

![image](https://github.com/user-attachments/assets/03e20175-5a49-4cd4-88f9-2e8810e9651c)
![image](https://github.com/user-attachments/assets/20d319a7-9822-4b1a-9abb-b80d1d15a9cd)

Si el workout tiene un ejercicio asignado, no podrás eliminarlo, asegurate de eliminar primero todas las asignaciones de ejercicios al workout

![image](https://github.com/user-attachments/assets/8875d8aa-8df8-4db0-8488-dd2f5f256b78)

#### - Modificar un workout
Haz click sobre el botón "Modificar Workout" para poder modificar;
* El comentario que tendrá el workout
* La fecha en la que asignar el workout al usuario
* La hora del workout

Guarda los cambios para modificarlos en la BBDD o selecciona "Sortir" para salir de la operación;

Aprieta "+ Exercici" para añadir nuevos ejercicios o "- Exercici" para eliminar la asignación de un ejercicio a este workout.

![image](https://github.com/user-attachments/assets/b0657cb1-bf26-42dc-b6b3-4d06a83b1f22)

### * Gestión de exercices

Para crear, modificar o eliminar un ejercicio de un workout, sigue los pasos indicados en "Gestion de workouts - modificar un workout".

En la pantalla de gestión, selecciona el workout a modificar y verás a la derecha la lista de ejercicios asignados al workout seleccionado.

![image](https://github.com/user-attachments/assets/13a9b043-9e94-4292-abec-d0a9b02ba2d0)

* Vovler a la pantalla principal

Para volver a la pantalla principal y haz click sobre el botón "Volver", de esta forma podrás seleccionar otro usuario sobre el que trabajar.

![image](https://github.com/user-attachments/assets/ff0cb3fc-551c-4269-93a1-3ecbe0c1f7e4)

## 5. Cerrar la sesión del usuario actual

Para cerrar sesión, desde la pantalla principal, haz click en el botón "Log Out", esta acción te lleva de nuevo al inicio de sesión.

![image](https://github.com/user-attachments/assets/cb92fdc0-4aab-43f2-935f-155129c9c8db)

## 6. Información adicional del aplicativo

Para ver información adicional del aplicativo haz click sobre "File" situado arriba derecha y selecciona "acerca de".

![image](https://github.com/user-attachments/assets/7eb30fa5-2dc5-4e20-aa07-a73d08859590)

Se abrirá un cuadro de diálogo mostrándonos;

* El creador de la aplicación

* La versión de la aplicación

* El colegio a través del cual se desarrolló el aplicativo.

![image](https://github.com/user-attachments/assets/c260e0b0-f8bf-48a3-9672-d2d05f9063d0)

## 7. Cerrar el aplicativo

Para salir correctamente del aplicativo haz click sobre "File" situado arriba derecha y selecciona "sortir".

![image](https://github.com/user-attachments/assets/91bc097f-c51e-44c0-9d26-a273d52fbb08)

## 8. Problemas y como solucionarlos

La aplicación puede presentar problemas al cambiar entre pantallas, los paneles quedan reducidos y dejan de ser clickables, actualmente se está revisando esta problemática.

## 9. FAQ

**Se pueden añadir nuevos usuarios a la plataforma?**

No, el update necesario para poder añadir nuevos usuarios está en el roadmap y será implementado a lo largo de este año

**Se puede eliminar un workout si tiene ejercicios asignados?**

No, para eliminar un workout primero se deben eliminar la asignación de todos los ejercicios a ese workout.