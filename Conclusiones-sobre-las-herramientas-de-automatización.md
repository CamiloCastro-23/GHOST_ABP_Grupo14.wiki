### Conclusiones y análisis sobre el uso de Cypress para este ciclo de pruebas

De las opciones que estaban disponibles para ejecutar las pruebas de extremo a extremo de este ciclo de pruebas, escogimos Cypress sobre herramientas como Playwhright y Puppeteer para realizar las pruebas sobre el CMS Ghost. Lo anterior se debe a que Cypress es una herramienta muy popular, con lo cual adquiriríamos más experiencia en su uso, y también es una herramienta relativamente más fácil de configurar con proyectos de JavaScript y aplicaciones web. De igual manera, Cypress proporciona una interfaz gráfica interactiva en tiempo real durante la ejecución de las pruebas, permitiendo así la inspección del navegador mientras las pruebas se están ejecutando. Adicionalmente, el uso de un Gherkin con los patrones Given-When-Then y el uso del patrón PageObject para desacoplar el código donde se definen los pasos es una práctica común que se puede implementar en esta herramienta para estructurar y escribir pruebas de manera más legible y mantenible.

Siguiendo esta línea de pensamiento, podemos realizar las siguientes consideraciones positivas en cuanto al uso de Cypress para realizar las pruebas de extremo a extremo sobre el CMS Ghost:

1. Por un lado, Cypress es una herramienta que nos permite usar un Gherkin con los patrones Given-When-Then nos proporciona una estructura clara y legible que facilita la escritura y lectura de pruebas, y el Page Object Model (POM) ayuda a encapsular la lógica de interacción con la interfaz de usuario, mejorando la modularidad y reutilización del código.

2. De igual forma, Cypress ofrece una interfaz interactiva en tiempo real durante la ejecución de pruebas, lo que facilita la depuración y la comprensión del flujo de prueba. Así, la ejecución visual de Cypress permite ver exactamente lo que está sucediendo en cada paso de la prueba.

3. En términos de soporte, encontramos que Cypress tiene una documentación extensa y una comunidad activa que facilita el aprendizaje y la resolución de problemas.

4. Cypress es conocido por su capacidad para manejar pruebas E2E de manera rápida y robusta. Adicionalmente, el uso de Page Object ayuda a reducir la duplicación de código y mejora la mantenibilidad de las pruebas.

Si bien Cypress nos ofrece las anteriores ventajas, hay que destacar también que puede presentar algunas desventajas o aspectos negativos a la hora de ejecutar pruebas de extremos a extremo:

1. En cuanto a soporte para varios navegadores, Cypress se centra principalmente en Chrome, Edge, Electron y Firefox (Windows), y solamente soporta Chrome y Firefox en Mac, lo cual no representó un inconveniente en la batería de pruebas que se hicieron en este ciclo, pero podría no ser la mejor opción para implementar pruebas particulares sobre otros navegadores ().

2. Hemos encontrado que Cypress se actualiza con frecuencia, lo cual es beneficioso para recibir nuevas funciones, pero también puede generar que se requieran actualizaciones de manera frecuente en los scripts de prueba.

3. Para aprovechar al máximo Cypress, se necesita conocimiento de JavaScript, lo cual representa una barrera para aquellos que no tienen experiencia en este lenguaje.

Teniendo en cuenta las consideraciones anteriores, tanto de aspectos positivos como negativos, así como las limitaciones de la aplicación bajo pruebas y las características de las funcionalidades de este ciclo, llegamos a la conclusión de que Cypress fue una muy buena opción para realizar las pruebas sobre el CMS Ghost, ya que, junto con los patrones Given-When-Then y PageObject, la herramienta nos permitió diseñar los escenarios de prueba de una manera relativamente fácil y aplicarlos de manera exitosa.


### Conclusiones y análisis de la Herramienta de Pruebas Automatizadas Kraken

Kraken fue la herramienta de automatización de pruebas de extremo a extremo que se nos pidió utilizar de manera obligatoria. Es una herramienta que no cuenta con la popularidad de las demás herramientas de las cuales disponíamos para este ciclo de pruebas, pero como grupo afrontamos esta limitación como un reto que nos podía aportar mucha experiencia en el campo de las pruebas E2E, pues las herramientas de automatización evolucionan constantemente y hay que adaptarse a estos cambios. De igual manera, Kraken es una herramienta que tiene sus propias particularidades. Adicionalmente, Krakn integra los patrones Given-When-Then y PageObject, lo cual hace que su código se pueda ordenar de manera cómoda. A continuación, se detallan las consideraciones positivas y negativas surgidas de este ciclo de pruebas a partir del uso de Kraken para realizar pruebas automatizadas en la aplicación bajo pruebas Ghost.

