# Herramientas de análisis estático de código para detección de vulnerabilidades

En esta práctica investigaremos algunas herramientas de análisis estático de código para detección de  vulnerabilidades.

Utilizaremos un proyecto basado en *NodeJS*.

## GitHub Dependabot 

DependaBot es una herramienta proporcionada por GitHub que se encarga de realizar análisis de dependencias de código en
proyectos Open Source.

![](/resultado_imagenes/PR9-01.png "")

![](/resultado_imagenes/PR9-02.png "")

Nos está indicando que las versiones de los paquetes se deberían actualizar a versiones superiores más actualizadas:

Updates qs from 0.6.6 to 6.14.1 

Updates body-parser from 1.15.2 to 1.20.4 

Updates express from 4.0.0 to 4.22.1

## Renovate

![](/resultado_imagenes/PR9-03.png "")

Aquí tenemos otra lista de paquetes que deberíamos actualizar, más fácil de utilizar ya que tenemos todas las actualizaciones a realizar en una misma pantalla.

## eslint

![](/resultado_imagenes/PR9-04.png "")

Nos advierte que la línea 47 existe un child_process.exec()

exec(`ping -c 4 ${host}`, (error, stdout) => {

Un atacante podría enviar ; rm -rf / en el parámetro host.

## SonarQube

![](/resultado_imagenes/PR9-05.png "")

![](/resultado_imagenes/PR9-06.png "")

Estas vulnerabilidades están en nuestro código, nos indica cuales son y como solucionarlas.

## npm Audit

![](/resultado_imagenes/PR9-07.png "")

Para corregir algunos problemas nos sugiere utilizar el comando: npm audit fix

Para corregir otros, deberíamos utilizar el comando: npm audit fix --force

El segundo comando realizaría más cambios, pero es posible que inutilizara el código al actualizar tantos paquetes y dependencias.

![](/resultado_imagenes/PR9-08.png "")

## Preguntas finales

Para finalizar, contesta a las siguientes preguntas:

- Si quisieras detectar qué librerías o dependencias son vulnerables en tu proyecto, ¿qué herramientas de las estudiadas utilizarías?

* GitHub Dependabot 
* Renovate 
* npm Audit

- Si quisieras detectar vulnerabilidades en el código propio del proyecto, ¿qué herramientas de las estudiadas utilizarías?

* SonarQube Cloud 
* eslint-plugin-security

# Instrucciones de entrega 

Deberás crear un fichero llamado `resultado.md` con la respuesta a las preguntas, junto con una carpeta `resultado_imagenes` donde adjuntes las capturas, convenientemente enlazadas en el archivo de respuesta.

Incluye también en `resultado.md` un *enlace al repositorio público* donde has hecho las pruebas.

https://github.com/CesarCiberseguridad/practica9/tree/main

Abre un issue y nómbrame mediante `@albertofuentes74` al terminar.

