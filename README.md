# Hola Mundo (Spring Boot, Java 17, Maven)

Aplicación web mínima que responde `Hola Mundo` en `GET /` (puerto 8080).

## Compilar y probar
```
mvn -B package
```
Genera `target/holamundo.jar`.

## Ejecutar en local
```
java -jar target/holamundo.jar
```
Después abrir http://localhost:8080

## Pasos para usar el Dockerfile creado
1 - Abrir en la terminal la carpeta donde se encuentra el Dockerfile, en este caso la carpeta xxxxxxx
2 - Una vez en la carpeta, iniciamos nuestra aplicacion docker y a continuación debemos ejecutar el siguiente comando en nuestro terminal
```
docker build -t holamundo:local -f Dockerfile .
```
3 - Una vez ejecutado dicha linea de comandos, ya nos habremos bajado nuestra imagen docker a partir del Dockerfile, ahora para arrancar nuestra imagen en un contenedor pondremos lo siguiente
```
docker run --rm -p 8080:8080 holamundo:local
```
5 - Ya tendrias tu aplicacion holamundo arrancada en tu docker, para probarla solo tendrias que escribir en tu navegador localhost:8080 y ya se veria la app funcionando en tu navegador.

## ¿Que Herramienta SAST he elegido y porque?
En este caso he elegido la herramienta CodeQL, ya que tras investigar ambas, he llegado a la conclusion, de que CodeQL es mas facil de implementar en el proyecto al tener una integracion nativa con github a traves de actions, como las utilizadas en el WF, ademas no depende de contenedores docker externos, y tiene una perfecta integracion con la pestaña security de Github para analizar problemas. ademas de ser mas consistente al compilar el proyecto de nuevo y construir una base de datos. Eso si, esto tambien es una desventaja, ya que lo hace mas lento que semgrep.

## ¿Cual es la diferencia entre cobertura de tests y análisis SAST?
La principal diferencia, es que la cobertura de tests, como su nombre indica comprueba cuanto porcentaje de codigo es capaz de cubrir los test de tu aplicación, es decir si pasas 3 tests pero son solo de 1 clase, de dos que tiene el proyecto, puedes obtener el 50% de cobertura total de tests como maximo. Y un analisis SAST, es la herramienta que nos permite ver la calidad de nuestro codigo, es decir, si este tiene codeSmells, vulnerabilidades, entre otros.