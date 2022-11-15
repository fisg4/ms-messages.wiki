## Integraciones con los servicios internos de la aplicación

- Usuarios. Para integrar nuestro microservicio con la gestión de usuarios proponemos un endpoint GET que devuelva la información de los participantes de una Room.
- Canciones. ¿?
- Soporte. Nuestro servicio tendrá un endpoint para reporta un comentario como ofensivo. Esta acción creará una entrada en la tabla de reportes del servicio de gestión del soporte de la aplicación.

## Integraciones con APIs externas

Candidatos:

- [Giphy](https://developers.giphy.com/)
- [Google Translate](https://cloud.google.com/translate?hl=es-419)

### Pricing de Google Translate

Para integrar la API de Google Translate se ofrecen dos modalidades: **Cloud Translation Basic** y **Cloud Translation Advanced**. Para las necesidades del microservicio se entiende que la modalidad básica es más que suficiente y, en este caso, la funcionalidad que se requiere tiene el mismo coste para los dos modelos.

La integración con esta API externa se realiza mediante REST para el envío de textos en un idioma y la devolución del mismo traducido a otro. Así, el servicio cobra por el número de caracteres traducidos al mes.

| Rate | Pricing |
|---|---|
| Primeros 500000 caracteres al mes | Gratis |
| Entre 500000 y 1000 millones de caracteres por mes | 20 $ por millón de caracteres  |
| Más de 1000 millones de caracteres por mes | Consultar con el servicio de ventas |

Según esta tabla, si se envían 575000 caracteres para procesar durante un mes, se deberá pagar 1.50 $, ya que los primeros 500000 caracteres son gratis, pero se ha de pagar por los 75000 adicionales.