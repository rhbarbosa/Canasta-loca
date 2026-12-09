# Canasta Loca 1 vs 1

Un juego de basket estilo FIFA en línea y offline fácil de jugar.

**Jugar:** https://rhbarbosa.github.io/Canasta-loca/

- 1 jugador contra la CPU (4 dificultades y modo Copa)
- 2 jugadores en el mismo dispositivo, frente a frente
- En línea entre dos dispositivos con un código de sala de 4 dígitos, sin cuenta

Todo el juego vive en `index.html`. El modo en línea conecta los dos dispositivos directamente con [PeerJS](https://peerjs.com) (WebRTC) y, si no se puede, usa un relevo por MQTT público.

## Versión de prueba

Copia aparte donde se prueban los cambios nuevos antes de pasarlos al juego original (lobby nuevo, soccer): https://rhbarbosa.github.io/Canasta-loca/lab/

Vive en la carpeta `lab/`, guarda su avance por separado y usa salas en línea distintas. Desde el menú del juego original se entra con el botón VERSIÓN DE PRUEBA (arriba a la derecha) y se regresa con JUEGO ORIGINAL.
