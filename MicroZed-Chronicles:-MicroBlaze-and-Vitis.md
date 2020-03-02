Hemos visto muchos proyectos de como usar Vitis para embebidos y flujos de aceleración en nuestros diseños cuando estamos usando dispositivos Zynq y ZynqMPSoC.

Otro aspecto interesante de Vitis es la habilidad de crear una plataforma de solución, la cual incluye diferentes elementos de procesamiento en PS y PL. 

Vamos a ver como usar el flujo de Vitis embebido para desarrollo de plataformas en el Zynq donde se usa Cortex A9 en la PS y un Microblaze en la PL. Nuestra tarjeta tendrá la Microzed 7020. 

Con el proyecto creado, el siguiente paso es crear un diagrama de bloques y añadir el Zynq Processing system. Una vez el processing system has sido añadido, corremos la automatización de bloque para configurar el Zynq PS for esta implementación de MicroZed. 

![](https://github.com/ivanjaraiz/SoC/blob/master/imagenes/Automation_run_block.PNG)

El siguiente paso es añadir un bloque de procesamiento Microblaze y configurarlo para una mínima area. 

![](https://github.com/ivanjaraiz/SoC/blob/master/imagenes/re-customize%20IP.PNG)

![](https://github.com/ivanjaraiz/SoC/blob/master/imagenes/re-customize%20IP2.PNG)

![](https://github.com/ivanjaraiz/SoC/blob/master/imagenes/Automation_run_block2.PNG)

Con el Microblaze añadido, el siguiente paso es configurar el ZynqA9. Es tiene incluido deshabilitado el APU timer y habilitados el puerto S_AXI_GP0 en la PS/PL interface.  

![](https://github.com/ivanjaraiz/SoC/blob/master/imagenes/re-customize%20IP3.PNG)

![](https://github.com/ivanjaraiz/SoC/blob/master/imagenes/re-customize%20IP4.PNG)

Podemos entonces correr la conexión automática, la cual creará un sistema basado en microblaze y conectar a la Zynq PS. Como conectamos el puerto Microblaze Peripheral AXI a el puerto GP Slave en la Zynq PS, el Microblaze puede acceder a bastantes de periféricos y memorias que están disponbles en la ZynqPS. 

La última etata es crear el wrapper HDL, generar el bitstream y exportar el XSA. 

![](https://github.com/ivanjaraiz/SoC/blob/master/imagenes/Diagram.PNG)

## VITIS PLATFORM
Una vez lanzado Vitis, la primera cosa que queremos hacer es crear una aplicación de proyecto. Esto también creará un nuevo sistema de proyecto. Esto es un proyecto de sistema que añadirá dominios. 

Primero dominio se creará una plataforma automática cuando el proyecto de aplicación se crea. 

![](https://github.com/ivanjaraiz/SoC/blob/master/imagenes/newAppProyect.PNG)

Añadir en la plataforma sencillamente creada usando vivado, click en el botón +, y point el dialog para exportar XSA. Entonces promted para seleccionar el procesador para el dominio, seleccionar el cortex A9. 

![](https://github.com/ivanjaraiz/SoC/blob/master/imagenes/newAppProyect2.PNG)

Permitir el dialog a través para crear Hello Owrld example apuntando a cortex A9 core 0. 
Esto abrirá una nueva aplicación de proyecto y un long poryecto de sistema con la plataforma. Debajo de la plataforma se verá el dominio Zynq que actualmente existe con el FSBL. 

Para habilitar y añadir la aplicación Microblaze, necesitamos añadir un nuevo diminio a la platarforma. Abrir la plataforma.spr project file y hacer click en + para añadir un nuevo dominio. 

Pulsar enter en el nombre para el dominio y seleccionar el procesador Microblaze. 

![](https://github.com/ivanjaraiz/SoC/blob/master/imagenes/domainFSBL.PNG)

Una vez se ha completado, verás dentro de la plataforma dos dominios, uno para la Zynq A9 y otro para la MicroBlaze.

![](https://github.com/ivanjaraiz/SoC/blob/master/imagenes/zynq_mb_system.PNG)

Podemos ahora reconstruir la plataforma. Esto compilará el BSP y el FSBL como se necesita. 

Para crear la segunda aplicación para Microblaze, seleccionar el proyecto se sistema y pulsar botón derecho para añadir el proyecto de aplicación. 

![](https://github.com/ivanjaraiz/SoC/blob/master/imagenes/bsp_fsbl.PNG)

Esto abrirá una ventana de proyecto de aplicación. Introducimos el nombre del proyecto, el nombre del proyecto de sistema debería se completado automático. 

![](https://github.com/ivanjaraiz/SoC/blob/master/imagenes/zynq_mb_system2.PNG)

Cuanto prompted para seleccionar el dominio, elegimos microblaze dominio que será sencillamente creado y otra vez seleccionar hello wold example

![](https://github.com/ivanjaraiz/SoC/blob/master/imagenes/mb_pl.PNG)

El resultado de las dos aplicaciones de proyecto están debajo del proyecto de sistema. 
![](https://github.com/ivanjaraiz/SoC/blob/master/imagenes/mb_zynq_apps.PNG)

Modificar la aplicación hello world en ambos proyectos y reflejar en ambos procesos desde donde viene el mensaje. 


