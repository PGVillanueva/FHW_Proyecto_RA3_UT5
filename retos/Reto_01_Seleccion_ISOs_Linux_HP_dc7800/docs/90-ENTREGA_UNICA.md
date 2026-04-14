# ENTREGA ÚNICA · Reto 01

## Índice

1. Portada
2. Introducción  
3. Análisis del equipo real  
4. Selección de las 3 ISOs  
5. Configuración de la máquina virtual  
6. Resultados de las pruebas
7. Conclusión final
8. Bibliografía  
---

## 1. Portada

- Alumno/a: Pablo Garcia Villanueva
- Grupo: 1º 
- Curso: ASIR
- Fecha: 14-04-2026

![Portada](../assets/img/00-portada/portada.png)

## 2. Introducción

En este reto se plantea una situación parecida a la de un taller técnico real: antes de instalar un sistema en un equipo antiguo, conviene preparar varias opciones y comprobarlas.

El equipo objetivo es un **HP Compaq dc7800**, un ordenador veterano que puede presentar limitaciones de hardware. Por ello, en lugar de apostar por una sola distribución, se seleccionan varias **ISOs Linux ligeras** y se validan previamente en una **máquina virtual**.

La idea es parecida a llevar tres llaves para una cerradura vieja: puede que la primera abra a la primera, puede que otra se atasque, y puede que una tercera sea la que finalmente permita trabajar sin problemas. Por eso en este reto se eligen **tres candidatas**, se comparan y se prueban.

Los objetivos concretos son:

- analizar el hardware del equipo real;
- seleccionar tres distribuciones Linux razonables;
- justificar técnicamente cada elección;
- probar las tres en una VM;
- documentar resultados con capturas;
- decidir un orden de instalación para el aula taller.


## 3. Análisis del equipo real

**HP Compaq dc7800** (P3049C09W9RAL):
- **Placa base:** HP Compaq dc7800 / 4 slots RAM
- **Microprocesador:** Intel Core(TM)2 Duo CPU E6750
- **Memoria RAM:** Elpida EBE1UPAGW-AE-F 1 GB DDR2 667 MHz
- **Disco HDD/SSD:** Seagate Barracuda GRXP/MH / ST3160815AS (SATA II, capacidad 160 GB aprox.)
- **Fuente de alimentación:** HP DPS-230B-A (Potencia 280W)
- **Tarjeta de expansión:** Belkin / Silicon Image / Expansion Firewire 400

El equipo es de arquitectura x86 (32/64 bits), con BIOS legacy y hardware de 2008 aprox.

## 4. Selección de las 3 ISOs

### 4.1 Criterios usados
- Ligereza: < 1 GB RAM en uso
- Compatibilidad BIOS legacy
- Soporte para hardware antiguo (SATA II, Core 2 Duo)
- Estabilidad y comunidad activa

### 4.2 Tabla comparativa
| ISO | Entorno | RAM uso aprox. | Base |
|---|---|---|---|
| BunsenLabs | Openbox | 200-300 MB | Debian |
| Linux Mint Xfce | Xfce | 400-500 MB | Ubuntu (Debian)|
| MX Linux Xfce | Xfce | 400-500 MB | Debian |

### 4.3 Ficha resumida de ISO 01
- **Distribución:** BunsenLabs Linux
- **Versión:** 240123
- **Motivo de elección:** Muy ligera, optimizada para hardware antiguo
- **Papel dentro del plan:** Principal

### 4.4 Ficha resumida de ISO 02
- **Distribución:** Linux Mint Xfce
- **Versión:** 22.3 xcfe
- **Motivo de elección:** Entorno pulido, buen soporte drivers
- **Papel dentro del plan:** Alternativa

### 4.5 Ficha resumida de ISO 03
- **Distribución:** MX Linux Xfce
- **Versión:** 25.1 xcfe
- **Motivo de elección:** Estable, ligera, comunidad activa
- **Papel dentro del plan:** Respaldo

## 5. Configuración de la máquina virtual
- **CPU:** 2 núcleo (replica el Core 2 Duo)
- **RAM:** 1024 MB (igual al equipo real)
- **Disco virtual:** 30 GB VDI, dinámicamente asignado
- **Controlador de almacenamiento:** SATA (como el Seagate del real)
- **Red:** No
- **Audio / vídeo / otros ajustes relevantes:** Gráficos VMSVGA, 128 MB vídeo

## 6. Resultados de las pruebas


### 6.1 ISO 01
- ¿Arranca? Sí
- ¿Entra al instalador? Sí
- ¿Se instala? Sí
- ¿Arranca después? Sí
- Incidencias: No
- Capturas:
  ![Imagen 2](../assets/img/20-vm_iso_01/2.png)
  ![Imagen 3](../assets/img/20-vm_iso_01/3.png)


### 6.2 ISO 02
- ¿Arranca? Sí
- ¿Entra al instalador? Sí
- ¿Se instala? Sí
- ¿Arranca después? Sí
- Incidencias: No
- Capturas:
  ![Imagen 1](../assets/img/21-vm_iso_02/1.png)
  ![Imagen 2](../assets/img/21-vm_iso_02/2.png)
  ![Imagen 3](../assets/img/21-vm_iso_02/3.png)


### 6.3 ISO 03
- ¿Arranca? Sí
- ¿Entra al instalador? Sí
- ¿Se instala? Sí
- ¿Arranca después? Sí
- Incidencias: No
- Capturas:
  ![Imagen 1](../assets/img/22-vm_iso_03/1.png)
  ![Imagen 2](../assets/img/22-vm_iso_03/2.png)
  ![Imagen 3](../assets/img/22-vm_iso_03/3.png)

## 7. Conclusión final
Las tres distribuciones Linux seleccionadas son completamente compatibles con el HP Compaq dc7800 y han superado sin incidencias todas las fases de prueba.

## 8. Bibliografía
### Ejemplo de formato
- BunsenLabs Linux. Página oficial. https://www.bunsenlabs.org/
- Linux Mint. Página de descargas. https://linuxmint.com/download.php 
- MX Linux. Sitio oficial. https://mxlinux.org/

### Fuentes utilizadas por el grupo
- Anti X linux. Pagina principal, https://antixlinux.com/ 
- Puppy linux. Pagina informativa. https://puppylinux-woof-ce.github.io/ 
- Tiny Core Linux. Pagina de bienvenida. http://www.tinycorelinux.net/ 
