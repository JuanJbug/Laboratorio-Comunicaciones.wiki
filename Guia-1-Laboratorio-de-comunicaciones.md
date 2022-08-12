# Guia 1 Laboratotio de comunicaciones 
# Protocolo de comunicación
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

**RS232:** es definido como un protocolo de transmisión de datos binarios en serie entre el equipo DTE, siendo un equipo terminal como en este caso es el computador y el equipo DCE, encargado de la comunicación de datos, encontrado al otro extremo de la conexión con una velocidad de 230 Kbps.[9]

![image](https://user-images.githubusercontent.com/111095716/184434637-3a2c98d3-d6a5-489b-affb-1601ae72681a.png)

Funciona la entre un DTE RS232 (ordenador) y un DCE RS232 (módem), nosotros lo estamos utilizando para un ordenador y un microcontrolador en la práctica. En el ejemplo, el DTE envía datos binarios "11011101" al DCE y el DCE transmite la secuencia binaria "11010101" al dispositivo DTE. [9] El RS232 ayuda a definir los estándares eléctricos en los que se va a trabajar el microcontrolador, los modos operativos, los niveles de voltaje comunes y la cantidad de bits que se transfieren entre el ordenador y el microcontrolador. La interfaz RS232 proporciona transferencia de datos diseñados para controlar la comunicación serial.[9]

La distancia entre los dispositivos afecta directamente la velocidad de comunicación. La comunicación serie se puede establecer en modo dúplex completo o semidúplex. En este caso utilizamos modo dúplex completo, el cual permite que los datos se envíen y reciban simultáneamente usando diferentes hilos para la transmisión y recepción. Por otro lado en una implementación semidúplex, se utiliza una sola línea para transmitir y recibir los datos, lo que resulta en una operación más limitada. 

**Arduino:** posee tanto un software como hardware, ya que es un instrumento que va relacionado con una plataforma electrónica de código abierto utilizada para la creación de proyectos de la misma área. [] El hardware está compuesto por una placa física programable y cables especiales para su uso. que transmitirá los datos al ordenador. Son caracterizadas por leer entradas, en el caso de esta práctica de sensores, o datos ingresados por el usuario.
> ![image](https://user-images.githubusercontent.com/111095716/184413530-75a08adf-509e-4c3d-a976-a23a1cb9c803.png)

**Protoboard:** es utilizada comom una herramienta para conectar fácilmente componentes eléctricos y cables entre sí. Tiene forma rectangular con agujeros en ella, donde van a ir conectados los cables el instrumentos para la implementacion.[5]
> ![image](https://user-images.githubusercontent.com/111095716/184414527-2e2fd53c-d40f-4c20-a148-a928f8563965.png)

**LM35:** También es conocido como sensor de temperatura analógico de dimensiones reducidas. En su datasheet tiene especificaciones de medir temperatura entre -55ºC y 150ºC. Utiliza una salida analógica y lineal, calibrado de fábrica a una precisión decon precisión de 0.5ºC.[6]
> ![image](https://user-images.githubusercontent.com/111095716/184425765-6663f0c7-7d91-4d70-b881-4f0681730ef0.png)


**Fotorresistencia:** La fotorrestencia es un componente electrónico muy utilizado y visto en la materia de optoelectrónica, este pequeño componente posee una resistencia interna variable la cual aumenta o disminuye dependiendo de la luz que este incidiendo en el.[8]
> ![image](https://user-images.githubusercontent.com/111095716/184431043-98f0a601-fc2f-471c-8946-423685794e8f.png)


**Ultrasónico:** es un sensor que ayuda a detectar la distancia de un objeto a través de ondas de sonido. Estas ondas se utilizan en altas frecuencias para que el oído humano no sea capaz de percibirlo y así no moleste o interfiera con el día a día.[7]
> ![image](https://user-images.githubusercontent.com/111095716/184431107-5e2fc445-ef79-4413-a465-c27c4a4ca6b2.png)


## Conceptos teóricos
Para los conceptos básicos se utilizó programación en Arduino, la cual ayuda a la creación de la sintaxis de unión entre los 3 tipos de sensores: temperatura, intensidad lumínica y distancia. Como otro punto se utilizó Arduino para comunicación entre el protocolo RS232, como se puede observar mas arriba en el esquemático utilizado para explicar su funcionamiento y comunicación. También se hizo uso de la programación de Mat Lab la cual ayuda a la creación de la interfaz, además de ello necesitando conceptos básicos de comunicaciones de tipo serial. Como consiguiente se necesitan conocimientos y conceptos básicos en acondicionamiento de los sensores utilizados anteriormente para el buen uso de los mismos,  conocimiento sobre la lógica digital para que las comunicaciones pasen sin ningún error básico como los ceros lógicos. Sobre los conceptos teóricos se tienen los diferentes sensores de temperatura, intensidad lumínica y distancia. El primero un LM35, sensor de temperatura, usualmente se conecta a fuentes de 5V, para entregar la lectura en una salida analógica directamente en grados centígrados. Por cada grado centígrado medido, entregara en su salida un valor de voltaje de 10 mV. En segundo lugar, se tiene el sensor de intensidad lumínica el cual es una fotorresistencia, funcionando gracias a su composición que es el sulfuro de cadmio (CdS). Este componente tiene la capacidad de modificar su resistencia de acuerdo con la cantidad de luz que reciba, la energía va a liberar electrones, razón por la que el material se hace más conductor y por ende disminuye la resistencia. Y por ultimo se tiene el sensor de distancia, denominado Sensor Ultrasónico, el cual su tecnología ultrasónica funciona basándose en principios acústicos. El sensor emite pulsaciones acústicas cortas a través del aire, y de esta forma detecta objetos que después reflejará. Lo que mide el sensor es el tiempo entre emitir el pulso y la recepción de este, razón por la que el sensor ultrasónico es de los instrumentos más confiables en medición. 

## Resultados

***Código de Arduino***
Para la comunicación serial y poder enviar los datos a la interfaz gráfica se utilizó este código en el software Arduino:

> const int LM = A0;

> const int FR = A1;

> const int Trigger = 3;
   
> const int Echo = 4;
  
>  int LmValue = 0;

>  int FrValue = 0;

>  char lec;

> void setup() {

>   Serial.begin(9600);

>   pinMode(Trigger, OUTPUT); 

>   pinMode(Echo, INPUT); 
 
>   digitalWrite(Trigger, LOW);

> }

> void loop() {

>   ////////////////////////////////// ULTRASONICO ////////////////////////////////////////////////

>   long t; //timepo que demora en llegar el eco

>   int d; //distancia en centimetros
 
>   digitalWrite(Trigger, HIGH);

>   delayMicroseconds(10); 
        
>   digitalWrite(Trigger, LOW);

>   t = pulseIn(Echo, HIGH); //obtenemos el ancho del pulso

>   d = t/59;   //135

  
>   /////////////////////////////////////////// LM 35 /////////////////////////////////////////////
  
>     LmValue= analogRead(LM);  //50


>   ////////////////////////////////// FOTORESISTENCIA ////////////////////////////////////////////

>     FrValue = analogRead(FR); //1023M 40m

    
>   ////////////////////////////////// COMUNICACION ///////////////////////////////////////////////

>   if (Serial.available() != 0){

>        lec = Serial.read();

>         if (lec == 'a'){

>                 Serial.print(d);

>        }else if (lec == 'b'){

>           Serial.print(LmValue);

>        }else if(lec == 'c'){

>           Serial.println(FrValue);

>        }else if (lec == 'd'){ 
     
>           Serial.print(d);

>           Serial.print(";");

>           Serial.print(LmValue);

>           Serial.print(";");

>           Serial.println(FrValue); 
 
>        }

>   }

>  delay (200);

> }


## Conclusiones

Haciendo uso del protocolo, permitió al micrcontrolador leer de manera continua el valor de cada variable para los sensores de temperatura, distancia y luminisidad, ya sea individualmente como al mismo tiempo. Al seleccionar el botón actualizar, las tres variables se muestran correcta y continuamente. Todo esto se logra observar gracias a la interfaz gráfica desarrollada con Matlab, en la que cuando se accede a cada botón y permite hacer la selección, se puede visualizar cada una de las variables de acuerdo a su correspondiente sensor.  El protocolo permitió la comunicación entre 3 sensores, para el intercambio de datos y la salida de gráficos en una interfaz, con sistema dúplex.

## Bibliografía
> [1] por, “Informe comunicación por protocolo RS-232 - Trabajos - Carlos319339,” Clubensayos.com, Oct. 22, 2021. https://www.clubensayos.com/Tecnolog%C3%ADa/Informe-comunicaci%C3%B3n-por-protocolo-RS-232/5382746.html (accessed Aug. 12, 2022).

> [2] Microsoft, “Visual Studio Code,” Visualstudio.com, Nov. 03, 2021. https://code.visualstudio.com/docs/supporting/FAQ (accessed Aug. 12, 2022).

> [3] “¿Qué es Python? | Guía de Python para principiantes de la nube | AWS,” Amazon Web Services, Inc., 2022. https://aws.amazon.com/es/what-is/python/ (accessed Aug. 12, 2022).

> [4] <“Arduino: todo lo que necesitas saber | Aula21,” aula21 | Formación para la Industria, Jun. 17, 2019. https://www.cursosaula21.com/arduino-todo-lo-que-necesitas-saber/ (accessed Aug. 12, 2022).

> [5] Redacción, “Protoboard,” Descubrearduino.com, Mar. 09, 2020. https://descubrearduino.com/protoboard/ (accessed Aug. 12, 2022).‌

> [6] “Sensor de Temperatura analógico LM35,” Naylamp Mechatronics - Perú, 2021. https://naylampmechatronics.com/sensores-temperatura-y-humedad/234-sensor-de-temperatura-analogico-lm35.html#:~:text=LM35%20es%20un%20sensor%20de,una%20precisi%C3%B3n%20de%200.5%C2%BAC. (accessed Aug. 12, 2022).

> [7] Ingeniería Mecafenix, “Aprende como funcionan los sensores ultrasónicos,” Ingeniería Mecafenix, Jun. 2021. https://www.ingmecafenix.com/automatizacion/ultrasonico/ (accessed Aug. 12, 2022).

> [8] https:// “Fotorresistencia: Definición, características y tipos - IngenieríaElectrónica,” IngenieríaElectrónica, Jan. 12, 2017. https://ingenieriaelectronica.org/fotorresistencia-definicion-caracteristicas-y-tipos/ (accessed Aug. 12, 2022).

> [9] Serial Port Monitor, “Serial Port Monitor,” Serial Port Monitor, Apr. 02, 2020. https://www.serial-port-monitor.org/es/articles/serial-communication/rs232-interface/#:~:text=de%20enlace%20RS232-,%C2%BFQu%C3%A9%20es%20el%20protocolo%20RS232%3F,de%20la%20conexi%C3%B3n%20serie%20RS232. (accessed Aug. 12, 2022).
‌
‌
‌
‌
‌
‌
‌
‌