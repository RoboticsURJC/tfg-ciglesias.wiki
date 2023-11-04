El primer paso que debemos de dar antes de aventurarnos en este proyecto es conocer en qué punto de desarrollo se encuentra la humanidad en todo lo relacionado con este TFG. 

Como punto de partida inexperto, podemos subdividir el trabajo en tres 3 secciones bien diferenciadas:

* Modelado en 3D del objeto a tratar a partir de imágenes 2D
* Tratamiento del modelo 3D generado mediante una red neuronal, que se capaz de discernir los puntos de agarre óptimos del objeto.
* Manipulación del objeto por brazo robótico.

Por ello, hemos de investigar artículos científicos que estén vinculados a los conceptos mencionados anteriormente.
Comenzaremos con un artículo que arrojará luz sobre la forma de abordar este TFG, y que seguramente modifique los puntos anteriores.

## Robotic Grasping from Classical to Modern: A Survey
Este [artículo](https://arxiv.org/pdf/2202.03631.pdf) es muy interesante puesto que hace una revisión de los avances que existentes en el agarre robótico: desde las formulaciones clásicas hasta las soluciones modernas.
Se analizan varias representaciones del agarre, tales como:

* Representación del agarre basada en contacto. En función de un conjunto de puntos de contacto con el objeto. La idea es que en cada uno de esos puntos se aplican unas fuerzas y torques para equilibrar las fuerzas externas, consiguiendo un agarre estable.
* Regiones de contacto independientes. Se propone para superar las limitaciones de la anterior. Puesto que no siempre se pueden ubicar los puntos de contactoen entornos del mundo real, se plantean las regiones de contacto independientes (ICRs). Éstas son áreas del contorno del objeto que garantizan un agarre estable.
* Representación de agarre SE(3). Se utiliza para grippers de mandíbula paralela y está basada en la posición y orientación del gripper con el objeto. Puesto que las cinemáticas de esas pinzas son simples, los puntos de contacto se pueden determinar a través de la pose de dicha herramienta g = (x,y,z,rx,ry,rz).
* Representación de agarre basada en puntos. Gracias a los avances en la visión 2D, ahora se puede sintetizar agarres en imágenes RGB en vez de en nubes de puntos 3D, con lo que la representación del agarre se simplifica.
* Representación de agarre con rectángulos orientados. Se plantea para superar las limitación del anterior, que no modela el tamaño del gripper. Los rectángulos orientados incluyen 5 dimensiones (x,y,w,h,θ), representando el centro del rectángulo, la anchura, altura y orientación del gripper. Permite modelar el tamaño y la orientación del gripper, y actualmente se utiliza bastante.
* Mapas de agarre a nivel de píxel. Parte de la idea de que los agarres en un objeto o imagen son infinitos. Comenta que se publicaron varios artículos científicos sobre este método, basados en la representación del agarre con rectángulos orientados. Se aborda la síntesis del agarre como un problema de segmentación de imágenes. Así, el mapa de agarre viene dado por  **G **= (**Q**,**W**,**H**,**Θ**).
> Q es la probabilidad de que un punto en la imagen sea adecuado para el agarre.
> W se refiere al width map y sería el ancho necesario del gripper para el agarre.
> H se refiere al height mapa e indica la altura necesaria del gripper para el agarre.
> Θ se refiere al mapa de orientación y representa la orientación del gripper para un agarre efectivo.
En definitiva, el grasp map o mapa de agarre nos da una representación detallada de la idoneidad cada píxel en la imagen para llevar a cabo el agarre.
A continuación se evaluarán los métodos clásicos y modernos en lo referente al agarre de robots.
### Síntesis de agarre analítica

[TODO] Métodos clásicos

### Síntesis de agarre basada en datos
[TODO] Métodos modernos

## Live Dense Reconstruction with a Single Moving Camera

El segundo [artículo](https://www.doc.ic.ac.uk/~ajd/Publications/newcombe_davison_cvpr2010.pdf) que analizaremos tendrá como autor a Richard A. Newcombe y Andrew J. Davison. En él se habla de un método que permite la reconstrucción rápida y detallada en tiempo real de una escena haciendo uso de una cámara. 

Emplea una técnica llamada SFM (Structure From Motion) que crea modelos 3D de objetos o escenas a partir de imágenes 2D. Funciona mediante la estimación de la posición 3D de la cámara y la ubicación de los puntos en la escena a partir de las imágenes. Así, con la localización en el espacio de la cámara y la nube de puntos se puede crear un modelo tridimensional de la escena. 

Lo verdaderamente novedoso es el uso de una malla base aproximada y suave generada a partir del SFM para predecir la vista de la escena desde diferentes ángulos, marcos de referencia automáticamente seleccionados que cubren la escena al completo. Posteriormente, se ajusta dicha malla base para obtener mapas de profundidad muy precisos utilizando flujo óptico predictivo de vista y una actualización de flujo de escena restringida. Expliquemos estos dos conceptos:
* Flujo óptico predictivo de vista: significa que se está previendo cómo cambian los píxeles en la imagen cuando la cámara se mueve. Con ello se entiende la profundidad de los objetos en la escena.
* Actualización de flujo de escena restringida: para mejorar la precisión de los mapas de profundidad, se aplican restricciones a la forma que se actualiza la información de movimiento en la escena.
![Captura de pantalla 2023-10-19 092226](https://github.com/RoboticsURJC/tfg-ciglesias/assets/60138852/17171bca-c384-4f3a-9d4d-10fd8f2e299e)

Este artículo es realmente interesante por el hecho de que se puede reconstruir entornos interiores mediante hardware convencional y barato, pues solo se precisa de una cámara.




