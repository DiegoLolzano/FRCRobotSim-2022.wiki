WPILib ha ampliado la simulación del robot para introducir una interfaz gráfica del usuario (GUI por sus sigla en inglés: Graphical User Interface). Esto permite a los equipos visualizar fácilmente las entradas y salidas de información de sus robots.
### Ejecutar el codigo simulado y abrir el GUI
Usted puede simplemente abrir la GUI a través de la opción Run Simulation de la paleta de comandos.

![image](https://user-images.githubusercontent.com/91162718/199810583-f23b0baa-fb00-4087-9472-2835b6ca1f30.png)

Y la opción de *Sim GUI* debería aparecer en un nuevo cuadro de dialogo en el que este ya estara seleccionado por defecto. Simplemente presione "Ok" y el GUI de simulación se abrira.

![image](https://user-images.githubusercontent.com/91162718/199811339-b65ae41f-7063-4a44-b8b2-2642e7254a15.png)

### Elementos del GUI
![image](https://user-images.githubusercontent.com/91162718/199811383-dcc59e98-3b08-4551-a2be-bb7df8462bad.png)

1.Robot State - Este es el estado actual del robot o “mode”. Usted puede hacer clic en las etiquetas para cambiar el modo como lo harías en la Driver Station.

2.Temporización - Muestra los valores de los temporizadores del Robot y permite manipular la temporización.

3.System Joysticks - Esta es una lista de los joysticks conectados actualmente a su sistema.

4.FMS - Se utiliza para simular muchos de los sistemas comunes del sistema de gestión del campo de juego.

5.NetworkTables - Muestra los datos que se han publicado en NetworkTables.

6.Joysticks - Estos son los joysticks que el código del robot puede extraer directamente.

7.Otros dispositivos - Esto incluye dispositivos que no entran en ninguna de las otras categorías, como el giroscopio ADXRS450 que se incluye en el kit de piezas o dispositivos de terceros que soportan la simulación.

### Seleccionar Joystick
Para añadir un joystick de la lista de joysticks del sistema, simplemente haga clic y arrastre un joystick mostrado en el menú «System Joysticks» al menú «Joysticks».

![image](https://user-images.githubusercontent.com/91162718/199812044-10ba086f-da90-4a9e-b4ea-c1df7f884a28.png)

**Tambien se puede usar un teclado como Joystick**

Se añade un teclado a la lista de joysticks del sistema haciendo clic y arrastrando uno de los elementos del teclado (por ejemplo, el Teclado 0) al igual que un joystick anterior. Para editar la configuración del teclado vaya al elemento DS en la barra de menú y luego elija Keyboard 0 Settings. Esto le permite controlar qué botones del teclado controlan cada eje.

![image](https://user-images.githubusercontent.com/91162718/199812172-9c1c5246-848b-4faa-bb0b-4501ff93a090.png)

