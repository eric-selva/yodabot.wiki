### Comentarios durante el desarrollo:
- He elegido trabajar con cdn en lugar de proyecto mediante npm y webpacker ya que lo considero mas recomendado para un proyecto pequeño como este. También ha sido mas sencillo al ser mi primer proyecto usando vue.
- Esto implica usar archivos .js menos modulables que los .vue para crear los componentes.
- He usado Axios para la función Ajax ya que Vue resource esta mas abandonado.
- He elegido Bootstrap para un diseño mas rápido de desarrollar y responsive.
- Me he encontrado con un problema de session expired que no comprendo muy bien ya que el valor 'expiration' del token no caduca y se reinicia correctamente. He parcheado el problema circunstancialmente. 
- No he comentado mucho el código, intento hacer un código fácil de leer y auto-descriptivo. La responsabilidad de cada archivo es fácil de ver.

Estos son los endpoints que he testeado con postman para aprender como configurar la API de Inbenta:
https://documenter.getpostman.com/view/10059320/SzKZsbRo

### Mejoras posibles:
- Mejorar el ciclo de vida de las variables de session.
- Abstraer aún mas el código en diferentes archivos para cumplir el principio de responsabilidad única sobretodo en el frontend.
- Controlar time out en las request a las api (swapi a veces no devuelve bien la request o tarda mucho en responder)
- Controlar de forma mas eficiente los errores que puedan surgir. 
- Unificar la función js de mandar mensaje al array de mensajes del chat (userMessage y botMessage).
- Iterar el código para mejorar su diseño.
- Esconder api credentials con .gitignore

### Estructura del proyecto
![Estructura](https://i.gyazo.com/c6552c13e4aa1019339efab9e5cafd10.png)

### Responsabilidad de cada archivo y flujo de la app:

#### index.php
- Hace los includes de cada cdn y de la hoja de estilos. 
- Carga los componentes de Vue navbar y chat.

#### js/app.js
- Interacción del usuario con el Bot.
- Llama al archivo conversation.php cada vez que el usuario envia un mensaje.

#### api/conversation.php
- Lógica principal de la conversación.
- Se crean, almacenan y se utilizan los tokens para producir la conversación.
- Se llama al archivo authentication.php para interactuar con la API y el Bot de inventa.
- Devuelve la respuesta adecuada dependiendo de si la palabra es especial o no.
- Para las respuestas especiales se llama al archivo AI.php.

#### api/inbenta/authentication.php
- Se encarga de la authentication con la API y de hacer requests al endpoint conversation. Devuelve una respuesta con o sin flag de no-results o una respuesta de Session expirada.

#### api/AI.php
- Se encarga de darle inteligencia adicional al Bot capturando palabras o casos especiales (como recibir 2 no-results seguidos) y devolviendo una respuesta mas adecuada
.
#### api/swapi/star_wars.php
- Devuelve datos de star wars para las respuestas especiales que necesita AI.php

#### api/helpers/curl.php
- Se encarga de hacer las peticiones curl