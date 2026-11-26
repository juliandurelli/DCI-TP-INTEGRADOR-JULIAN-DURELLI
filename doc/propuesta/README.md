## Propuesta ##

**Trabajo:** réplica de la placa **Grove - 4-Channel SPDT Relay** de Seeed Studio. Se toma el esquemático original como referencia y se rediseña el **PCB propio** en KiCad 10.

* Autor: Julian Durelli
* Cursada: OCT-NOV-DIC 2026 (DCI, FIUBA)

### Origen del diseño ###

* Página del producto (wiki de Seeed Studio): [Grove - 4-Channel SPDT Relay | Seeed Studio Wiki](https://wiki.seeedstudio.com/Grove-4-Channel_SPDT_Relay/)
* Archivos originales de Seeed (Eagle), copiados en esta carpeta solo como referencia:
  * Esquemático de referencia en PDF: [Grove - 4-Channel SPDT Relay.pdf](Grove%20-%204-Channel%20SPDT%20Relay.pdf)
  * Esquemático Eagle: `Grove - 4-Channel SPDT Relay.sch`
  * Placa Eagle: `Grove - 4-Channel SPDT Relay.brd`

La autoría del diseño original corresponde a Seeed Studio. Este trabajo es una réplica con fines educativos.

### Objetivo del trabajo ###

Hacer una **copia del esquemático** original y diseñar **mi propio PCB** a partir de él: colocación de componentes, ruteo, plano de masa y reglas de diseño propias, con las bibliotecas y los footprints de KiCad. El esquemático se redibujó en KiCad con dos hojas jerárquicas: la hoja principal (microcontrolador, alimentación y conectores) y una hoja de relés que se repite dos veces (2 canales por hoja, 4 en total).

### Función del circuito ###

Placa de **4 relés de potencia tipo SPDT** (conmutados, con contactos NC, COM y NO) controlados por **I²C** a través de un conector Grove. Un microcontrolador a bordo recibe los comandos por I²C y activa cada canal por medio de un transistor que maneja la bobina del relé. Cada canal tiene un LED indicador y un diodo de rueda libre.

Características principales (según la wiki de Seeed):

* Alimentación: 5 V por el conector Grove.
* Corriente de bobina por relé: 89,3 mA (consumo nominal 0,45 W).
* Relés: SRD-05VDC-SL-C, 10 A a 250 VAC o 30 VDC.
* Interfaz de entrada: I²C. Dirección por defecto 0x11 o 0x12, configurable entre 0x00 y 0x7F.
* Salida: bornera atornillable de 3 vías por canal (NC / COM / NO).
* Interfaz de programación: SWD, en el reverso de la placa. El bootloader por I²C se activa llevando BOOT a nivel alto.

### Componentes principales ###

| Función | Componente |
|---|---|
| Microcontrolador | STM32F030F4P6 (TSSOP-20) |
| Regulador de tensión 5 V a 3,3 V | AP7333-33SRG (SOT-23) |
| Relés | SRD-05VDC-SL-C (Sanyou), 5 V, SPDT |
| Transistores | S9013 (NPN) y 2N7002 (MOSFET canal N), SOT-23 |
| Diodos | LL4148 (rueda libre) y LED indicador por canal |
| Conectores | Grove I²C (JST PH 4 vías), borneras de 3 vías, encabezado de 2x4 pines (SWD / I²C / BOOT) |

Las hojas de datos están en la carpeta [`info/`](../../info).

> Nota: la wiki indica que versiones posteriores de la placa cambiaron el microcontrolador al MM32F031F6P6. Esta réplica sigue el esquemático de referencia con el **STM32F030F4P6**.

### Imágenes de la placa original ###

**Vista general (frente):**

![Vista general de la placa](main.jpg)

**Frente, con la descripción de los pines (conector Grove y bornera de cada canal):**

![Frente con pines](pin_map_front.jpg)

**Reverso, con la interfaz SWD, la interfaz I²C y las pistas de alta tensión:**

![Reverso con pines](pin_map_back.jpg)

**Ejemplo de conexión con una placa Seeeduino y su Base Shield por I²C:**

![Conexión con Base Shield](conexion_base_shield.jpg)

### Notas para el diseño propio ###

* Contorno de la placa: aproximadamente 120 x 60 mm (el original) a 2 capas.
* Los contactos de los relés manejan hasta 250 VAC: se usan pistas anchas (1 mm o más) y una separación mayor respecto de las pistas de baja tensión.
* La parte de alta tensión (borneras y contactos) se mantiene alejada de la parte lógica (microcontrolador y conector Grove).
* Plano de masa en la cara trasera (B.Cu).
