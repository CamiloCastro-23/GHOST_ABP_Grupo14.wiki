### Conclusiones sobre el uso de Cypress en este ciclo de pruebas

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
