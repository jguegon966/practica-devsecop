# Explicación logs
## log-01.log
Como podemos apreciar, lo que esta fallando en este log es la imagen, mas concretamente el acto de bajarse la imagen o pullerla en su contenedor, como podemos ver en la linea que dice: "Failed to pull image "ghcr.io/acme-devops/holamundo:2.3.0": rpc error: code = NotFound desc = failed to pull and unpack image "ghcr.io/acme-devops/holamundo:2.3.0": failed to resolve reference "ghcr.io/acme-devops/holamundo:2.3.0": ghcr.io/acme-devops/holamundo:2.3.0: not found". Al fallar el pull de la imagen, el deployment no es capaz de crear satisfactoriamente los pods.
Para resolverlo, comprobaria cual es la ultima version publicada de la imagen (tambien puedes poner "latest" y cogeria la ultima versión) y pondria un "kubectl set image" para indicarle la version correcta, o entraria al archivo "deployment.yml" si se tuviera acceso y cambiarlo desde ahí. Para comprobar que funciona haria de nuevo "kubectl get deployments -n dev-app" y "kubectl get pods -n dev-app"

## log-02.log
Como podemos ver en el siguiente log, lo que estan fallando son las credenciales, ya que no esta dando un error 403 no autorizado, mas comcretamente lo podemos apreciar en la siguiente linea: "Failed to pull image "ghcr.io/acme-devops/holamundo:latest": rpc error: code = Unknown desc = failed to pull and unpack image "ghcr.io/acme-devops/holamundo:latest": failed to resolve reference "ghcr.io/acme-devops/holamundo:latest": failed to authorize: failed to fetch anonymous token: unexpected status from GET request to https://ghcr.io/token?scope=repository%3Aacme-devops%2Fholamundo%3Apull&service=ghcr.io: 403 Forbidden". Tambien como podemos ver en la linea siguiente tras hacer un "kubectl get secrets -n pre", vemos como nos arroja un "No resources found in pre namespace.", es decir que no hay ningun recurso o credencial en dicho espacio.
Para solucionarlo tendriamos que crear las credenciales con "kubectl create secret" y una vez creadas, con la linea que vemos en el log de nuev, "kubectl get secrets -n pre" comprobamos si se han creado correctamente y volvemos a lanzar el aplly del archivo y comprobamos con "get pods" 

## log-03.log
En este log a diferencia del log2 vemos tambien un problema con las credenciales, pero en este caso el fallo es diferente, ya que tenemos un codigo de error 401 (unauthorized) y no un 403 (forbidden) como ocurria antes, de hecho si vemos mas abajo tenemos las credenciales creadas. el fallo lo vemos en la siguiente linea: "Failed to pull image "ghcr.io/acme-devops/holamudno:latest": rpc error: code = Unknown desc = failed to pull and unpack image "ghcr.io/acme-devops/holamudno:latest": failed to resolve reference "ghcr.io/acme-devops/holamudno:latest": failed to authorize: failed to fetch anonymous token: unexpected status from GET request to https://ghcr.io/token?scope=repository%3Aacme-devops%2Fholamudno%3Apull&service=ghcr.io: 401 Unauthorized"
Aqui vemos que el nombre de la imagen puede no estar correcto, ya que hacemos referencia a la imagen "ghcr.io/acme-devops/holamudno:latest" puede ser originado por un fallo al escribir el nombre "holamudno" en vez de "holamundo" de la imagen.
Para solucionarlo, podriamos utilizar los mismos comandos en la terminal que se comentan en el log1

