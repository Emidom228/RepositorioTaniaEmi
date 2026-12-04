# Catapulta y Escaneo 
> 13 de noviembre - 4 Diciembre

## **Escaneo 3d**

### **Escaneo del busto**  
**Preparacion**  

- Conectamos el escáner a la computadora.
- Abrimos el programa (RealityScan / Creality Scan).
- Creamos un proyecto nuevo para cada uno de los ocho integrantes del equipo.

**Durante el escaneo**  

- Caminamos alrededor de la persona con el escáner en la mano.
- Mientras lo hacíamos, vigilábamos una luz de color en la pantalla que indica si estamos a buena distancia:  

    - Azul: muy cerca de la persona.
    - Verde: distancia perfecta
    - Amarillo o rojo: estás muy lejos.

<div style="display: flex; gap: 10px;">
  <div style="flex: 1; text-align: center;">
    <img src="https://emidom228.github.io/RepositorioTaniaEmi/img/escaneo.jpeg" alt="Descripción 1" width="50%">
    <p> Escaneo final </p>
  </div>
  
</div>

### **Convertir el escaneo a un modelo 3D**

1. **Fusión:** Aquí unimos todas las capturas en una sola nube de puntos y la hicimos más ligera para que la computadora la manejara mejor.  

    - Resolución: 0.5 mm. Combina los más de 13,000 cuadros capturados, conservando el detalle de la cara sin que el archivo pese demasiado.
    - Eliminación de ruido: 50%. Borra los puntos sueltos de color naranja que aparecían alrededor del cabello y del pecho.
    - Aplicar: Al final se confirmó el proceso para dejar la nube de puntos ya unificada.

2. **Malla:** Se transformó esa nube de puntos en un modelo sólido hecho de pequeños triángulos (una "malla").
    - Triángulos: 0.2M (200 mil).
    - Suavizado de la malla: Medio. 
    - Suavizado de limites: Medio.
    - Quitar piezas aisladas: 5%. 
    - Rellenar agujeros pequeños: Activado (35 o 40). Tapa los huecos en zonas difíciles de escanear.

### **Modelo para imprimir**
Los modelos que salieron del escaneo tenían tantos triángulos (200 mil) que, al abrirlos en programas de diseño como SolidWorks, la computadora tardaba muchísimo o se trababa. Para no tener que bajarles la calidad, los pasamos directamente a Bambu Lab Studio, que los maneja sin problema. 

- **Unir las piezas:** Importamos dos cosas: la base (un pedestal) y el busto escaneado. Con la herramienta Combinar las agrupamos para moverlas como si fueran una sola pieza.
- **Ajustar tamaño y posición:** Pusimos la altura de la cabeza en 50 para que quedara centrada y bien proporcionada con respecto a la base.
- **Ensamblar:** Con la herramienta Ensamblar, elegimos primero la cara de arriba de la base (donde iría la figura) y luego la cara de abajo del busto. Así las dos piezas encajaron de forma directa y quedaron niveladas.
- **Soportes:** Ajustamos la posición final y activamos los soportes para sostener las partes que sobresalen de la cara. (mentón, nariz,  orejas)

<div style="display: flex; gap: 10px;">
  <div style="flex: 1; text-align: center;">
    <img src="https://emidom228.github.io/RepositorioTaniaEmi/img/modelo3d.jpeg" alt="Descripción 1" width="100%">
    <p> Pieza unificada con la base  </p>
  </div>
  
</div>

### **Imprimir en 3D**

Realizamos la impresión de las piezas, con una boquilla de 0.2mm. Aunque tardo más tiempo, logramos que lo rasgos faciles estuvieran más definidos.

--- 
Tania Hernández Cruz 
