---
layout: default
title: Proyecto CNC 
nav_order: 9
---

# CNC con lápiz 3D

## Arquitectura de la CNC

Para este proyecto se está realizando una **CNC cartesiana de 3 ejes**, tomando como referencia la CNC documentada en el siguiente sitio:

[Referencia CNC - Huber Girón](https://hubergiron.github.io/cnc/)

La máquina trabaja con los ejes **X, Y y Z**, los cuales permiten controlar la posición de la herramienta.

- **Eje X:** movimiento horizontal.
- **Eje Y:** movimiento hacia adelante y hacia atrás.
- **Eje Z:** movimiento vertical de la herramienta.

En nuestro proyecto se modificará la herramienta original de la CNC. En lugar de utilizar un lápiz convencional, se colocará un **lápiz 3D**, con el objetivo de depositar filamento siguiendo una trayectoria.

Los ejes X y Y serán utilizados para realizar la forma de la figura, mientras que el eje Z permitirá subir el lápiz entre cada una de las capas.

---

## Materiales y componentes

Para realizar la CNC se utilizarán los siguientes materiales y componentes:

- Arduino UNO.
- CNC Shield V3.
- Drivers A4988.
- Motores paso a paso NEMA 17.
- Fuente de alimentación.
- Cable USB.
- Perfil de aluminio 2020.
- Banda dentada GT2.
- Husillo.
- Piñón y cremallera.
- Tornillos y elementos de unión.
- Computadora.
- Lápiz 3D.
- Filamento para lápiz 3D.

### Imágenes de los materiales

![Materiales para la CNC con lápiz 3D]({{ '/assets/img/08-cnc/materiales-cnc.webp' | relative_url }})

*Imágenes ilustrativas de los materiales utilizados en el proyecto.*

---

## Sistema mecánico

La CNC utiliza **motores paso a paso NEMA 17** para generar el movimiento de los diferentes ejes.

Como los motores producen un movimiento rotativo, se utilizan diferentes mecanismos para convertirlo en un desplazamiento lineal.

La CNC de referencia utiliza diferentes mecanismos dependiendo del eje:

- **Eje X:** banda dentada GT2.
- **Eje Y:** husillo.
- **Eje Z:** sistema de piñón y cremallera.

El eje X utiliza una banda porque permite realizar movimientos rápidos en una estructura ligera. El eje Y utiliza un husillo para obtener un movimiento más controlado y estable. Finalmente, el eje Z utiliza un sistema de piñón y cremallera para subir y bajar la herramienta.

---

## Adaptación del lápiz 3D

Una de las principales modificaciones realizadas al diseño original fue sustituir el lápiz convencional por un **lápiz 3D**.

El lápiz debe quedar colocado de manera firme sobre el eje Z para evitar movimientos durante el funcionamiento de la máquina.

A diferencia de un lápiz normal, el lápiz 3D deposita filamento, por lo que se debe considerar tanto la velocidad de movimiento como la altura entre las diferentes capas.

En nuestro proyecto cada capa tendrá aproximadamente **1 mm de altura**, por lo que después de terminar una vuelta de la figura el eje Z deberá subir 1 mm antes de comenzar la siguiente.

De esta forma, la CNC no solamente dibujará una trayectoria, sino que irá formando una figura mediante varias capas de filamento.

---

## Estructura de la CNC

La estructura de la máquina se basa en **perfil de aluminio 2020**, lo que permite tener una construcción modular y realizar ajustes en los diferentes ejes.

También se utilizan guías y soportes que permiten mantener los movimientos de los carros de forma recta.

Es importante diferenciar entre las guías y los mecanismos de transmisión:

- Las **guías** mantienen el movimiento en una trayectoria recta.
- La **banda, el husillo y la cremallera** son los mecanismos que generan el desplazamiento.

Esta estructura permite que los tres ejes puedan trabajar de manera independiente y posteriormente coordinarse mediante el programa de control.

---

# Hardware

Para controlar los movimientos de la CNC se utilizan principalmente un **Arduino UNO, CNC Shield V3, drivers A4988 y motores NEMA 17**.

El Arduino UNO funciona como el controlador principal de la CNC y ejecuta el firmware GRBL.

Sobre el Arduino se coloca la **CNC Shield V3**, la cual permite conectar los drivers y los motores correspondientes a los ejes X, Y y Z.

Los **drivers A4988** se encargan de controlar los motores paso a paso y permiten configurar el microstepping para obtener movimientos más suaves y precisos.

Los motores NEMA 17 se conectan a las salidas correspondientes de cada eje y son los encargados de realizar físicamente los movimientos de la CNC.

La alimentación de los motores se realiza mediante una fuente externa, mientras que el Arduino se conecta a la computadora mediante un cable USB para cargar GRBL y comunicarse con el software de control.

---

# Software

Para configurar y controlar la CNC se utilizan principalmente:

- **Arduino IDE**
- **GRBL 1.1**
- **OpenBuilds CONTROL**

## Arduino IDE

Arduino IDE se utiliza para cargar el firmware **GRBL** al Arduino UNO.

Primero se conecta el Arduino mediante USB y se selecciona la placa **Arduino UNO** y el puerto correspondiente.

Después se instala la librería de GRBL y se abre el ejemplo:

`Archivo → Ejemplos → grbl → GrblUpload`

Finalmente se carga el programa al Arduino.

---

## GRBL

**GRBL** es el firmware encargado de interpretar las instrucciones G-code y convertirlas en señales para controlar los motores de los ejes X, Y y Z.

Gracias a GRBL, el Arduino puede recibir comandos desde la computadora y ejecutar los movimientos correspondientes de la CNC.

También permite configurar parámetros importantes como la velocidad, aceleración y los pasos por milímetro de cada eje.

---

## OpenBuilds CONTROL

Después de instalar GRBL se utiliza **OpenBuilds CONTROL** para comunicarse con la CNC.

Este programa permite:

- Conectarse con el Arduino.
- Mover manualmente los ejes.
- Comprobar el sentido de los motores.
- Configurar parámetros de GRBL.
- Cargar archivos G-code.
- Ejecutar las trayectorias de la CNC.

Antes de comenzar con la impresión se realizan movimientos pequeños de prueba en los tres ejes para comprobar que X, Y y Z funcionen correctamente.

Posteriormente se utilizará este programa para cargar la trayectoria que seguirá el **lápiz 3D** y realizar las pruebas de impresión.

## Pruebas de funcionamiento

Durante las pruebas se revisó la comunicación entre la computadora y el Arduino, el movimiento de los motores y la respuesta de la CNC a las instrucciones G-code. Primero se trabajó con movimientos individuales y después con trayectorias para comprobar la coordinación de los ejes.

### Conexión con OpenBuilds CONTROL

Se conectó el Arduino UNO mediante USB y se seleccionó el puerto correspondiente en OpenBuilds CONTROL. El programa reconoció el firmware GRBL 1.1h, lo que permitió establecer la comunicación con la CNC.

Durante las primeras pruebas aparecieron dificultades de conexión y un mensaje de formato incorrecto de comando. Por ello, se revisó la comunicación y la forma de introducir las instrucciones antes de continuar.

![OpenBuilds CONTROL conectado a la CNC con el archivo CUADRADO PRUEBA.nc cargado]({{ '/assets/img/08-cnc/openbuilds-cnc.webp' | relative_url }})

*OpenBuilds CONTROL conectado al puerto COM6 con el archivo CUADRADO PRUEBA.nc cargado. La interfaz muestra los controles de los ejes X, Y y Z y el estado del controlador.*

### Pruebas de movimiento de los motores

Desde los controles manuales de OpenBuilds CONTROL se probaron los movimientos positivos y negativos de los ejes X, Y y Z. Estas pruebas permitieron revisar el sentido de giro y comprobar el desplazamiento de cada mecanismo.

Al principio algunos motores solamente vibraban. Se revisaron las conexiones de las bobinas, identificadas en los motores utilizados como negro-verde y rojo-azul. También se detectó un problema de contacto en uno de los drivers, ya que el motor respondía al presionarlo.

Después de los ajustes realizados se consiguió que los motores movieran los ejes en el sentido correspondiente.

> **Colocar aquí las fotografías de las conexiones y de las pruebas de movimiento de los ejes.**

### Pruebas con G-code

Para revisar la respuesta a instrucciones de movimiento se trabajó con comandos G-code enviados desde OpenBuilds CONTROL. Uno de los comandos de prueba fue:

```gcode
G21
G91
G1 X5 F30
```

`G21` establece las unidades en milímetros, `G91` indica que los movimientos son relativos a la posición actual y `G1 X5 F30` solicita un desplazamiento de 5 mm en X con una velocidad de avance de 30 mm/min.

Este tipo de prueba permite revisar un eje de manera individual antes de ejecutar una trayectoria completa.

> **Colocar aquí la captura de la consola de OpenBuilds con los comandos G-code y una fotografía del movimiento de la CNC.**

### Trayectoria de prueba

También se preparó un código para recorrer un cuadrado de 10 × 10 mm y regresar al punto inicial. Esta trayectoria sirve para comprobar movimientos consecutivos de los ejes X y Y, sin activar la deposición de filamento.

```gcode
G21
G91
G1 X10 F60
G1 Y10
G1 X-10
G1 Y-10
G90
```

Cada instrucción desplaza uno de los ejes para formar un lado del cuadrado. Al terminar, `G90` restablece el modo de coordenadas absolutas.

La fotografía del apartado «Conexión con OpenBuilds CONTROL» muestra el archivo CUADRADO PRUEBA.nc cargado en el programa.

## Resultados

La CNC sí funcionó: se logró establecer la comunicación con OpenBuilds CONTROL y obtener movimiento en los ejes mediante el sistema de control.

Las pruebas permitieron identificar dificultades de conexión, vibración de los motores y contacto de los drivers. Revisar cada eje por separado ayudó a localizar estos problemas y realizar los ajustes necesarios para continuar con el funcionamiento de la máquina.
** Video de la Cnc Funcionando**

- [Movimiento de la cnc en los tres ejes](assets/videos/08-cnc/Proeycto cnc.mp4).

** Foto de la impresion**
![Cuadrado](assets/img/08-cnc/foto evidencia proyecto .jpeg)




## Conclusión

Con este proyecto logramos poner en funcionamiento la CNC y controlar el movimiento de sus ejes mediante OpenBuilds CONTROL y GRBL. Las pruebas con instrucciones G-code nos ayudaron a entender cómo una orden enviada desde la computadora se convierte en un movimiento físico.

Aunque durante el proceso tuvimos problemas con las conexiones y los motores, pudimos realizar ajustes y conseguir que la máquina funcionara. Aprendimos que el armado mecánico, las conexiones eléctricas y la configuración del software deben trabajar en conjunto para obtener el movimiento esperado.