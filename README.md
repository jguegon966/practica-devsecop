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

## ¿Que Herramienta SAST he elegido y porque?
En este caso he elegido la herramienta CodeQL, ya que tras investigar ambas, he llegado a la conclusion, de que CodeQL es mas facil de implementar en el proyecto al tener una integracion nativa con github a traves de actions, como las utilizadas en el WF, ademas no depende de contenedores docker externos, y tiene una perfecta integracion con la pestaña security de Github para analizar problemas. ademas de ser mas consistente al compilar el proyecto de nuevo y construir una base de datos. Eso si, esto tambien es una desventaja, ya que lo hace mas lento que semgrep.

## ¿Cual es la diferencia entre cobertura de tests y análisis SAST?
La principal diferencia, es que la cobertura de tests, como su nombre indica comprueba cuanto porcentaje de codigo es capaz de cubrir los test de tu aplicación, es decir si pasas 3 tests pero son solo de 1 clase, de dos que tiene el proyecto, puedes obtener el 50% de cobertura total de tests como maximo. Y un analisis SAST, es la herramienta que nos permite ver la calidad de nuestro codigo, es decir, si este tiene codeSmells, vulnerabilidades, entre otros.