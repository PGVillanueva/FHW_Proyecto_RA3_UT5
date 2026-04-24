# Problemas encontrados y soluciones aplicadas

En esta sección se recopilan los fallos o dificultades del proceso.  
No importa que hayan sido pequeños o grandes: lo importante es que queden bien explicados.

## Incidencia 1
- Descripción: La tarjeta de expansión de la impresora estaba provocando un cortocircuito en el equipo
- Cuándo apareció: Al conectar el equipo antes de intentar arrancar desde el USB
- Posible causa: Tarjeta de expansión defectuosa o mal asentada en el slot
- Solución aplicada: Retirar físicamente la tarjeta de expansión de la impresora
- Resultado: El cortocircuito desapareció y el equipo pudo encenderse

## Incidencia 2
- Descripción: La BIOS no leía correctamente los inputs del teclado, lo que impedía navegar con normalidad
- Cuándo apareció: Al intentar acceder a la BIOS para cambiar la fecha tras retirar la tarjeta
- Posible causa: Posible fallo en el controlador USB de la placa base o incompatibilidad con el teclado conectado
- Solución aplicada: Insistir repetidamente en las teclas hasta lograr realizar los cambios necesarios
- Resultado: Se consiguió cambiar la fecha a duras penas, pero el problema persistió durante toda la sesión en BIOS

## Incidencia 3
- Descripción: El equipo se quedaba bloqueado en la BIOS sin dar imagen ni mensajes de error, sin poder continuar
- Cuándo apareció: Tras conseguir modificar la fecha en la BIOS e intentar arrancar
- Posible causa: CPU o placa base defectuosa (hardware muerto)
- Solución aplicada: Cambio de equipo por orden del profesor al no poder resolver un fallo de hardware físico
- Resultado: Se abandonó el equipo y se continuó la práctica en un PC diferente

## Aprendizaje técnico
Este proceso enseña que antes de iniciar cualquier instalación conviene revisar el hardware del equipo: comprobar que no hay tarjetas o periféricos defectuosos conectados, verificar que la BIOS responde con normalidad y confirmar que el equipo arranca de forma estable. Un fallo de hardware físico no tiene solución por software, y detectarlo pronto evita perder tiempo. Para futuras instalaciones, se hará una comprobación básica del equipo antes de empezar.