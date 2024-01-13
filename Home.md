# Bienvenida
Este framework está hecho con mucho cariño para mis estudiantes en udemy, es el manual definitivo con el cual vamos a acompañar las clases.  Si durante el curso en video hago referencia al material, lo mas seguro es que se encuentre acá.

En esta sección te explicaremos y dejaremos anotaciones sobre los temas que desarrollaremos a lo largo de este curso.
Este curso esta diseñado para estudiantes de nivel intermedio, necesitas al menos haber practicado temas como la configuración de entornos (Windows/Linux/iOS) aunque este curso esta hecho en Windows, todo tiene su equivalente en las otras plataformas.
Es necesario que entiendas un poco de lógica de programación y/o Java como tal, no tienes que ser un experto, solo no necesario para que puedas seguir el ritmo de este curso.

También un poco de control de versiones, en este caso usaremos git para gestionar el framework.
Si es tu primera vez, puedes continuar igualmente pero promete que vas a detenerte, para internalizar algunos conceptos y buscar un poco de información extra para complementar. No te preocupes, lo vas a lograr.

***

### Tools que necesitaremos:

-	Java 11 : https://www.oracle.com/java/technologies/downloads/#java11
-	Maven : https://maven.apache.org/download.cgi 
-	Intellij (Community Edition) yo estoy utilizando la versión 2021.3.3, pero puedes usar la que te haga sentir mas cómodo. https://www.jetbrains.com/es-es/idea/download/download-thanks.html?platform=windows&code=IIC
-	Git

***

### Truco:

Pueden instalar la mayoría de estas herramientas casi automáticamente usando chocolatey.
https://chocolatey.org/install#individual


***

### Skeleton con Maven Archetype

Cuando hablamos de Skeleton nos referimos a la estructura básica que tendrá nuestro framework, algo con lo que podamos empezar. En esta ocasión decidí empezar a usar Maven Archetype, con el cual podemos decirle a Maven que nos baje desde su repositorio una estructura basica de framework con la que podamos empezar a desarrollar.

Anota estos parámetros van a ser útiles más adelante:

`<groupId>udemy.test</groupId>`
`<artifactId>udemy.cucumber</artifactId>`
`<version>1.0-SNAPSHOT</version>`
`<packaging>jar</packaging>`
`<name>udemy.test.framework</name>`

`--------`
`<groupId>io.cucumber</groupId>`
`<artifactId>cucumber-bom</artifactId>`
`<version>7.11.0</version>`



![image](https://github.com/MervinDiazLugo/Java-Selenium-Cucumber-Test-Framework/assets/13653183/275d5fd7-936f-44d5-89ba-0a4e7da5edd5)





