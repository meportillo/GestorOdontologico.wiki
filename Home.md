
Home

## Documentación de Arquitectura:

## ![](https://lh4.googleusercontent.com/cheUlJyzL_9AHkaLgxc8v5DCQpX0TzdEKS4EsiDa-CIlbV4mC7zI3dtvvCM2GoXp827qMV9Bn4Uu3mY=w1356-h657)

Back End

Para modelar el sistema utilizamos Java 8,  para poder persistirlo utilizamos Spring - Hibernate, como motor de bases de datos MySql Server.
El sistema expone servicios REST para interactuar con el cliente,.
Estos servicios moderan la información como objetos JSON, en el caso que sea necesario necesitamos modelar los objetos del negocio como DTO’s. 

Front end

Utilizamos angularJS para modelar la vista que utilizara el cliente, para comunicarse con el dominio, usamos  servicios rest provisto por el dominio.

A continuacion se describe un diagrama de un caso de uso utilizado en el modelo al momento de guardar los datos del paciente:

![Caso de Uso Alta de Paciente](https://lh5.googleusercontent.com/fMd82be9Vf6fyeYpTgRwZOrMrPMA0DiNSfqr-NQHa6A7xp0jrhqObzIPmOX_yBlBlqZgXa-5XsxpYQI=w1366-h628-rw)


