En el mundo digital hay una gran cantidad de circuitos; sin embargo, todos son arreglos de piezas básicas. Para desarrollar el diseño de circuitos lógicos, usted debe entender las piezas fundamentales, que son la lógica combinacional (compuertas lógicas y arreglos de ellas), los multiplexores (muxes), los decodificadores y los flip-flops. Por lo tanto, usted puede pensar en circuitos si entiende cómo funciona cada una de estas piezas fundamentales. Recuerde que nosotros usamos descripción de hardware (HDL), no código de alto nivel.

## ¿Qué es una FPGA?

Es una herramienta que nos permite construir circuitos lógicos, desde una compuerta lógica como una AND hasta un microprocesador, microcontrolador y más. Básicamente, la FPGA tiene todas las piezas fundamentales, es decir, lógica combinacional, multiplexores (muxes), decodificadores y flip-flops, y millones de cada una. Esto le permite construir prácticamente cualquier circuito, porque, reiterando, todos los circuitos son distintas combinaciones de estas piezas fundamentales.

Para entender cómo funciona una FPGA, es útil comprender de qué está hecha. En un nivel muy general, las FPGA tienen CLB (bloques lógicos configurables), matrices de interconexión y bloques de entradas y salidas, entre otros. Por el momento, esto es lo básico y necesario para darse una idea de cómo una FPGA puede modelar prácticamente cualquier circuito lógico.

<p align="center">
 <img src="https://cdn.jsdelivr.net/gh/free-whiteboard-online/Free-Erasorio-Alternative-for-Collaborative-Design@054a900dbbc0febd40a51ea59ec1c713944821a6/uploads/2026-02-22T00-57-28-423Z-818gyb5ij.png" height="600">
<figcaption>Figura 1: Arquitectura general de una FPGA
</p>

## Explicación de los componentes

###  Bloque lógico configurable (CLB)
De forma muy general, los bloques configurables de lógica están segmentados en dos partes: LUT y flip-flops tipo D, comúnmente. Existen millones de estos dentro del chip.
* LUT (Look-Up Tables): Funcionan como tablas de verdad programables, lo que les permite implementar cualquier función lógica booleana. Están constituidas por celdas SRAM. Más adelante en el curso se entenderá cómo esta celda puede emular cualquier función lógica. En las LUT se pueden implementar muxes,decos y lógica combinacional.
* Flip-flops: Son elementos de memoria. Pueden mantener un bit, ya sea 0 o 1, durante un ciclo de reloj. Existen ciertas configuraciones que les permiten sostener este dato por más de un ciclo de reloj. Más adelante en el curso se estudiarán.

En la imagen se observa que se puede configurar el CLB para usar el LUT, el flip-flop o ambos, gracias a los multiplexores. Las señales de control de los multiplexores son propias del diseño de cada fabricante; recuerde que esta es solo una representación básica para entender cómo operan estos bloques.

<p align="center">
 <img src="https://cdn.jsdelivr.net/gh/free-whiteboard-online/Free-Erasorio-Alternative-for-Collaborative-Design@8237edc86093dc24e29384d13f1a2ccc5dbeebf1/uploads/2026-02-22T01-21-37-658Z-ew50mbj8n.png" width="400" height="200">
<figcaption>Figura 2: Dentro de un CLB.
</p>

###  Matrices de interconexión programable (PIA):
Son las que permiten interconectar los CLB y distintos bloques de circuitos a lo interno de la FPGA, por ejemplo bloques ALU (Unidad aritmética lógica) y demás. Son programables, lo que permite crear muchas combinaciones de rutas conforme lo necesitemos para nuestros circuitos. 

En la imagen se observa, a la izquierda, la matriz de interconexiones; cada punto representa un circuito que permite seis conexiones. En la parte derecha de la imagen se observa una representación de este circuito, donde se reemplaza cada punto por un transistor. Si se cierra solo un paso, se pueden comprobar los seis posibles caminos.

<p align="center">
 <img src="https://cdn.jsdelivr.net/gh/free-whiteboard-online/Free-Erasorio-Alternative-for-Collaborative-Design@845c7ae4749892048ff9631f58d5a72778628690/uploads/2026-02-22T00-09-55-182Z-hfhytxe29.png" width="400" height="300">
<figcaption>Figura 2: Dentro de una matriz de interconexión.
</p>

