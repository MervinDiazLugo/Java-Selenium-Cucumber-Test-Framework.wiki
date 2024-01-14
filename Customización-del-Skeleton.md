# Customización del Skeleton

Este es el esquema base de nuestro projecto, orientado a la reutilizacion de este mismo framework para practicamente cualquier projecto de automation.

> root folder
> > .idea (carpeta de intellij creada automaticamente)
> > src (source base java)
> > > test
> > > > java
> > > > > config (Clases base para todos los projectos de automation)
> > > > > udemy (acá van los archivos del projecto)
> > > > > runers
> > > > > > web (clases con nuestros runners basados en web, mas adelante podemos ver como podriamos incorporar para APIs)
> > > > > test (implementaremos una clase para probar ciertos metodos que incorporaremos al framework)
> > > > > web
> > > > > > > Page(crearemos clases que en conjunto con PageObjects.class ejecutaran las acciones que necesitaremos para completar nuestras pruebas)

> > > > > > > PageObjects (implementaremos locators del DOM del portal/sitio web/aplicacion relacionado a nuestro proyecto

> > > > > > > > StepDefinitions (Desarrollaremos el Hook.class y los diferentes steps definitions relacionados a los steps (given-then-when-and) de nuestros features de cucumber.

> > > > resources (aca dentro va practicamente todo lo que no es codigo como tal, sino archivos relacionados a nuestro proyecto, data, binarios...) tambien los feature files que son las definiciones que escribiremos en cucumber.

> > > > > >  udemy (aca los .features de cucumber)






***


![image](https://github.com/MervinDiazLugo/Java-Selenium-Cucumber-Test-Framework/assets/13653183/f9fb4297-b3ff-4ed0-a41b-4aefdf77ae2a)

esto lo analizaremos a fondo durante los videos en Udemy.

***
