# Fábula Pedrito y el Lobo (index.html)

Joaquin Sahonero · Realidades Extendidas y Experiencias Inmersivas · UGM · 2026

## 1 · Qué es

Una experiencia que busca ver el peso de las decisiones y las oportunidades que tenemos de tener una decisión correcta

- Palabra que busco transmitir: Honestidad

## 2 · Cómo se usa

- Enlace a la escena: https://joaquinsahonero.github.io/fabula_final/
- Dispositivo pensado: computador / teléfono
- Al entrar: El inicio marca una pequeña introducción que contextualiza las tareas de pedrito mientras sus padres salen a la villa, es muy importante que pedrito cuide del rebaño mientras sus padres se encuentran ausentes, el usuario tiene una lista de controles antes de iniciar la escena y una nota de objetivos que marca la dirección de la experiencia.

## 3 · Cómo está hecha

- Herramienta: A-Frame, publicado en GitHub Pages.
- Archivos que usé:

| Archivo | Qué es | De dónde salió | Licencia |
|---|---|---|---|
| assets/models/silla.glb | Modelo 3D | proporcionado por el docente
| assets/models/oveja.glb | Modelo 3D | descargado de la web Cgtrader https://www.cgtrader.com/free-3d-models/animal/mammal/low-poly-cartoon-sheep
| assets/models/balde.glb | Modelo 3D | descargado de la web Cgtrader
| assets/models/saco.glb | Modelo 3D | descargado de la web Cgtrader
| assets/models/barril.glb | Modelo 3D | descargado de la web Cgtrader
| assets/audio/ambiente.mp3 | Sonido ambiente | Pixabay
| assets/audio/oveja.mp3 | Sonido al click | Pixabay

## 4 · Decisiones

- Qué decidí y por qué: 

Decidí realizar un montaje que contextualice de manera simple la villa junto con la casa de pedrito junto al granero, el ambiente es un lugar montañoso donde puedan haber animales salvajes que deseen atacar al rebaño y su familia se encargue de protegerlo, al estar ausentes sus padres pedrito depende de los aldeanos, la idea es que el usurio por las mecánicas de la escena tenga la potestad de ser responsable con sus tareas o evadir sus responsabilidades, para que el usuario no tenga mucho tiempo de espera lo ideal es que tenga algo que realizar al no saber si vendrá el lobo dejo esa pequeña incertidumbre al usuario ante ser responsable o evadir.
- Qué cambió respecto de lo que propuse en la Solemne 2, y por qué:

Principalmente la composición y toda la disposición del ambiente a parte del diseño de las interacciones con el usurio y el nivel de agencia que se le puede otorgar para navegar por la experiencia, ahora se entiende lo que puede hacer el usuario y existe una dirección simple de las tareas e indicaciones para la tarde de pedrito, por otro lado ya se trabajaron las mecánicas y el estado de direcciones que pueda tener el usuario y actualmente necesita de pruebas de usuarios para ajustar el nivel de dificultad o si necesita agregar cosas para clarificar la dirección y a parte las reacciones de los elementos dentro de la escena.

## 5 · Testing

Video del recorrido: https://ugmchile-my.sharepoint.com/:v:/g/personal/francisco_sahonero_estudiante_ugm_cl/IQDdOnphq8dJRKf3NJ3dt9v_AbOyhJZ2_CmSRPl_KVu8DtI?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=UUQgkm

| Prueba | Resultado | Ajuste que hice |
|---|---|---|
| Abrir el enlace en ventana privada | Carga sin quedar en blanco. | Abre correctamente al ejecutarse en Pc abre sin problemas | Los problemas de audio previos en la solemne 2 eran por mover de directorio el archivo mp4
| Dispositivo elegido | PC/ teléfono | ejecutó efectivamente, en teléfono no se hicieron pruebas | es necesario revisar si corre bien en teléfono
| Interacciones, una por una | Los objetos responden para poder identificarlos correctamente dentro de la escena, las interacciones complejas funcionan, hay que realizar ajustes dependiendo de los test de usuarios | falta ajustar los tiempos de las interacciones y eventos dentro de la escena dependiendo del feedback del usuario |
| Sonido con audífonos | El sonido de la oveja suena correctamente y el sonido ambiental funciona. | se corrigió el problema desde la carga del archivo, el código era correcto |
| Fluidez del recorrido | La escena se reproduce de manera fluida | pese a la cantidad de elementos dentro de la escena carga correctamente en poco tiempo, esto se encuentra dentro de los parámetros esperados iniciales |
| Entrar como si fuera la primera vez | El usuario tiene contexto y una introducción para poder navegar dentro de la escena y los objetivos dentro de la experiencia | las interacciones necesitan ser ajustadas dependiendo de las pruebas con usuarios para mejorar la calidad de la escena. |

## 6 · Uso de IA

- Qué le pedí a la IA:
Para este apartado le pedí a claude que me asistiera con encontrar errores de código al momento de ver problemas dentro de la escena, ajustando el código que generalmente eran problemas de sintaxis que a simple vista no me percaté al momento de escribir el código, además me ayudo a generar un script para revisar los materiales si contienen el metallness y el rough bien ajustado para evitar problemas de visualización de los modelos.
Para optimizar el trabajo le pedi a claude AI ayuda para la escritura del código y la generación del corral de ovejas a partir de un GLB cargado dentro del repositorio.
ClaudeAi me ayudó a generar las colisiones y muchos de los elementos para cargar la ambientación mediante código que funcionan como place holders para futuros modelos propios.
- Qué hice yo y qué cambié de lo que me entregó:
Claude me ayudo mucho al entregar el código base y como instrucción extra me dejó señaladas las partes necesarias para ajustar parámetros de las mecánicas para no requerir instrucciones para generar un nuevo código, los elementos se encuentran clasificados y con comentarios para cada elemento y con la posibilidad de entender los cambios, cosa que me permitio realizar ajustes pertinentes para las diferentes pruebas de desempeño.

## 7· Pendientes post examen (act 16-12-26)

MVP corral de ovejas (genera bastante ambiente y ayuda con la inmersión)

- Lo que falta, en orden de importancia.

1. Realizar pruebas con usuarios para ver los tiempos de cada evento.
2. Reemplazar los modelos place holders dentro del código por los modelos finales de la escena.
3. Pulir las mecánicas una vez se reacomoden los nuevos objetos.
4. Revisar las colisiones del usuario ante la actualización de los elementos.
