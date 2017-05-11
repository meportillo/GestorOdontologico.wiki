
Home
## Documentación de Arquitectura:

## ![](https://lh4.googleusercontent.com/cheUlJyzL_9AHkaLgxc8v5DCQpX0TzdEKS4EsiDa-CIlbV4mC7zI3dtvvCM2GoXp827qMV9Bn4Uu3mY=w1356-h657)

### Back End

Para modelar el sistema utilizamos Java 8,  para poder persistirlo utilizamos Spring - Hibernate, como motor de bases de datos MySql Server.
El sistema expone servicios REST para interactuar con el cliente,.
Estos servicios moderan la información como objetos JSON, en el caso que sea necesario necesitamos modelar los objetos del negocio como DTO’s. 

### Front end

Utilizamos angularJS para modelar la vista que utilizara el cliente, para comunicarse con el dominio, usamos  servicios rest provisto por el dominio.

A continuación se describe un diagrama de un caso de uso utilizado en el modelo al momento de guardar los datos del paciente:

![Caso de Uso Alta de Paciente](https://lh6.googleusercontent.com/RRR5hsVJIMm5SAX5j5XDCoBocj5M1mhm5VjpV2Hg99vH4Og3s4DKJvSWgCR5cGw0art_dmKxaop_2EE=w1366-h628-rw)

**Paso 1:**
El usuario ingresa en los inputs los datos del paciente a almacenar.
El botón dispara un evento y hace un llamado a un servicio de angular que se encarga de hacer la llamada http.

Parte Cliente
_-agregarPacienteCtrl:_ tiene la responsabilidad de mapear/adaptar la información del paciente,  hacer una --validación básica y disparar la consulta al service por medio de la función: guardarPaciente()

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
Una vez que se llamo desde el controller al servicio desde la funcion guardarPaciente(), este tiene la función agregarPaciente(paciente), que recibe por parámetro un paciente JSON con los datos que ingreso el usuario desde la pantalla.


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

Se hace una petición http Con un POST desde  el metodo agregarPaciente del service al _PacienteRest.java_ del Backend que implementa el metodo _crearPaciente(datosPaciente)_, que parsea los datos recibidos crea al paciente y hace un delegate a un _PacienteService.java_.  

```java
	@POST
	@Path("/crearPaciente")
	@Consumes("application/json")
	@Produces("application/json")
	public Response crearPaciente(Datos datos) {

		try {
			Paciente paciente = new Paciente();
                        ...
                        ...
                        ...
			return Response.ok(paciente).build();
		} catch (Exception e) {
			return Response.status(Response.Status.BAD_REQUEST).build();
		}

```



**Paso 4:**
Delegate desde _PacienteRest.java_ a _PacienteService.java_ que hereda de _GenericService<Paciente>_ que se encarga de manejar la transacción con la anotacion _@Transaccional_ y vuelve a hacer un delegate a otra objeto java que es instancia de la clase _PacienteRepository.java_
```java

	@Transactional
	public void save(final T object) {
		this.getRepository().save(object);
	}
```

**Paso 5:**
Llamada al método _save(paciente)_ que hereda de la clase _HibernateGenericDAO<Paciente>_ que implementa la interfaz _GenericRepository<Paciente>_ 
Método de la clase abstracta _HibernateGenericDAO<T>_ de la cual hereda _PacienteRepository.java_:
```java

        public void save(final T entity) {
		this.getHibernateTemplate().save(entity);
		this.getHibernateTemplate().flush();
	}

```


**Paso 6:**
La instancia de la clase _PacienteRepository.java_ se encarga de hacer el INSERT en la tabla _Paciente_ de la base de datos mysql.
**versión:**
_**mysql  Ver 14.14 Distrib 5.7.17, for Linux (x86_64)**_


**Paso 7:**
Una vez terminada la transacción se devuelve el resultado a la instancia de la clase  _PacienteRepository.java_


**Paso 8:**
El objeto instancia de la clase _PacienteRepository.java_ retorna el resultado de la transacción a _PacienteService.java_


**Paso 9:**
_PacienteService.java_ le devuelve el resultado y la ejecución al método _crearPaciente(datosPaciente)_ de la clase _PacienteRest.java_ y este dependiendo si fue ok o hubo algún error retorna un objecto _Response_ con el resultado de la operación, como se describió en el método anteriormente.
 

**Paso 10:**
Se retorna al Cliente el Response desde _PacienteRest.java_ al _pacienteService.js_ que llamara a la funcion _mySucces(response)_ o _myError(response)_ dependiendo del resultado de la operacion


**Paso 11:**
Se devuelve el control de ejecucion en el cliente al agregar _agregarPacienteCtrl_.


**Paso 12:**
Se muesta al usuario el resultado con un popup (de tipo toaster) si se pudo agregar en forma correcta o hubo algun error.
 
