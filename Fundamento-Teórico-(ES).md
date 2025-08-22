_View this page in [English](Theoretical-Foundation-(EN))_

---

Esta sección describe las leyes físicas fundamentales que la simulación utiliza para calcular los campos magnéticos.

### Ley de Biot-Savart

La ley de Biot-Savart es una ecuación fundamental de la magnetoestática que describe el campo magnético generado por una corriente eléctrica constante. Es el análogo magnético de la Ley de Coulomb para campos eléctricos.

La ley establece que el campo magnético infinitesimal `d**B**` en un punto `P` generado por un pequeño segmento de un conductor `d**l**` que transporta una corriente `I` es:

<div align="center">
  <img src="https://latex.codecogs.com/svg.image?d\mathbf{B}&space;=&space;\frac{\mu_0}{4\pi}&space;\frac{I(d\mathbf{l}&space;\times&space;\mathbf{\hat{r}})}{r^2}" title="d\mathbf{B} = \frac{\mu_0}{4\pi} \frac{I(d\mathbf{l} \times \mathbf{\hat{r}})}{r^2}" />
</div>

Donde:
*   `μ₀` es la permeabilidad del vacío, una constante fundamental.
*   `I` es la corriente en el conductor.
*   `d**l**` es un vector que representa una porción infinitesimal del conductor, apuntando en la dirección de la corriente.
*   `**r̂**` es el vector unitario que apunta desde el segmento `d**l**` hacia el punto `P` donde se mide el campo.
*   `r` es la distancia desde `d**l**` hasta el punto `P`.

Para obtener el campo magnético total (**B**) en el punto `P`, es necesario sumar (integrar) las contribuciones de todos los segmentos de corriente a lo largo de todo el conductor. Las funciones en el archivo `src/lib/physics/biotSavart.ts` son el resultado de resolver esta integral para geometrías específicas (cable, espira).

### Ley de Ampere

La ley de Ampere es otra ley fundamental que relaciona la circulación de un campo magnético a lo largo de una trayectoria cerrada con la corriente eléctrica neta que atraviesa el área delimitada por esa trayectoria.

La ley se expresa matemáticamente como:

<div align="center">
  <img src="https://latex.codecogs.com/svg.image?\oint&space;\mathbf{B}&space;\cdot&space;d\mathbf{l}&space;=&space;\mu_0&space;I_{\text{enc}}" title="\oint \mathbf{B} \cdot d\mathbf{l} = \mu_0 I_{\text{enc}}" />
</div>

Donde:
*   `∮ **B** ⋅ d**l**` es la integral de línea del campo magnético a lo largo de una trayectoria cerrada (conocida como "bucle amperiano").
*   `I_enc` es la corriente eléctrica total encerrada por el bucle.

Mientras que la Ley de Biot-Savart siempre es válida, la Ley de Ampere es especialmente útil para calcular el campo magnético en situaciones con un alto grado de simetría, como es el caso del **cable recto infinito** y el interior de un **solenoide ideal**, ya que simplifica enormemente los cálculos.
