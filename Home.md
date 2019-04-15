# Histórico de datos climáticos para operadores turísticos

## Contexto
Este trabajo ha sido realizado como parte de la práctica de *Web Scraping*, de la asignatura de **Tipología y Ciclo de Vida de los Datos** del **Master en Ciencia de Datos** de la **Universidad Abierta de Cataluña** ([Universitat Oberta de Catalunya - UOC](https://www.uoc.edu/portal/ca/index.html)).

El objetivo de la práctica es el de desarrollar un proyecto de rastreo de páginas web para recopilar información de interés. 

En este caso concreto, se ha trabajado en la extracción de datos recogidos por distintas estaciones meteorológicas dispersas por el mundo y, hemos públicos en páginas de internet.

## Miembros del equipo
Este proyecto ha sido realizado por las siguiente personas:
* Isabel Fernández Esparza
* César Fernández Domínguez

Todos los integrantes del grupo han participado en la concepción, desarrollo y redacción de este trabajo.

## Descripción
Poder predecir el tiempo ha sido siempre una de las necesidades primordiales del ser humano, puesto que la climatología condiciona nuestras actividades y forma de vida. Basándonos en esta premisa hemos pensado en desarrollar un proyecto de **recopilación de datos meteorológicos históricos** de los últimos 50 años tanto a nivel nacional como a nivel mundial y, así,  poder utilizar estos para la realización de  predicciones meteorológicas a corto y medio plazo. 

El análisis y procesamiento de estos datos climáticos históricos puede traducirse en un proyecto más complejo, en el que se genere una herramienta que permita una correcta toma de decisiones en cualquier tema relacionado con el clima e, incluso, con el cambio climático.

Son muchos los datos que se recopilan en este proyecto: datos de temperaturas máximas y mínimas, nivel de precipitaciones, velocidad del viento, calidad del aire,…de cada una de las estaciones en cada una de las provincias españolas y en las diferentes estaciones distribuidas por el mundo. Con un proyecto de Big Data podremos optimizar la gestión y el análisis de estos datos para poder extraer las conclusiones necesarias.

Prevemos que sean muchos los clientes potenciales que pueden beneficiarse de estos datos, como por ejemplo: 

* **Agencias de viajes** o empresas encargadas de la organización de eventos. Las cuales podrán servirse de los datos analizados para poder predecir con mayor exactitud qué lugares son más recomendables en cada fecha para viajes turísticos o para organización de eventos.
* **Organismos nacionales o internacionales** que pueda utilizar los resultados de estos análisis para obtener información del cambio climático y poder llevar a cabo políticas o medidas para paliar el impacto. Se pueden realizar estudios para poder prevenir desastres naturales atendiendo a los datos históricos de los que disponemos.

## Fuentes de datos
Las fuentes de datos utilizadas en este proyecto para recopilar los datos climáticos son:
* Datos nacionales: [datosclima.es](https://datosclima.es/)
* Datos internacionales: [www.tutiempo.net](https://www.tutiempo.net/clima)

## Código fuente. Ficheros
Para realizar el código fuente de esta práctica hemos utilizado el framework **Scrapy** de python. Mediante este, se ha realizado un trabajo de  Web Scraping de información de datos meteorológicos desde las páginas web: (http://datosclima.es/) y (https://www.tutiempo.net/). La primera de estas páginas se ha utilizado para recopilar datos recogidos en estaciones de observación distribuidas por el territorio español, en cambio, la segunda de las páginas web se ha utilizado para recopilar datos recogidos por estaciones a nivel mundial.

Para poder familiarizarnos con este framework nos hemos guiado de la documentación de scrapy. [Scrapy Tutorial](https://doc.scrapy.org/en/latest/)

El código fuente del proyecto se ha organizado de la siguiente manera:

    M2.851_Practica1/  # Carpeta principal del proyecto

        README.md    # fichero Readme del proyecto Github

        scrapy.cfg   # fichero de despliegue de nuestro proyecto Scrapy

        docs/        # carpeta que contiene la memoria del proyecto PRAC1_Webscrapping.pdf

        data/        # carpeta que contiene cada uno de los conjuntos de datos obtenidos 

        log/         # carpeta que contiene ficheros de log de la ejecución de los distintos 
                       ‘spiders’ de nuestro proyecto, para obtener los conjuntos datos anteriores

        webscraping/         # carpeta que contiene el código fuente de nuestro proyecto Scrapy
            __init__.py

            items.py         # definición de clases de items volcados al conjunto de datos 
                               extraído por cada spider.

            middlewares.py   # fichero de definición de middlewares. En nuestro caso, se ha 
                               habilitado un middleware para tratar el fichero ‘robots.txt’. 
                               Sin embargo, eso ya se realiza por el propio framework a través 
                               de su middleware: RobotsTxtMiddleware. Activo mediante la variable 
                               de configuración: ROBOTSTXT_OBEY

            pipelines.py     # fichero de definición de pipelines. Se utilizan para tratar los 
                               datos volcados a los conjuntos de datos antes de ser escritos en 
                               los ficheros de salida. En nuestro caso se han utilizado para 
                               realizar una limpieza de datos vacíos.

            settings.py      # fichero de definición del proyecto. Se definen algunas variables 
                               de configuración que pueden cambian la forma de comportarse de 
                               nuestros spiders.

            spiders/         # carpeta que contiene el código principal de nuestros spiders. Estos 
                               definen el proceso de exploración de las páginas web rastreadas.
                __init__.py

                clima2.py      # spider para el rastreo de datos de la página web ‘www.tutiempo.net’

                datosclima.py  # spider para el rastreo de datos de la página web ‘datosclima.es’

## Sintaxis. Ejecución:
Para ejecutar cada uno de los spiders definidos en este proyecto Scrapy, primero debe abrir un terminal y colocarse en la carpeta donde se encuentra el proyecto Scrapy. Una vez en esta carpeta, ejecutar el comando ‘scrapy’ según la siguiente sintaxis:

    scrapy crawl [opciones] <spider>

        Spiders disponibles:

            datosclima    # Rastrea página datosclima.es para extraer datos meteorológicos nacionales
            estaciones    # Rastrea página datosclima.es para extraer datos de localización de las 
                            estaciones de observación meteorológicas.
            clima2        # Rastrea página www.tutiempo.net para extraer datos meteorológicos mundiales

        Opciones:
            --help, -h              muestra este mensaje de ayuda
            -a NAME=VALUE           una forma de pasar parámetros específicos para nuestros ‘spiders’  
                                    (se repite para cada parámetro)
            --output=FILE, -o FILE  vuelva datos a un fichero (usar - para ‘stdout’)
            --output-format=FORMAT, -t FORMAT
                                    formato para datos volcados: CSV, JSON, XML, ….

        Opciones globales:
            --logfile=FILE          fichero de log. Por defecto se utiliza ‘stderr’
            --loglevel=LEVEL, -L LEVEL        nivel de log (defecto: DEBUG)
            --nolog                 no mostrar mensaje de log
            --profile=FILE          escribe estadísticas python cProfile
            --pidfile=FILE          escribe identificador del proceso
            --set=NAME=VALUE, -s NAME=VALUE
                                    establece o sobreescribe parámetros de configuración 
                                    (puede repetirse)
            --pdb                   permite realizar depuración en caso de fallo

Así, por ejemplo, para extraer los datos meteorológicos nacionales puede ejecutarse: 

`scrapy crawl datosclima -o datosclima.csv`

Y, para extraer los datos mundiales: 

`scrapy crawl clima2 -o datosclimamundiales.csv`

***
## Recursos
    Scrapy Tutorial (https://docs.scrapy.org/en/latest/intro/tutorial.html)

