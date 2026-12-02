# Proyecto

### Descripción
Se usará un Sensor de distancia por ToF VL53L0X y configurándolo para tener una cercanía específica que activará un servomotor de 180 grados (Servomotor Mg995 Tower Pro) al que se le conecta un alambre estable más otro de alambre tensado en distinta dirección similar a una aguja pues cuenta con filo (que se confeccionó a mano) el cual  girará y chocará suavemente contra un recipiente de vidrio (Un florero) que alberga una planta en crecimiento.

### Concepto
La idea trata sobre el daño inherente en la proximidad corporal al ambiente. En otras palabras, aunque no queramos intervenir nuestra existencia misma provoca cambios y produce daños o intervenciones. La proximidad a la planta enciende el mecanismo que provoca una acción que no necesariamente es una decisión, el cual pone en peligro inminente a la planta, siempre dando en cuenta la tensión entre la naturaleza y el individuo.
Durante el proceso de acercamiento se transforma de un acto desde el acercamiento a la decisión de seguir acercándose, con una oscilación entre un peligro inminente hacia la planta que puede o no ser. Asimismo la planta elegida como primera prioridad es una monstera adasonii (aunque está en boga por disponibilidad y tamaño en relación al florero)  en etapa de crecimiento temprano, pues el efecto visual de la planta, aunque esta es preferible para el cuidado de principiantes, contiene espacios negativos que demuestran una configuración con ausencias, como si le faltara algo y en la acción del proyecto le podemos arrebatar aún más a este ser, pues pasa de ser una simple planta a una representación de vida con la que podemos convivir, teniendo como costo una lesión inherente. 

### Diagrama

![diagrama](imagenes/SSS.jpg)

Lo importante del movimiento es la tensión, que pasa de moverse frente a una cercanía que desconoce el efecto del servomotor sobre la planta, pero que luego para a ser una voluntad o curiosidad en saber lo que sucede, poniendo en peligro a la planta.

#### importante para el codigo
1. las constantes
2. acciones= int
3. las posibilidades = if
4. casos posibles
5. milisegundos

### boceto inicial

![primer boceto](imagenes/IMG_9498.PNG)

#### posibles cambios según el montaje del arduino junto a protoboard


Esquema de arduino
Descripción
1. Sensor desde la protoboard al arduino
2. VIN a 5V de arduino
3. GND a GND arduino
4. SCL a A5 arduino
5. SDA a A4 arduino

Servomotor
1. Naranjo a 9 del arduino 
2. Rojo a protoboard a fila 5V primera fila positiva octavo puesto
3. cable marron a protoboard a Fila GND ultima fila negativa octavo puesto

Transformador enchufado 5v
1. rojo positivo a protoboard fila 5V primera fila positiva tercer puesto
2. azul negativo a protoboard fila GND ultima negativa tercer puesto

   Arduino
   
   1. segundo GND a protoboard ultima fila negativa puesto 24

USB a computador

![opción inicial de orden](imagenes/IMG_9506.PNG)

CAMBIO EN EL SENSOR
cambiar las conexiones del sensor no desde la protoboard para el montaje sino que usando cables hembra conectar a las conexiones soldadas de forma directa al arduino para tener más opción de movimiento del sensor para el montaje

![opción 2](imagenes/IMG_9507.PNG)


### elementos de la obra
1. El florero con la planta colgado, 
2. La caja con el arduino, idealmente colgado abajo
3. arduino con sensor y servomotor
calcular área que puede ocupar arduino junto protoboard y sensor, para pensar en medidas de la caja/pilar que los esconderán

### Materiales
1. Florero-tierra-planta (florero 5990,  tierra con disponibilidad con anterioridad, planta 10000 aproximado)
2. Hilo de pescar
3. Caja -revisar si hay alguna hecha o ver si hacerla de 0
4. alambre tensado (disponible)
5. alambres con filo (disponible)
6. Set para soldar (disponible)
7. dremel (disponible)
8. punta de diamante (19990)
9. Cable macho/hembra

  ### Planta y florero
  - El alto del florero es de 25 centímetros y su diámetro es de 10 centímetros. La tierra puede ser una mezcla preparada o solo fibra de coco por motivos estéticos y la planta elegida como primera opción es la Monstera Adasonii, aunque alguna similar de crecimiento incial puede ser elegida según disponibilidad, tal como una pothus u otra monstera. El requerimiento básico es el crecimiento incial y que sea verde con hojas. *no cactus ni musgos*
    Finalmente elegí un helecho pluma, pues tiene un crecimiento leve, es verde y al contener una apariencia de plumas se puede interpretar tanto con fragilidad como de expansión. Además, siempre me gustó ese helecho pero nunca había tenido uno.
  - ver cantidad de tierra
  - regar o no la planta, rociar para efecto visual.
  - ver cantidad de orificios y nudos que sean efectivos para la acción de colgar.
### el golpe y su punta
El golpe debe causar tensión, ver opciones por el alambre tensado y las puntas afiladas, más la soldadura de ambos.
Ver cómo unir al servomotor de forma efectiva, es decir sin la capacidad de soltarse o doblarse.

### Problema de montaje principal
- ¿Cómo montar el arduino de forma que el sensor cumpla su función en dirección y no se vea tanto el arduino como la protoboard?
- ¿En qué altura cada elemento?
- Ejecución de los orificios en el vidrio del florero
- Conseguir la planta elegida

### Mayor problema actual
Caja que debe esconder el arduino, la protoboard, mostrar tenuemente el servomotor y tener una salida para el sensor)

### Solo en caso de existir mayor tiempo
Integrar un buzzer pasivo que advierta el peligro de acercarse!

### orificios con broca
Con una broca diamantada esférica de 1/8" para dremel, se perforaron cuatro orificios para colgar el florero, aunque existen detalles pues la punta se corrió en ocasiones fuera del orificio en proceso por la rapidez del dremel, que no se podía bajar.

## actualización
Se usaron cables hembra/macho para separar de la protoboard el sensor. Su prueba funcionó, pero su lectura dentro de mi habitación se redujo a 970 milímetros como máximos, cambiando el diagrama elegido para mejorar el proyecto. Existe la posibilidad de que el rango en la sala de montaje aumente.
### actualización 2
el servomotor necesita tanto del transformador como de la conexión usb del arduino al computador para funcionar en conjunto al sensor, el sensor por sí solo funciona y hace las lecturas de los casos (diagrama de flujo). 
