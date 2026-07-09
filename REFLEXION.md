# Reflexión — Lección 1: Del diseño a la implementación

## El rol del front-end en este proceso

Trabajar en este proyecto mostró en la práctica algo que en teoría suena obvio pero que se siente distinto cuando lo vivís: el front-end no es "traducir un diseño a código" en un solo sentido. Es una ida y vuelta constante.

Arranqué construyendo la landing directamente en código, sin un prototipo cerrado de antemano. Esto tuvo una ventaja: pude iterar rápido sobre la estructura (HTML semántico, metodología BEM, arquitectura SASS) sin esperar a que el diseño estuviera "terminado". Pero también mostró la desventaja real de saltarse el paso del prototipo: sin un Figma de referencia, tomé decisiones de diseño (paleta de colores, tipografía, espaciados) que después tuve que rehacer por completo cuando armé el prototipo real y noté que no coincidían.

Una vez que tuve el prototipo en Figma, el trabajo cambió de naturaleza. Ya no era "inventar" un diseño razonable, sino **traducir con precisión** decisiones ya tomadas: colores exactos (`#1443BA`, no un azul aproximado), tamaños en píxeles exactos (40px de separación entre un ícono y un título, no "más o menos un espacio mediano"), pesos tipográficos exactos (Regular vs SemiBold, que a simple vista pueden parecer iguales pero no lo son). Ahí entendí que gran parte del trabajo de front-end no es creativo, es de **precisión y verificación**: usar las herramientas de inspección de Figma, medir en vez de adivinar, y comparar el resultado renderizado contra el diseño original en vez de confiar en que "se ve parecido".

También aprendí que el diseño y el código se corrigen mutuamente. Encontré errores reales en el proceso —un menú mobile que no colapsaba del todo por un problema de padding con `max-height`, clases de Bootstrap que pisaban silenciosamente mis propios estilos por coincidir en el nombre (`.card`, `.navbar`, `.btn`)— que no se hubieran detectado solo mirando el diseño; hizo falta llevar el código a un navegador real y comprobar el comportamiento.

**Conclusión:** el front-end funciona como el punto donde el diseño se vuelve verificable. Un diseño en Figma puede verse perfecto y aun así esconder inconsistencias (como un color que cambia sin querer entre pantallas, o un espaciado que no se definió) que sólo aparecen cuando alguien tiene que convertirlo en algo que realmente funcione en un navegador. Esa fricción entre lo que el diseño "dice" y lo que el código "hace" es, en el fondo, el trabajo.
