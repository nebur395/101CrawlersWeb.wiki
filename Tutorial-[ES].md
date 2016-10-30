Lo primero de todo es crear el fichero de configuración acorde con [esta especificación](https://github.com/Shathe/101CrawlersWeb/wiki/Especificaci%C3%B3n-del-fichero-de-configuraci%C3%B3n-yaml)

Por ejemplo este fichero:

```
dockerOS:
  name: ubuntu
  version: 14.04

crawlSystem:
    name: nutch
    version: 1.9
    seeds:
      - https://eina.unizar.es/
      - http://www.unizar.es/
    rounds: 2
    extraction: round
    infoCrawled: text
    queueMode: byHost

    #No necesito ninguna configuración opcional

```

Este fichero está en el proyecto [conf_tutorial.yml] (https://github.com/Shathe/101CrawlersWeb/blob/master/conf_tutorial.yml), para utlizarlo, tiene que estar al mismo nivel (de carpetas) que butler, como está en el proyecto.


Vamos a ejecutar este [script] (https://github.com/Shathe/101CrawlersWeb/blob/master/butler.sh) para que se nos habra a consola:
Supongamos que somos el usuario con identificador 1 y que es nuestro primer crawler.

-1. Ejecutar la configuración: 
```
config --file conf_tutorial.yml --idProject 5
```

Salida esperada:
```
configurated successfully
```

En este paso el sistema validará el fichero de configuración. En el caso de que exista algún error indicará donde y cual. En caso de que todo sea correcto, creará los ficheros necesarios.

-2. Ejecutar su construcción:
```
build --idProject 5 --imageName nueva
```

Salida esperada:
```
Image built successfully
```

En este paso, el sistema creará la imagen de docker especificada por el usuario con el sistema de crawling y sus configuraciones que se hayan especificado.

-3. Ejecutar el arranque de docker:
```
start --containerName container --idProject 5 --imageName nueva
```

Salida esperada:
```
Container started
```

Ahora mismo el contenedor de docker está en marcha. Solo está en marcha el sistema operativo en el contenedor, el siguiente paso es poner el crawler en marcha.
En caso de que el contenedor haya sido pausado o parado, este comando servirá también para reanudarlo

-4. Ejecutar el arranque del crawler:
```
run --containerName container --idProject 5 --imageName nueva
```

Salida esperada:
```
Crawler started
```

Ahora mismo el crawler está en marcha y se ejecutará las rondas que haya sido configurado o hasta que ya no tenga enlaces. 
Ahora ya solo hay que esperar a recopilar la información.

-5. Ahora tengo que esperar (o no) a que termine el crawler de ejecutarse, ¿Cómo lo puedo saber? si ejecuto:


Vamos a ejecutar un comando para saber información sobre el crawler
```
info --containerName container --idProject 5 --imageName nueva
```
Salida esperada:
```
Running
```
o el estado del contenedor
```
status --containerName container --idProject 5 --imageName nueva 
```
Salida esperada:
```
Running
```

Ahora vamos a esperar unos minutos a que termine
[.. 10 minutes después..]
```
finished --containerName container --idProject 5 --imageName nueva
```
Las dos posibles salidas son:
```
The crawler hasn't finised yet
```
Si no ha acabado, como nada más ejecutarlo.
O por el contrario, si en mi caso, he esperado unos diez minutos
```
Yes, the crawler has finished
```



Si quieres saber algo más sobre la información del crawler, también puedes probar con esto:
```
runningStatus --containerName container --idProject 5 --imageName nueva 
```
Salida esperada:
```
Fetched links: 2, unfetched links: 170, rounds: 1/2
```
Esto significa que el crawler lleva 1 de 2 rondas realizadas, que ha recopilado información de 2 links y que en la siguiente ronda, valorará extraer información de 170 links.


-6.Extraer la información:

Lo primero de todo, hay que tener en cuenta que antes de poder buscar, hay que indexar la información. Como hemos elegido "extraction: round" se irá actualizando el índice solo, pero de todas formas, podemos hacerlo manualmente.

```
index --containerName container --idProject 5 --imageName nueva
```

Expected output:
```
Indexed correctly
```

Y ahora para realizar una búsqueda tan solo tenemos que hacer esto:
```
search --query 'unizar universidad'  --containerName container --idProject 5 --imageName nueva --top 5
```

Expected output:
```
58 total matching documents
http://paper.li/CatedrasUnizar/1361728396
https://twitter.com/unizar
https://twitter.com/EINAunizar
http://paper.li/OTRI_Unizar/1374046234
http://www.unizar.es/
Results shown
```

Los resultados están ordenados de mayor a menos importancia respecto a nuestra búsqueda.
Podemos especificar incluso el máximo de resultados que queremos ver en la consola.
Si no lo hacemos, nos devolverá todos los resultados.
Además el sistema creará un documento con todos los resultados.

Comandos útiles pero prescindibles:

* Si en algún momento quiero parar la ejecución del crawler tan solo tengo que ejecutar:
```
stopCrawl --containerName container --idProject 5 --imageName nueva
```

Salida esperada:
```
Crawl stopped correctly
```


* Si quiero parar el contenedor porque por ejemplo, quiero pararlo para eliminarlo, tan solo tengo que ejecutar:
```
stopContainer --containerName container --idProject 5 --imageName nueva
```

Salida esperada:
```
Container stopped correctly
```
Esto sirve para poder eliminarlo, cuando el crawler haya terminado y ya no se necesite gastar recursos.


* Si quiero pausar el contenedor porque por ejemplo, no quiero que avance de momento o no quiero gastar recursos, ejecuto:
```
pauseContainer --containerName container --idProject 5 --imageName nueva
```

Salida esperada:
```
Container paused correctly
```

* Si quiero borrar el contenedor tan solo tengo que ejecutar:
```
deleteContainer --containerName container --idProject 5 --imageName nueva
```

Salida esperada:
```
Container deleted correctly
```

* Y si en cambio lo que quiero borrar es la imagen tan solo tengo que ejecutar:
```
deleteImage --idProject 5 --imageName nueva
```

Salida esperada:
```
Image deleted correctly
```

Los comandos de borrar suelen ser útiles cuando el crawler ha terminado.


Si existe algún error al ejecutar los comandos, se avisará por pantalla de qué error es.

Para salir tanto solo ejecuta :
```
bye
```