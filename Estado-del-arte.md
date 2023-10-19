El primer paso que debemos de dar antes de aventurarnos en este proyecto es conocer en qué punto de desarrollo se encuentra la humanidad en todo lo relacionado con este TFG. 

Podemos subdividir el trabajo en tres 3 secciones bien diferenciadas:

* Modelado en 3D del objeto a tratar a partir de imágenes 2D
* Tratamiento del modelo 3D generado mediante una red neuronal, que se capaz de discernir los puntos de agarre óptimos del objeto.
* Manipulación del objeto por brazo robótico.

Por ello, hemos de investigar artículos científicos que estén vinculados a los conceptos mencionados anteriormente.

El primer [artículo](https://www.doc.ic.ac.uk/~ajd/Publications/newcombe_davison_cvpr2010.pdf) que analizaremos tendrá como autor a Richard A. Newcombe y Andrew J. Davison. En él se habla de un método que permite la reconstrucción rápida y detallada en tiempo real de una escena haciendo uso de una cámara. 

Emplea una técnica llamada SFM (Structure From Motion) que crea modelos 3D de objetos o escenas a partir de imágenes 2D. Funciona mediante la estimación de la posición 3D de la cámara y la ubicación de los puntos en la escena a partir de las imágenes. Así, con la localización en el espacio de la cámara y la nube de puntos se puede crear un modelo tridimensional de la escena. 

Lo verdaderamente novedoso es el uso de una malla base aproximada y suave generada a partir del SFM para predecir la vista de la escena desde diferentes ángulos, marcos de referencia automáticamente seleccionados que cubren la escena al completo. Posteriormente, se ajusta dicha malla base para obtener mapas de profundidad muy precisos utilizando flujo óptico predictivo de vista y una actualización de flujo de escena restringida. Expliquemos estos dos conceptos:
* Flujo óptico predictivo de vista: significa que se está previendo cómo cambian los píxeles en la imagen cuando la cámara se mueve. Con ello se entiende la profundidad de los objetos en la escena.
* Actualización de flujo de escena restringida: para mejorar la precisión de los mapas de profundidad, se aplican restricciones a la forma que se actualiza la información de movimiento en la escena.
![Captura de pantalla 2023-10-19 092226](https://github.com/RoboticsURJC/tfg-ciglesias/assets/60138852/17171bca-c384-4f3a-9d4d-10fd8f2e299e)

Este artículo es realmente interesante por el hecho de que se puede reconstruir entornos interiores mediante hardware convencional y barato, pues solo se precisa de una cámara.


