# Deployar un proyecto Spring Boot en Heroku desde GitHub

1. Vamos al dashboard de heroku [Aqui](https://dashboard.heroku.com/apps)

2. Clic en el botón `New`, seleccionamos `Create New App`

3. Vamos a ver una la pagina de deploy, seleccionamos el botón `GitHub` (Nos va a pedir que nos conectemos a nuestra cuenta de GitHub para sincronizarla con Heroku)

4. Después debemos seleccionar los datos de `Search for a repository to connect to`
* En el primer dropdown seleccionamos nuestro perfil de Github (Auto selecciona con el que nos sicronizamos)
* Para el segundo campo ingresamos el repositorio donde esta nuestra API en Spring Boot y presionamos el botón `Search`

5. En `Enable automatic deploys from GitHub`, seleccionamos la rama que queremos deploya y presionamos el boton `Enable Automatic Deploy` si asi deseamos despues de cada commit a la rama seleccionada.

6. En `Deploy a GitHub branch`, presionamos el botón `Deploy Branch`

7. Si todo sale bien veremos algo como la imagen de abajo, y presionamos el botón `View` para ir al app.

![awesome](https://s13.postimg.org/82ghflzfb/deploy_heroku.png)

10. Referencias
  * [britter](https://github.com/britter/spring-boot-heroku-demo)
  * [Nicatronica](https://www.youtube.com/watch?v=mHrhKri01n8)

***



> Create by Ariel Duarte 
> 31/10/2016