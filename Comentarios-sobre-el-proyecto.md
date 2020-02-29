Comentarios sobre el proyecto:
- He elegido trabajar con cdn en lugar de proyecto mediante npm y webpacker ya que creo que es recomendado para un proyecto pequeño.
- Esto implica usar archivos .js menos modulables que los .vue para crear los componentes.
- He usado Axios para la función Ajax ya que Vue resource esta mas abandonado.
- He elegido Bootstrap para un diseño mas rápido de desarrollar y responsive.

Mejoras posibles:
- Mejorar el ciclo de vida de las variables de session.
- Abstraer el código en diferentes archivos para cumplir el principio de responsabilidad única sobretodo en el frontend.
- Controlar los errores o los time out en las request a las api (swapi a veces no devuelve bien la request o tarda mucho)
- Esconder api credentials con .gitignore

Bugs pendientes:
- Arreglar el problema de session expirada

Estos son los endpoints que he testeado con postman para aprender como configurar la API de inbenta:
https://documenter.getpostman.com/view/10059320/SzKZsbRo
