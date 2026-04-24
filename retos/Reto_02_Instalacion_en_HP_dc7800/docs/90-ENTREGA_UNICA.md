# ENTREGA ÚNICA · Reto 02

> Este documento reúne toda la información necesaria para exportar la entrega final a PDF.

---

## 1. Portada

- Alumno/a: pagarvi 66
- Grupo: 4
- Curso: 1.º ASIR (Bilingüe)
- Fecha: 24/04/2026

## 2. Introducción

El objetivo de este reto es instalar un sistema operativo Linux en un equipo
físico real (HP Compaq dc7800) utilizando Ventoy como herramienta de arranque
multidisco. La práctica se enmarca en la UT5 del módulo de Implantación de
Sistemas Operativos, donde se trabajan los procesos de instalación, configuración
y resolución de incidencias en entornos reales de hardware.

## 3. Preparación del USB con Ventoy

### 3.1 Datos del pendrive
- Marca y modelo: (Intenso)
- Capacidad: 16GB

### 3.2 Preparación de Ventoy
Se descargó Ventoy desde su web oficial (ventoy.net), se descomprimió el
archivo y se ejecutó el instalador seleccionando el USB como unidad de destino.
Tras confirmar el formateo, el USB quedó listo para copiar ISOs directamente.

### 3.3 Relación de ISOs en el USB
- ISO 01: `carbon-1-260211-amd64.hybrid.iso` — BunsenLabs Linux (principal)
- ISO 02: `linuxmint-22.3-xfce-64bit.iso` — Linux Mint XFCE (alternativa)
- ISO 03: `MX-25.1_April_Xfce.iso` — MX Linux (respaldo)

### 3.4 Evidencias
- Captura del contenido del USB: ![USB](../assets/img/10-ventoy_preparado/contven.png)
- Captura del menú de Ventoy: ![Ventoy](../assets/img/20-intentos/ventoy.jpeg)

## 4. Plan de instalación

### 4.1 Orden previsto de intento
- Primera opción: BunsenLabs Linux
- Segunda opción: Linux Mint XFCE
- Tercera opción: antiX Linux

### 4.2 Criterios para cambiar de ISO
Se pasaría a la siguiente ISO en caso de que la anterior no arrancase
correctamente desde Ventoy, no llegase al instalador, o produjese errores
durante el proceso de instalación que no pudiesen resolverse en un tiempo
razonable.

## 5. Desarrollo de la instalación en el HP Compaq dc7800

### 5.1 Arranque desde USB
- Método o tecla usada: F10 (menú de arranque del equipo)
- ¿Se detectó correctamente el USB? Sí
- ¿Ventoy arrancó? Sí

### 5.4 Intento con ISO — antiX Linux
- ¿Arrancó? No (fallo de hardware en el primer equipo)
- ¿Entró al instalador? No
- ¿Terminó la instalación? No
- ¿Hubo que cambiar de ISO? No — se cambió de equipo
- Problemas: Cortocircuito por tarjeta de expansión de impresora; BIOS sin respuesta de teclado; equipo bloqueado en BIOS sin imagen (CPU/placa muerta)
- Soluciones: Retirar la tarjeta; insistir en el teclado; cambio de PC por orden del profesor


## 6. Sistema finalmente instalado

- Distribución: antiX Linux
- Versión: antiX-23
- ¿Arranca sin el USB? Sí
- Evidencias del sistema instalado: ![Sistema](../assets/img/20-intentos/resultado.jpeg)

## 7. Problemas encontrados y soluciones aplicadas

El principal problema fue un fallo de hardware en el equipo original: la tarjeta
de expansión de la impresora provocaba un cortocircuito que impedía el arranque
normal. Al retirarla, la BIOS no leía correctamente el teclado, lo que dificultó
la configuración. Finalmente el equipo quedó bloqueado en la BIOS sin imagen ni
errores, apuntando a una CPU o placa base defectuosa. Por orden del profesor se
cambió de PC y la instalación pudo completarse con normalidad en el nuevo equipo.

## 8. Conclusión final

La distribución finalmente instalada fue antiX Linux en su versión 23. Aunque
era la tercera opción del plan, el motivo del cambio de equipo no fue un fallo
de la ISO sino un problema de hardware irrecuperable en el PC original. Una vez
en el nuevo equipo, la instalación se completó sin incidencias. Este proceso ha
enseñado la importancia de verificar el estado del hardware antes de iniciar
cualquier instalación y de tener siempre un plan alternativo preparado, tanto en
ISOs como en equipos disponibles.

## 9. Bibliografía

- [Ventoy](https://www.ventoy.net/) — web oficial, descarga e instalación
- [antiX Linux](https://antixlinux.com/) — web oficial, descarga de ISO y documentación
- [antiX Wiki](https://antixlinux.com/wiki/) — guía de instalación oficial
- [MuyLinux — Ventoy](https://www.muylinux.com/2024/04/11/ventoy-so-usb/) — guía práctica de uso con ISOs de Linux