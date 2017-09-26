## Enviar un Request

Las peticiones son HTTP REST por lo que se debe especificar el método que se va a utilizar, junto al método se debe enviar en la cabecera de la petición el token de acceso que permite la autentificación en la API.

* GET, para obtener información de un recurso.
* POST, para crear un recurso.
* PUT, para modificar un recurso.
* DELETE, para eliminar un recurso.

Un ejemplo de petición utilizando cURL seria:

```json
curl -i -H "access_token: tutokendeacceso" -X GET http://menu-api.bsale.com/v1/menu/bs_mnu_main.json
```