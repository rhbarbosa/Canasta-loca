# Canasta Loca 1 vs 1

Un juego de basket estilo FIFA en línea y offline fácil de jugar.

**Jugar:** https://rhbarbosa.github.io/Canasta-loca/

- 1 jugador contra la CPU (4 dificultades y modo Copa)
- 2 jugadores en el mismo dispositivo, frente a frente
- En línea entre dos dispositivos con un código de sala de 4 dígitos, sin cuenta

Todo el juego vive en `index.html`. El modo en línea conecta los dos dispositivos directamente con [PeerJS](https://peerjs.com) (WebRTC) y, si no se puede, usa un relevo por MQTT público.

Incluye dos deportes (basket y soccer), que se eligen con el botón CAMBIAR del menú.

La carpeta `lab/` solo redirige al juego: ahí estuvo la versión de prueba, que ya quedó integrada.
