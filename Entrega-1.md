## Entrega 1

**Casos de usos**

1 - Creación de historias clínicas
El usuario entra al sitio. Selecciona la opción “Agregar Paciente”. Debe completar los datos solicitados:

*Nombre 
*Apellido
*DNI
*Dirección
*Obra Social
*Fecha Nacimiento

Los datos que el usuario ingresa son validados en el momento en que son escritos.
![](https://github.com/meportillo/GestorOdontologico/blob/master/images/entrega1-1.png)

Una vez completado los datos se habilitará el botón “Guardar Paciente” o se deberá presionar la tecla “Enter”.

Ejemplo:

**Caso fallido**

En caso de que falle, el sistema notificará el motivo en la parte superior derecha de la imagen.
![](https://github.com/meportillo/GestorOdontologico/blob/master/images/entrega1-2.png)



**Caso exitoso**
En el caso de que todos los datos ingresados sean correctos, el sistema notificará en la parte superior derecha. Se redireccionará a la edición del odontograma del paciente.
Si es necesario, el usuario podrá modificar los datos ingresados anteriormente y/o el odontograma.
Al actualizar los datos, el resultado se notificará en la parte superior derecha.


![](https://github.com/meportillo/GestorOdontologico/blob/master/images/entrega1-3.png)



**2 - Historias Clínicas**

2.1 Búsqueda de historia clínica

El usuario debe ingresar el Apellido/nombre/dni del paciente a buscar. En el caso de encontrar al paciente, podrá elegir la edición del mismo en una grilla.
Para editar los datos se deberá clickear “ver ficha” o presionar la tecla “enter” y seleccionar el paciente a editar. 


![](https://github.com/meportillo/GestorOdontologico/blob/master/images/entrega1-4.png)

Se redireccionará a la parte de edición de datos.

![](https://github.com/meportillo/GestorOdontologico/blob/master/images/entrega1-5.png)

Para editar los datos deberá clickear el botón “edit”; luego podrá modificar los datos y el odontograma.



** 3 - Obras Sociales **
Se implementó el mapeo de obras sociales y toda la parte de servicios, o sea el back completo.

3.1 Crear

Solo podrá guardar una nueva obra social cuando el usuario complete los datos necesarios, deberá clickear “Guardar Obra Social” o presionar la tecla “enter” 

![](https://github.com/meportillo/GestorOdontologico/blob/master/images/entrega1-6.png)


Se notificará el resultado en la parte superior derecha.

![](https://github.com/meportillo/GestorOdontologico/blob/master/images/entrega1-7.png)


** Diagrama de caso de uso **

![](https://github.com/meportillo/GestorOdontologico/blob/master/images/entrega1-9.jpg)

 ** UML de la aplicacion**

![](https://github.com/meportillo/GestorOdontologico/blob/master/images/entrega1-10.jpg)
