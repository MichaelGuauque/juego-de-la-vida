## Descripción del Juego

Desarrollaremos una versión simplificada del juego **"La Vida"** de John Conway.  
En este juego, una matriz bidimensional representa una población de células, donde
cada célula está viva o muerta. En cada iteración (generación), el estado de cada
célula se actualiza basándose en el estado de sus vecinos. El juego simula la
evolución de esta población a lo largo del tiempo.

## Reglas del Juego

### 1. Célula Viva
- Si tiene menos de dos vecinos vivos, muere por **"soledad"**.
- Si tiene dos o tres vecinos vivos, sobrevive a la siguiente generación.
- Si tiene más de tres vecinos vivos, muere por **"sobrepoblación"**.

### 2. Célula Muerta
- Si tiene exactamente tres vecinos vivos, nace y se convierte en una célula viva.
