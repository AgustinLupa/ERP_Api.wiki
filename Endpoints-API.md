# Aca estan todos los endpoints de la API ERP
### Objetos de respuesta
La mayoría de los endpoints devuelven en el body el siguiente objeto:<br>
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/0a802960-bcd3-4945-931f-95bfdc1d880e)<br>
**statusCode**: Indica el codigo HTTP relacionado a la petición.<br>
**message**: Una cadena con un mensaje referido al resultado de la operación, puede ser vacio.<br>
**request**: En caso de errores generalmente, se devuelve el objeto enviado en la petición. Puede ser vacío.<br>
**response**: En caso de éxito generalmente, se devuelve un objeto con la información solicitada. Puede ser vacío.<br>

***

En el caso de que existan errores de validación, por ejemplo no respetar campos requeridos, el sistema retorna el siguiente objeto:<br>
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/377dc14f-2229-4ce8-9487-51c6ecfd3b85) <br>
<br>Los endpoint con icono de candado requieren autenticación para ser accedidos.

## Usuarios

### GET
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/f9f567ef-6012-4871-ae4f-81aa85576d83)
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/37685287-c632-4666-9e36-65bfd1c36afd)

### DELETE
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/81232d80-7a05-4673-9895-8a8259c73538)

### Login
_Nota: por el momento devuelve 500 tanto para el caso de error de servidor como el de login fallido._
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/8eac7c3c-08cb-47ca-b46f-70233ea84a3d)<br>
Cumple con las condiciones de este objeto, caso contrario devuelve un 400 bad request.<br>
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/d8a19c67-faff-496e-b8cc-fd9186c0b381)

### Guardar / modificar usuario
Tanto en peticiones POST como PUT se debe respetar este objeto, caso contrario devuelve un 400 bad request.<br>
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/fd503292-c8ee-4de2-b243-c38a5ca78a7c)

### POST
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/c43bc29b-e741-4d17-ad87-73cb0663a1be)

### PUT
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/34e1cb42-a8d5-4cbe-98dd-f17b4e4fcb2e)



## Empleados

### GET
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/cfb7b7e7-58ac-47ef-9c36-11d7cb64241b)
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/a8c46d5b-5225-4dda-9c3a-e08b42255164)

### DELETE
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/edc0a0c0-7c4c-45f5-a37a-ccd3e66fd0f1)

### Guardar / modificar empleado
Tanto en peticiones POST como PUT se debe respetar este objeto, caso contrario devuelve un 400 bad request.<br>
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/9ab4b698-74d9-4d90-9ed0-618974ec4aaa)

### POST
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/23ee017e-6658-4502-b1d3-3a0347311c4b)

### PUT
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/560d9f7a-2151-454b-a2e0-7dd9554e9cad)

## Proveedores
### GET
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/2a9c06a3-e6b2-4bd3-8cf2-7a58d00ba9d6)
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/ead1400b-86a2-4f4b-8960-afe1894def08)
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/13603a87-9386-4d8f-93e3-bb3e4cdb3426)
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/df045585-6176-4bbc-b2f3-c702fb777300)


### DELETE
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/1c334810-107e-489a-a207-681c43aca564)

### Guardar / Modificar proveedor
Tanto en peticiones POST como PUT se debe respetar este objeto, caso contrario devuelve un 400 bad request.<br>
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/74ecb9b9-ecdb-4a39-914b-ca5fabb45e20)

### POST
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/f3b2506a-96b1-4365-904a-ceaeb461d967)

### PUT
![image](https://github.com/AgustinLupa/ERP_Api/assets/64920999/f33fc72a-3a4e-411b-b105-977d716a14c6)




