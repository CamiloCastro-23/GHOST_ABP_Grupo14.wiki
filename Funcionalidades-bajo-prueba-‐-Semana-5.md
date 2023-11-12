### Funcionalidades bajo prueba

A continuación, se listan las funcionalidades seleccionadas para este ciclo de pruebas de extremo a extremo (E2E), así como los escenarios de prueba de cada funcionalidad

1. **Iniciar sesión en el aplicativo Ghost**

Para la funcionalidad Iniciar sesión en el aplicativo Ghost, se contará con los siguientes escenarios de pruebas:

- El usuario inicia sesión con nombre de usuario y contraseña incorrectos
- El usuario inicia sesión solo con usuario
- El usuario inicia sesión solo con contraseña
- El usuario inicia sesión sin credenciales
- El usuario inicia sesión con credenciales validas

2. **Crear un nuevo Miembro**

Para la funcionalidad Crear nuevo Miembro se contará con los siguientes escenarios de pruebas:

- Crear miembro del sitio con el usuario del administrador (add yourself)
- Crear miembro del sitio
- Crear miembro del sitio con un usuario existente
- Crear miembro del sitio con un email inválido
- Cancelar la creación de un miembro

3. **Crear un nuevo Post**

Para la funcionalidad Crear un nuevo Post se contará con los siguientes escenarios de pruebas:

- El usuario crea un post
- El usuario crea un post con el ícono de Nuevo Post
- El usuario lista los posts en el menú admin de Ghost
- El usuario se dirige al formulario de Crear Post
- El usuario despliega la configuracion de un post
- El usuario ve el preview de un post antes de publicarlo

4. **Crear una nueva Página**

Para la funcionalidad Crear una nueva Página se contará con los siguientes escenarios de pruebas:

- El usuario crea una pagina
- El usuario visualiza la lista de páginas en el menú admin de Ghost
- El usuario se dirige al formulario de crear página
- El usuario despliega la configuración de una página
- El usuario ve el preview de una pagina antes de publicarla

5. **Administración del personal del Sitio**

Para la funcionalidad administración del personal del Sitio se contará con los siguientes escenarios de pruebas:

- Invitar staff al sitio sin digitar un email
- Invitar staff al sitio con el Role Contributor
- Invitar staff al sitio con el Role Editor
- Invitar staff al sitio con el Role Administrator
- Invitar staff al sitio con el Role Author


Esta batería de funcionalidades se implementará tanto con Cypress como con Kraken