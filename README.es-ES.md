# Jack's Car Rental <br/> Un Ejemplo de Aprendizaje por Refuerzo Usando Python
## Introducción
Este pequeño paquete en Python resuelve el problema de Jack's Car Rental definido
en el clásico libro de aprendizaje por refuerzo
**_Reinforcement Learning: An Introduction_** de Sutton y Barto &copy; 2012
(Ejemplo 4.2, Capítulo 4)

El problema original dice lo siguiente:
> **Ejemplo 4.2**:
Jack's Car Rental Jack administra dos ubicaciones para una empresa de alquiler de coches a nivel nacional.
Cada día, algunos clientes llegan a cada ubicación para alquilar coches.
Si Jack tiene un coche disponible, lo alquila y recibe
un crédito de $10 de la empresa nacional.
Si se queda sin coches en esa ubicación, se pierde el negocio.
Los coches están disponibles para alquilar al día siguiente de que se devuelven.
Para ayudar a garantizar que los coches estén disponibles donde se necesitan,
Jack puede moverlos entre las dos ubicaciones durante la noche, a un costo de $2 por coche movido.
Suponemos que el número de coches solicitados y devueltos en cada ubicación son variables aleatorias de Poisson,
lo que significa que la probabilidad de que el número sea n es λ^n * e^(−λ) / n!,
donde λ es el valor esperado.
Supongamos que λ es 3 y 4 para solicitudes de alquiler en la primera y segunda ubicación, y 3 y 2 para devoluciones.
Para simplificar ligeramente el problema, asumimos que no puede haber más de 20 coches en cada ubicación
(cualquier coche adicional se devuelve a la empresa nacional,
y por tanto desaparece del problema)
y un máximo de cinco coches pueden ser movidos de una ubicación a otra en una noche.
Tomamos la tasa de descuento como γ = 0.9 y formulamos esto como un MDP finito continuo,
donde los pasos de tiempo son días,
el estado es el número de coches en cada ubicación al final del día,
y las acciones son los números netos de coches movidos entre las dos ubicaciones durante la noche.

> **¿Cuál es la política óptima de transferencia de coches entre las sucursales?**


## Ejecutar el código
- Lenguaje: python3
- Librerías requeridas:
    - *numpy*, *scipy* para computación numérica y estadística;
    - *matplotlib* para gráficos.

Sugiero usar un entorno virtual para ejecutar el código:
```bash
pyvenv venv
source venv/bin/activate
pip install -r requirements.txt
```

Asegúrate de que la librería pueda ser encontrada por python
```bash
export PYTHONPATH = /path/to/jackscarrental/
```

Ahora estás listo para ejecutar la demostración.
Ve al directorio tests y escribe:
```bash
python scripts_you_want_to_run.py
```
## Estructura del código
Todo el código computacional principal está bajo el directorio jackscarrental/
como una librería de Python.

Los códigos de prueba, ejemplo y demostración están bajo el directorio tests/.

## Detalles de implementación

### Rendimiento
Se utilizan dos técnicas para mejorar el rendimiento:
- Los resultados de scipy.stats.poisson se almacenan en caché.
- Se usa operación matricial de numpy siempre que sea posible para evitar bucles de Python, que son lentos.

### Interpretación del problema: cuando las solicitudes son mayores que la disponibilidad
Cuando las solicitudes son mayores que los coches disponibles, en el problema original de Sutton, creo que la recompensa es cero.
Sin embargo, en mi solución aquí, interpreto la situación de manera diferente:
doy las recompensas según los coches disponibles.
Esto complica el cómputo.

### Castigo por mala acción: cuando se intenta mover más coches de los disponibles
Se añade un castigo por acciones que intentan mover más coches de los que hay en una ubicación,
de lo contrario, la mejor política siempre intentará mover el máximo permitido cuando no hay suficientes coches disponibles en un lugar.

## Referencia:
- https://github.com/swiffo/Dynamic-Programming-Car-Rental

Comparado con la solución anterior, la presentada en este repositorio es mucho más rápida gracias a las técnicas mencionadas anteriormente.