###  Bloques de entrada y salida (IOB):
Permiten vincular el mundo externo con el chip. Están conectados a bancos de alimentación, lo que permite manejar una mayor corriente para la salida de señales. Tenga en cuenta que el chip no es una fuente de potencia, por lo que pueden manejar más corriente, pero siguen siendo de muy baja potencia. Es importante determinar cuándo usar un transistor como driver para circuitos que demanden mayor potencia. 

Tome en cuenta que se omitieron muchos detalles para lograr la mayor simplicidad en la explicación y así generar una idea básica de cómo opera la herramienta. Si desea expandir esta explicación y entender realmente el funcionamiento, descargue la hoja de datos y busque la sección de arquitectura de varias FPGA; puede usar documentación de Xilinx, Sipeed, etc.

# Tutorial
## Herramientas de código abierto para diseño digital utilizando la FPGA TangNano9k.

Este tutorial está diseñado para guiar a los estudiantes a través del uso de herramientas de código abierto para el diseño en FPGAs. 
A lo largo del curso, aprenderán a utilizar estas herramientas para desarrollar proyectos prácticos que les ayudarán a consolidar sus conocimientos de diseño lógico.

## Objetivo del Tutorial

El objetivo principal de este tutorial es proporcionar a los estudiantes los conocimientos y habilidades necesarias para utilizar herramientas de código abierto en el diseño de FPGAs. Al finalizar el tutorial, deberán ser capaces de aplicar estas herramientas en sus propios proyectos dentro del curso.

## Estructura del Tutorial

Este tutorial está dividido en varias secciones. Se recomienda seguir las secciones en el orden en que están presentadas, ya que cada una se basa en los conocimientos o elementos adquiridos en las anteriores. Al terminar cada sección se da un enlace a la siguiente sección.

1. [Instalación de las herramientas](https://github.com/FZumb4do/open_source_fpga_environment/wiki/1.-Instalaci%C3%B3n-de-las-herramientas)

2. [Uso del toolchain para diseño en FPGA](https://github.com/FZumb4do/open_source_fpga_environment/wiki/2.-Uso-del-toolchain-para-dise%C3%B1o-en-FPGA)

3. [Descarga de la plantilla](https://github.com/FZumb4do/open_source_fpga_environment/wiki/3.-Descarga-de-la-plantilla.)

4. [Primer diseño... Display 7 segmentos](https://github.com/FZumb4do/open_source_fpga_environment/wiki/4.-Primer-dise%C3%B1o...-Display-7-segmentos)

5. [Primer diseño, desde el RTL hasta el bitstream](https://github.com/FZumb4do/open_source_fpga_environment/wiki/5.-Primer-dise%C3%B1o-secuencial,-desde-el-RTL-hasta-el-bitstream)

## Requisitos

Antes de comenzar, asegúrese de cumplir con los siguientes requisitos:

- Acceso a una computadora con sistema operativo compatible con las herramientas que se utilizarán (Windows o Linux).
- Cuenta de Git, para el uso de repositorios.
- Acceso a una FPGA TangNano9k para implementar y probar los diseños.

## Instrucciones Generales

- **Completar todo el tutorial:** es importante que los estudiantes sigan todas las secciones y completen los ejercicios propuestos.
- **Reportar los resultados:** al final de cada sección, deberán reportar los resultados obtenidos. Esto puede incluir capturas de pantalla, códigos fuente y cualquier otra evidencia que demuestre que han completado la sección.

## Cómo Reportar Resultados

Para reportar los resultados, sigan estos pasos:

1. Crear un repositorio en su cuenta de GitHub para almacenar las evidencias.
2. Subir los archivos (capturas de pantalla, códigos, etc.) en el README del repositorio.
3. Proporcionar un enlace al repositorio al asistente del curso.


## Contacto

Si tienen alguna duda o necesitan asistencia, no duden en contactar al asistente del curso o publicar su pregunta en el foro de discusión.

---

¡Buena suerte y esperamos que disfruten aprendiendo sobre el diseño en FPGAs con herramientas de código abierto!

1. [Instalación de las herramientas](https://github.com/FZumb4do/open_source_fpga_environment/wiki/1.-Instalaci%C3%B3n-de-las-herramientas)

Referencias:
* GASIM: El Simulador Gráfico de Arreglos de Compuertas para el Aprendizaje de Arquitectura de FPGAs - Scientific Figure on ResearchGate. Available from: https://www.researchgate.net/figure/FPGA-completo-usando-GASIM-mostrando-la-arquitectura-de-malla-Los-bloques-amarillos-son_fig2_337840920 [accessed 21 Feb 2026]


## Ultima actualización:
- Felipe Zumbado
- 21-02-2026.