## log-04.log
En este log vemos que el fallo es distinto a los demas, de hecho es un problema relacionado con la version de java que el contenedor intenta compilar como vemos en la siguiente linea tras hacer "kubectl logs holamundo-84c6b5d7f9-r5n8d -n dev-app": "Error: LinkageError occurred while loading main class org.springframework.boot.loader.launch.JarLauncher
java.lang.UnsupportedClassVersionError: org/springframework/boot/loader/launch/JarLauncher has been compiled by a more recent version of the Java Runtime (class file version 61.0), this version of the Java Runtime only recognizes class file versions up to 52.0".
Para solucionar el error habria que mirar en que version está el compilador del yml, y cambiarla a una version que permita compilar el .jar del proyecto, en este caso version 61.0 en vez de 52.0
Para comprobar su funcionamiento relanzamos con "kubectl apply" y el nombre del archivo, o haciendo un "kubectl rollout restart", y posteriormente un "kubectl get pods" o "deployments" y comprobar que se ha ejecutado correctamente

## log-05.log
En este log podemos apreciar como en la ultima linea, cuando vamos a ver que ocurre al fallar, el ultimo log creado intenta inicializar spring, pero al intentar inicializar falla, debido al limite de memoria que se le ha asignado al contenedor. podemos ver dichos limites aqui: "Limits:
      cpu:     500m
      memory:  64Mi
    Requests:
      cpu:        100m
      memory:     64Mi"
En este caso el describe pod no especifica de forma explicita el fallo, pero podemos ver en los limites y el request que la memoria esta en su limite y por eso falla al intentar arrancar spring.
Para solucionarlo deberiamos subirle el limite de memoria al deployment con el siguiente comando "kubectl patch deployment" y luego volver a crear con "kubectl apply" o un rollout de dicho deployment.

## log-06.log
En este caso de aqui, tenemos un problema con los puertos, spring esta escuchando en el puerto 8080 pero kubelet esta preparado en el puerto 8081, por lo que al estar en puertos diferentes nos arroja el error "Readiness probe failed: Get "http://10.244.3.11:8081/": dial tcp 10.244.3.11:8081: connect: connection refused".
Para solucionarlo lo que habria que hacer es que a través del yaml que se esta cogiendo para construir o a traves de un patch en el deployment, cambiar dicho puerto por el 8080 envez del 8081 y despues relanzar con un rollout o haciendo de nuevo el apply, para posteriormente hacer un "kubectl get pods -n staging" y comprobar que todo esté funcionando

## log-07.log
Este caso es parecido al log5, pero no igual, ya que aqui se le esta asignando de limite 32gb al igual que en sus requests, pero podemos apreciar mas adelante cuando hacemos "kubectl describe node worker-node-1 | grep -A 6 "Allocatable" que solo disponemos en nuestra maquina de 7,8gb libres por lo que nos echa con un BadRequest al no disponer de memoria para alojarlo, como podemos ver en esta ultima linea: "0/3 nodes are available: 3 Insufficient memory. preemption: 0/3 nodes are available: 3 No preemption victims found for incoming pod." y posteriormente aqui: "Error from server (BadRequest): container "holamundo" in pod "holamundo-7f6c9d5b84-j3k9p" is waiting to start: ContainerCreating"
Para solucionarlo podemos hacer un "kubectl patch deployment" y cambiar los limites a algo mas realista como 512m de request y 1Gi de limite o similar.

## Conclusión
Las diferencias que vemos son, que hay logs que fallan por no encontrar la version o tag correcto, otros fallan por problemas con los limites de memoria, otros tienen problemas con los puertos, y otro falla por problemas con su version java en la que debe compilarse el .jar
Los que si pueden llegar a confusion son el log1 y el log3 ya que ambos fallan por tener tags o en este caso nombre diferentes del que puede bajar el contenedor.
Y el log5 con el log7 al tener ambos problemas de limites de memoria, el 5 por que Spring necesita mas de 64mb y el 7 porque la maquina nuestra solo dispone de 7,8gb y le hemos dicho que coja 32gb
Tambien el log2 y el log3 pueden llegar a confundir ya que los dos arrojan error 400, en este caso 403 y 401, pero son problemas diferentes ya que uno falla por falta de credenciales y otro porque la imagen que esta bajando esta mal escrita