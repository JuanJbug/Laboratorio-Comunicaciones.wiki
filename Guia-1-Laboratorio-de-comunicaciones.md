# Guia 1 Laboratotio de comunicaciones Protocolo de comunicación
## Descripción
En este artículo se observará, el desarrollo de un código para la comunicación con un RS232. A través de una interfaz gráfica en Python, por medio de Visual Studio Code y controlado por Arduino, el programa será el encargado de leer, analizar y mostrar las señales de 3 sensores: LM35, ultrasónico y fotosensible.

El protocolo utilizado (RS232), es un protocolo de comunicación asíncrono, es decir, que no va a poseer un orden de envío de datos al transmitir la información de un punto a otro. Así pues se tiene que tener en cuenta la sincronización del mismo para evitar errores, perturbaciones y fallos en la comunicación.[1]

Lo primero que se realiza es el código de la interfaz gráfica asignando 4 botones: el primero es el encargado de mostrar los valores del sensor térmico LM35, el segundo del ultrasónico, el tercero del fotosensible y el cuarto se encarga de mostrar los valores de las 3 señales al mismo tiempo. Para este procedimiento se asignan los puertos utilizados para la comunicación y posteriormente se empieza a organizar el código para cada bottón que permita la lectura de cada sensor. Al tener el código se procede a realizar el montaje y hacer las pruebas para cada señal, donde se iban arreglando cada uno de los errores o perturbaciones que se presentaban. 

Con esta práctica se busca aprender a manejar la comunicación necesaria para un RS232, evaluando los conocimientos necesarios para diseñar la interfaz y ver el comportamiento de cada señal, reconociendo las diferentes maneras de optimizar procesos digitales.

## Esquema
![Esquema Protocolo de comunicación RS232](https://user-images.githubusercontent.com/111095716/184332602-f8c8e3c1-bd85-431c-91db-00cc11546a64.jpg)

## Materiales
Para este proyecto se necesitó tanto software como hardware:

**Software:**

**Visual Studio Code:** Se utilizó Visual Studio Code como editor de código principal para el usó de **Python**. Este utiliza apoyo con las operaciones necesarias para la ejecución de tareas y control las variables otorgadas por el lenguaje de programación. Proporciona las herramientas que los desarrolladores necesitan para un ciclo rápido de compilación.[2]

**Python:** 
## Conceptos teóricos
## Resultados
## Conclusiones
## Bibliografía
> [1] por, “Informe comunicación por protocolo RS-232 - Trabajos - Carlos319339,” Clubensayos.com, Oct. 22, 2021. https://www.clubensayos.com/Tecnolog%C3%ADa/Informe-comunicaci%C3%B3n-por-protocolo-RS-232/5382746.html (accessed Aug. 12, 2022).
> [2] Microsoft, “Visual Studio Code,” Visualstudio.com, Nov. 03, 2021. https://code.visualstudio.com/docs/supporting/FAQ (accessed Aug. 12, 2022).
‌
‌