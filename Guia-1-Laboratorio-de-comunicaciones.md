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

***Software:***

**Visual Studio Code:** Se utilizó Visual Studio Code como editor de código principal para el usó de **Python**. Este utiliza apoyo con las operaciones necesarias para la ejecución de tareas y control las variables otorgadas por el lenguaje de programación. Proporciona las herramientas que los desarrolladores necesitan para un ciclo rápido de compilación.[2]
> ![image](https://user-images.githubusercontent.com/111095716/184413131-626a3450-0f55-43f6-a5bf-63a4f8e19f65.png)

**Python:** se conoce como un lenguaje de programación interpretativo, el cual es utilizado para aplicaciones web, el desarrollo de software, la ciencia de datos y el machine learning (ML). [3] La mayoria de programadores utilizan este lenguaje, pues al ser interpretativo es bastante eficiente , además de que puede ejectutar varios procesos a la vez en muchas plataformas diferentes.
> ![image](https://user-images.githubusercontent.com/111095716/184413314-f1036b9c-7823-439a-8d41-486785b865c0.png)



***Hardware***

**Arduino:** posee tanto un software como hardware, ya que es un instrumento que va relacionado con una plataforma electrónica de código abierto utilizada para la creación de proyectos de la misma área. [] El hardware está compuesto por una placa física programable y cables especiales para su uso. que transmitirá los datos al ordenador. Son caracterizadas por leer entradas, en el caso de esta práctica de sensores, o datos ingresados por el usuario.
> ![image](https://user-images.githubusercontent.com/111095716/184413530-75a08adf-509e-4c3d-a976-a23a1cb9c803.png)

**Protoboard:** es utilizada comom una herramienta para conectar fácilmente componentes eléctricos y cables entre sí. Tiene forma rectangular con agujeros en ella, donde van a ir conectados los cables el instrumentos para la implementacion.[5]
> ![image](https://user-images.githubusercontent.com/111095716/184414527-2e2fd53c-d40f-4c20-a148-a928f8563965.png)

**LM35:** También es conocido como sensor de temperatura analógico de dimensiones reducidas. En su datasheet tiene especificaciones de medir temperatura entre -55ºC y 150ºC. Utiliza una salida analógica y lineal, calibrado de fábrica a una precisión decon precisión de 0.5ºC.[6]
> ![image](https://user-images.githubusercontent.com/111095716/184425765-6663f0c7-7d91-4d70-b881-4f0681730ef0.png)


**Fotorresistencia:**

**Ultrasónico:** es un sensor que sirve para detectar la distancia de un objeto a través de ondas de sonido. Estas ondas se utilizan en altas frecuencias para que el oído humano no sea capaz de percibirlo y así no moleste o interfiera con el día a día. El nombre de ultrasonido se refiere a cualquier tipo de frecuencia que este por encima de los 20Khz que es más de lo que el odio puede percibir.

## Conceptos teóricos

## Resultados
## Conclusiones
## Bibliografía
> [1] por, “Informe comunicación por protocolo RS-232 - Trabajos - Carlos319339,” Clubensayos.com, Oct. 22, 2021. https://www.clubensayos.com/Tecnolog%C3%ADa/Informe-comunicaci%C3%B3n-por-protocolo-RS-232/5382746.html (accessed Aug. 12, 2022).
> [2] Microsoft, “Visual Studio Code,” Visualstudio.com, Nov. 03, 2021. https://code.visualstudio.com/docs/supporting/FAQ (accessed Aug. 12, 2022).
> [3] “¿Qué es Python? | Guía de Python para principiantes de la nube | AWS,” Amazon Web Services, Inc., 2022. https://aws.amazon.com/es/what-is/python/ (accessed Aug. 12, 2022).
> [4] <“Arduino: todo lo que necesitas saber | Aula21,” aula21 | Formación para la Industria, Jun. 17, 2019. https://www.cursosaula21.com/arduino-todo-lo-que-necesitas-saber/ (accessed Aug. 12, 2022).
> [5] Redacción, “Protoboard,” Descubrearduino.com, Mar. 09, 2020. https://descubrearduino.com/protoboard/ (accessed Aug. 12, 2022).‌
> [6] “Sensor de Temperatura analógico LM35,” Naylamp Mechatronics - Perú, 2021. https://naylampmechatronics.com/sensores-temperatura-y-humedad/234-sensor-de-temperatura-analogico-lm35.html#:~:text=LM35%20es%20un%20sensor%20de,una%20precisi%C3%B3n%20de%200.5%C2%BAC. (accessed Aug. 12, 2022).
> [7] Ingeniería Mecafenix, “Aprende como funcionan los sensores ultrasónicos,” Ingeniería Mecafenix, Jun. 2021. https://www.ingmecafenix.com/automatizacion/ultrasonico/ (accessed Aug. 12, 2022).
‌
‌
‌
‌
‌
‌