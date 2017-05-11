
Home

## Documentación de Arquitectura:

## ![](https://lh4.googleusercontent.com/cheUlJyzL_9AHkaLgxc8v5DCQpX0TzdEKS4EsiDa-CIlbV4mC7zI3dtvvCM2GoXp827qMV9Bn4Uu3mY=w1356-h657)

### Back End

Para modelar el sistema utilizamos Java 8,  para poder persistirlo utilizamos Spring - Hibernate, como motor de bases de datos MySql Server.
El sistema expone servicios REST para interactuar con el cliente,.
Estos servicios moderan la información como objetos JSON, en el caso que sea necesario necesitamos modelar los objetos del negocio como DTO’s. 

### Front end

Utilizamos angularJS para modelar la vista que utilizara el cliente, para comunicarse con el dominio, usamos  servicios rest provisto por el dominio.

A continuacion se describe un diagrama de un caso de uso utilizado en el modelo al momento de guardar los datos del paciente:

![Caso de Uso Alta de Paciente](https://lh6.googleusercontent.com/RRR5hsVJIMm5SAX5j5XDCoBocj5M1mhm5VjpV2Hg99vH4Og3s4DKJvSWgCR5cGw0art_dmKxaop_2EE=w1366-h628-rw)

**Paso 1:**
El usuario ingresa en los inputs los datos del paciente a almacenar.
El botón dispara un evento y hace un llamado a un servicio de angular que se encarga de hacer la llamada http.

Parte Cliente
_-agregarPacienteCtrl:_ tiene la responsabilidad de mapear/adaptar la información del paciente,  hacer una --validación básica y disparar la consulta al service por medio de la funcion: guardarPaciente()

```java

	$scope.guardarPaciente = function() {

		$scope.paciente.fechaNac= $scope.myDate;
		
 		if($scope.myDate.getFullYear() <= new Date().getFullYear() 
 	 		   && $scope.myDate.getMonth() <= new Date().getMonth()
 	 		   &&$scope.myDate.getDate() > new Date().getDate()
 	 		){
 			
 			$scope.myDate = new Date($scope.myDate);
 			toaster.pop('error', 'Por favor ingresa una fecha de nacimiento valida' );
 			
 		}else{
 			PacienteService.agregarPaciente($scope.paciente);
 			
  		}
	}

```

**Paso 2**:
Una vez que se llamo desde el controller al servicio desde la funcion guardarPaciente(), este tiene la funcion agregarPaciente(paciente), que recibe por parametro un paciente JSON con los datos que ingreso el usuario desde la pantalla.


Parte Cliente
_-pacienteService.js:_ es el encargado de manejar los pedidos por http en forma asincrónica.
```javascript
this.agregarPaciente= function(pacienteParam){
	
		$http({ 
			method : 'POST',
			url : '/GestorOdontologico/service/paciente/crearPaciente',
			headers : { 'Content-Type' : 'application/json'},
			data : pacienteParam,
		}).then(function mySucces(response) {
			toaster.pop('sucess', 'Agregado en forma correcta');
			$location.path('/historias/ficha/'+response.data.dni);
	}, function myError(response) {
		toaster.pop('error', response.status + ', Error en uno de los campos ingresados ' + response.message );
	
		});

		
	}

```


**Paso 3:**

**Paso 4:**

**Paso 5:**

**Paso 6:**

**Paso 7:**

**Paso 8:**

**Paso 9:**

**Paso 10:**

**Paso 11:**

**Paso 12:**
