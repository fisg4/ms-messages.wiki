# Microservicio de Messages

## Introducción

El microservicio de Messages, es el encargado de gestionar las distintas operaciones que se pueden realizar en el chat entre dos usuarios. La creación de dichos chats, se produce al interactuar ambos usuarios con una misma canción al “darle a like” a esta.

Entre estas operaciones se encuentra el envío de mensajes a otros usuarios, la edición de mensajes propios, la traducción de mensajes ajenos (utilizando la API externa DeepL API) o la denuncia de mensajes ajenos. Por otra parte, se pueden efectuar operaciones a nivel de las salas de chats, entre las que se encuentran la creación de salas, la edición del nombre y de la descripción de la sala y la eliminación de la misma.

Toda la información de la sala y de los mensajes persistirá en una base de datos MongoDB, utilizando Node.js como backend y React.js como frontend.

## Nivel de acabado al que se presenta
Nivel 9.

## Descripción de la aplicación

## Descomposición del microservicio de Messages

El microservicio Messages está compuesto por dos entidades principales:

- Message, realizada por Jorge, representa un mensaje enviado por un usuario en una room concreta.

<p align="center">
<!--<img src="https://user-images.githubusercontent.com/42549464/212770771-8dae2c0d-ac4f-4b4b-bb6c-2ab0b06c10eb.png" alt="Message model"/>-->
</p>

```
{
  userId: { type: Schema.Types.ObjectId, required: true },
  roomId: { type: Schema.Types.ObjectId, required: true },
  text: { type: String, required: true, maxLength: 255 },
  translatedText: { type: String, maxLength: 255 },
  replyToId: { type: Schema.Types.ObjectId },
  reportedBy: {
    userId: { type: Schema.Types.ObjectId },
    reason: { type: String },
    madeAt: { type: Date },
    isBanned: { type: Boolean }
}
```


- Room, realizada por Félix, representa una sala de chat entre dos usuarios.

<p align="center">
<!--<img src="https://user-images.githubusercontent.com/42549464/212771073-93931af9-af46-4018-90c0-49d178b8e0d2.png" alt="Room model"/>-->
</p>

```
{
    name: { type: String, required: true },
    description: { type: String, required: true },
    songId: { type: Schema.Types.ObjectId, required: true },
    participants: [
      {
        userId: { type: Schema.Types.ObjectId, required: true },
        role: { type: Number, enum: Object.values(Role), default: Role.NORMAL }
      }
    ],
}
```


Ambas entidades han seguido una estructura de código fuente acorde a las carpetas:

- _models_ → Incluye los modelos de las dos entidades.

- _controllers_ → Incluye la funcionalidad de las dos entidades, recibiendo peticiones y devolviendo respuestas.

- _routes_ → Incluye los endpoints de las dos entidades. 

- _services_ → Incluye servicios auxiliares que tienen una cierta abstracción con respecto a ambas entidades.

## Customer agreement de la aplicación

## Análisis de la capacidad y justificación de costes

## Descripción del API REST del microservicio.

Como se mencionó en el apartado de _[Descomposición del microservicio de Messages](#Descomposición-del-microservicio-de-Messages)_, para la implementación de la API REST, se ha llevado la estructuración de carpetas _models_, _controllers_, _routes_ y _services_.

Cada entidad tiene sus rutas asociadas y por consiguiente sus controladores asociados. De esta manera, se pueden recibir peticiones a través del endpoint correspondiente desde el frontend, y se pueden enviar las respuestas correspondientes a dichas llamadas (con el código de estado y el contenido apropiado).

Para más información sobre las rutas existentes, se proporciona la documentación en <a href="https://messages-fastmusik-marmolpen3.cloud.okteto.net/docs/#/">Swagger</a>.

## Justificación de requisitos.
## Análisis de esfuerzo.
