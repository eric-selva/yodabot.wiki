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
- Esconder api credentials con .gitignore