Teniendo en cuenta lo anterior, encontramos algunas ventajas en el uso de Kraken como herramienta de automatización de pruebas de extremo a extremo:

1. Enfoque de Pruebas de Caja Negra: Kraken se destaca como una herramienta que realiza pruebas de caja negra, lo que significa que evalúa la funcionalidad de la aplicación desde la perspectiva del usuario final, sin acceder al código fuente. Esto es beneficioso para evaluar la aplicación desde un punto de vista más realista.

2. Soporte para Aplicaciones Móviles y Web: a lo largo de nuestro procseo de aprendizaje y exploración sobre Kraken, encontramos que es una herramienta de código abierto que ofrece capacidades para realizar pruebas automáticas tanto en aplicaciones móviles para Android como en aplicaciones web. Esta versatilidad es crucial, especialmente si la aplicación bajo prueba tiene componentes tanto móviles como web.

3. Uso de Appium y Cucumber: La integración de Appium y Cucumber en el proyecto de Kraken es una ventaja significativa. Appium es una biblioteca popular para realizar pruebas en dispositivos móviles, mientras que Cucumber permite la especificación de escenarios de prueba en un formato que se asemeja al lenguaje natural, facilitando la comprensión y colaboración entre los miembros del equipo.

4. Escenarios con Intercomunicación y Ejemplos: Kraken es capaz de manejar escenarios donde se requiere la intercomunicación entre usuarios o dispositivos. La capacidad de especificar escenarios mediante ejemplos proporciona una forma clara y expresiva de describir el comportamiento esperado de la aplicación.

5. Soporte Multi-Navegador: Kraken utiliza ChromeDriver y Chrome como navegador web predeterminado, pero también brinda soporte para Firefox y Geckodriver. Esto proporciona flexibilidad al permitir la ejecución de pruebas en diferentes navegadores según las necesidades del proyecto.


Sin embargo, y a pesar de las consideraciones positivas anteriormente mencionadas, encontramos también algunas desventajas en la herramienta, partiendo de nuestra corta experiencia en su uso y sobre todo desde una perspectiva de comparación con las demás herramientas:

1. Limitaciones en la Variedad de Navegadores: aunque Kraken admite múltiples navegadores, la variedad puede no ser tan extensa como la de algunas otras herramientas, siendo incluso menor que la de Cypress. Esto podría ser una consideración importante si la aplicación bajo prueba requiere pruebas en navegadores menos comunes. Sin embargo, para las funcionalidades que se probaron durante esta semana, hay que decir que esto no fue un inconveniente.

2. Posible Curva de Aprendizaje: dado que Kraken es una herramienta específica, poco conocida en comparación con Cypress, Puppeteer y Playwright, y también con su propia sintaxis y enfoque, hay que tener en cuenta que los equipos que no estén familiarizados con Appium y Cucumber se enfrentarán a una curva de aprendizaje al momento de usar esta herramienta.

3. Actualización de Dependencias: es importante tener en cuenta la necesidad de mantener las dependencias actualizadas. Las actualizaciones en Appium, Cucumber u otras dependencias podrían requerir ajustes en los scripts de prueba de Kraken. Sin embargo, al contar con implementación de los patrones Given-When-Then y PageObject, el código puede ser mantenido fácilmente.

Conclusión:

En general, Kraken se presenta como una opción sólida para realizar pruebas E2E, especialmente cuando se trata de aplicaciones móviles y web con requisitos de intercomunicación. La integración de Appium y Cucumber, junto con su enfoque de caja negra, hacen que Kraken sea una herramienta a considerar para proyectos que se alineen con estas características. Sin embargo, es importante evaluar la idoneidad de Kraken según las necesidades específicas del proyecto y la experiencia del equipo en las tecnologías utilizadas. En nuestro caso en particular, al no contar con funcionalidades que dependieran de interacciones entre múltiples usuarios, probablemente no pudimos aprovechar todas las ventajas que esta herramienta nos brinda. De cualquier manera, Kraken cumplió con su objetivo y fue suficiente para realizar pruebas automatizadas en el sistema CMS Ghost, además de permitirnos adquirir más experiencia como equipo sobre una herramienta de automatización diferente, así como plantearnos retos interesantes a la hora de aprender sobre la implementación de pruebas de extremo a extremo.