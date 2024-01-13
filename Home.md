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

**Aclaro que durante el curso dedicaremos un par de clases para explicar cada una de las herramientas.**
***

### Skeleton con Maven Archetype

Cuando hablamos de Skeleton nos referimos a la estructura básica que tendrá nuestro framework, algo con lo que podamos empezar. En esta ocasión decidí empezar a usar Maven Archetype, con el cual podemos decirle a Maven que nos baje desde su repositorio una estructura basica de framework con la que podamos empezar a desarrollar.


### Pasos para instalar el Skeleton con Maven Archetype.

Para esto debes tener configurado maven en tu sistema operativo, en este punto esto ya se debe haber realizado en una clase anterior.

Primero debes crear una ruta donde vas a trabajar con tu framework y ábrela desde el terminal, entonces:

0. Abre la consola (CMD / powershell / bash) y escribe cd y la ruta. por ejemplo:

`cd C:\ ` --> moverse disco C:\

`mkdir udemy.testFramework` --> crear una carpeta en disco  C:\

`cd udemy.testFramework` --> moverse a la carpeta udemy.testFramework

debe verse mas o menos asi:

![image](https://github.com/MervinDiazLugo/Java-Selenium-Cucumber-Test-Framework/assets/13653183/8abc5b8b-0033-4ced-9f07-05ef81ea4d48)

**Continuamos:**

1.  y escribe o pega:

`mvn archetype:generate`

* La consola te debe devolver algo como:

`Choose a number or apply filter (format: [groupId:]artifactId, case sensitive contains):`

2. Escribe:
Cucumber

en este punto debe verse así, hasta ahora el projecto de **io.cucumber** es el numero 13:

![image](https://github.com/MervinDiazLugo/Java-Selenium-Cucumber-Test-Framework/assets/13653183/056343d2-e4d1-46b2-9961-8230f1279435)


3. En este punto toca elegir o parametrizar la version de nuestro framework:
Anota estos parámetros van a ser útiles más adelante:

* io.cucumber version = 7.11.0 (71)
* groupId = udemy.test
* artifactId = udemy.cucumber 
* version = 1.0-SNAPSHOT
* name = udemy.test.framework

Ejemplo:
La version de io.cucumber es 7.11.0 -> la cual esta en la posición 71

![image](https://github.com/MervinDiazLugo/Java-Selenium-Cucumber-Test-Framework/assets/13653183/d0c6f09e-4c30-463f-9d54-e80a425905c3)

Al finalizar, nos pedirá aceptar y creara el skeleton en la ruta que establecimos.

![image](https://github.com/MervinDiazLugo/Java-Selenium-Cucumber-Test-Framework/assets/13653183/017baa8b-9d63-4136-b441-9ca0ada92689)

Solo queda abrirlo con intellij para comenzar a trabajar:

![image](https://github.com/MervinDiazLugo/Java-Selenium-Cucumber-Test-Framework/assets/13653183/eb985471-7c05-4289-82b2-f0696c94e728)

Sencillo no?








***

![image](https://github.com/MervinDiazLugo/Java-Selenium-Cucumber-Test-Framework/assets/13653183/275d5fd7-936f-44d5-89ba-0a4e7da5edd5)





