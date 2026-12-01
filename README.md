# GrupoC_escapa-de-la-chamba_rodas-josue
## Integrantes: 
- Candelario Wilson(wilsoncandelario33)
- Rosado Cristopher (cristopherrosado174-source)
- Alvarado Eli (Franks1-create)
- Gomez Juan (Thecashff)
- Lopez Cristopher (Cristop2045G)
- Chele Angel (junior02chele-creator)
- Rodas Josue (jordanFaKe25) 
.
## Introducción:

Nuestro proyecto está inspirado en una fábrica de chocolate que, durante el desarrollo del juego, se ve afectada por un sabotaje que provoca la explosión de uno de sus tostadores y ocasiona daños importantes en las instalaciones. A partir de este acontecimiento, los jugadores deberán encontrar la manera de escapar de la fábrica, superando diferentes obstáculos, resolviendo acertijos y completando desafíos que encontrarán a lo largo de la partida. La historia busca mantener al jugador atento y motivado, ya que cada etapa representa un nuevo reto que deberá superar para continuar avanzando.

Además del entretenimiento, este proyecto tiene como propósito crear una forma más dinámica e interesante de acercarnos al mundo de la programación y la codificación de videojuegos. A través de su desarrollo, buscamos poner en práctica nuestros conocimientos y comprender mejor cómo funcionan los diferentes elementos que componen un videojuego, desde las mecánicas de movimiento hasta la interacción con los escenarios y los sistemas de respuesta.

Por otro lado, queremos darle un enfoque diferente al aprendizaje de las matemáticas, especialmente al área de cálculo. Para avanzar de una etapa a otra, los jugadores deberán resolver ejercicios relacionados con derivadas e integrales, los cuales estarán integrados en distintas situaciones dentro de la fábrica. De esta manera, los conocimientos matemáticos no se presentan como simples actividades académicas, sino como parte fundamental de la experiencia de juego. Cada respuesta correcta permitirá superar un obstáculo y acercarse un poco más al objetivo principal: escapar de la fábrica.

También buscamos fomentar el trabajo en equipo, la comunicación y la capacidad para resolver problemas, ya que los jugadores deberán colaborar para superar los desafíos que se presenten durante la partida. Consideramos que aprender no tiene por qué ser una actividad monótona o aburrida; por eso, nuestra propuesta consiste en combinar la educación con la diversión, creando un entorno en el que los estudiantes puedan practicar sus conocimientos mientras disfrutan de una experiencia interactiva.

Tabla explicativa:
| ID | Tipo de requisito | Descripción del requisito | Caso de prueba propuesto | Resultado esperado |
|---|---|---|---|---|
| RF-01 | Funcional | En el lobby, los jugadores se unen a un equipo parándose en la plataforma de su color. Cada plataforma acepta como máximo 5 personas y, cuando se llena, el juego lleva al equipo completo a su zona de la fábrica. | Subimos 5 jugadores a la plataforma de un mismo equipo y esperamos. Después intentamos meter a un sexto jugador. | Los 5 jugadores aparecen juntos en la zona de su equipo. El sexto no puede entrar y queda fuera de la plataforma. |
| RF-02 | Funcional | Para pasar de una sala a otra, el equipo debe resolver el ejercicio que aparece en la puerta, eligiendo entre 4 opciones que cambian de orden cada vez. Solo el capitán puede responder, y si se equivoca el equipo pierde 1 minuto y 30 segundos de su tiempo. | El capitán elige la respuesta correcta en una puerta y una incorrecta en otra. Luego un jugador que no es capitán intenta responder. | Con la respuesta correcta se abre la puerta; con la incorrecta, al equipo se le descuentan 90 segundos. El jugador que no es capitán no puede elegir ninguna opción. |
| RF-03 | Funcional | Cuando los equipos terminan sus zonas, pasan a la arena, donde se les plantea un ejercicio final. El primer equipo que lo resuelva correctamente gana la partida. | Llevamos a dos equipos a la arena al mismo tiempo. Uno de ellos responde bien el ejercicio final primero; el otro lo responde después. También probamos dar una respuesta incorrecta. | El juego anuncia como ganador al primer equipo que resolvió bien el ejercicio y el segundo ya no puede ganar. Si la respuesta es incorrecta, el equipo debe seguir intentando. |
| RNF-01 | No funcional | El juego tiene que poder jugarse no solo en computadora, sino también con gafas de realidad virtual, sin que el jugador quede trabado en ninguna parte por usar otro dispositivo. | Jugamos una partida corta usando solo un mando: entrar a un equipo, abrir un cajón y responder el ejercicio de una puerta. Luego repetimos lo mismo con las gafas VR. | Se pueden hacer todas esas acciones sin usar teclado ni ratón, tanto con el mando como con las gafas. |
| RNF-02 | No funcional | Como muchos estudiantes no tienen computadoras potentes, el juego debe correr bien en equipos de gama baja: sin bajar de 30 FPS y tardando como máximo 10 segundos en cargar cada zona. | En una laptop de gama baja, entramos a una zona y jugamos unos 5 minutos, revisando los FPS con el monitor de Roblox y cronometrando cuánto tarda en cargar. | El juego se mantiene en 30 FPS o más, la zona carga en 10 segundos o menos y no se cierra en ningún momento. |

## Referencias

[TPE4_Requerimientos_y_pruebas](https://github.com/JordanFaKe25/MI-PRIMER-REPOSITORIO-JOSUE-RODAS/blob/main/grupoC_escapa-de-la-chamba_rodas-josue/TPE4_Requerimientos_y_Pruebas.pdf)


