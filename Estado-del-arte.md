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

## Wonder3D: Single Image to 3D using Cross-Domain Diffusion

Este [artículo](https://arxiv.org/pdf/2310.15008.pdf) resulta muy interesante. Mediante la técnica del cross-domain diffusion permite crear objetos en 3D a partir de una única imagen. Increíble la verdad.
![fig_teaser](https://github.com/RoboticsURJC/tfg-ciglesias/assets/60138852/b17024c0-8dbd-42f0-a080-9f653f915008)


Nos dirigimos a su [repositorio](https://github.com/xxlong0/Wonder3D) en Github y nos disponemos a reproducir el experimento.
Lo primero que hacemos es instalar desde cero Ubuntu 20.04.6. Esta tarea parecía sencilla en un principio, pero no conseguí instalarlo en el disco duro que tenía pensado dedicarle. Por increíble que parezca, esto es lo que llegué a conseguir: Ubuntu 20.04.6 sin interfaz gráfica, únicamente una terminal de comandos. 
![20240224_150045](https://github.com/RoboticsURJC/tfg-ciglesias/assets/60138852/444db049-ab96-4ee9-8e6b-ce6b0cff6266)

![20240224_150059](https://github.com/RoboticsURJC/tfg-ciglesias/assets/60138852/28994a48-0d82-4464-85e9-f3fc838450b5)


Llegué a comprar otro USB para grabar la imagen por si el caso fuera que estuviera dañado el que utilicé, pero ni de esta forma logré más que esto. Busqué en foros y la mejor solución que encontré fue (sorpresa) reinstalar el sistema operativo; y así hice, con resultados no mucho más prometedores. Una vez reinstalado se me bloqueaba al iniciar Ubuntu en una pantalla negra en la que hacía lo que a mi parecer era una comprobación del disco. A [este](https://askubuntu.com/questions/1481394/ubuntu-22-04-freezes-on-boot-after-installation) pobre desafortunado le ocurrió lo mismo, y las soluciones ofrecidas no me funcionaron.

Francamente el mundo de la informática en ocasiones es un misterio. ¿Cómo es posible que después de formatear el disco y reinstalarlo ocurra esto? Un motivo que se me ocurrió por el que pasaba es que el disco duro estuviera dañado, pero decidí no perder más tiempo con ello e intenté probar suerte instalando Ubuntu 22.04.4. No es la versión de Ubuntu con la que se llevó a cabo el paper, pero no veía más opciones.

Logré instalarlo. A día de hoy aún siguen las mencionadas comprobaciones de disco, clean, blocks... en la pantalla negra; sin embargo, inicia perfectamente. Una vez tenemos Ubuntu, el siguiente paso es seguir el Github del paper para poder poner en marcha el citado paper. Estos cuatro comandos:

conda create -n wonder3d

conda activate wonder3d

pip install -r requirements.txt

pip install git+https://github.com/NVlabs/tiny-cuda-nn/#subdirectory=bindings/torch

Los dos primeros para crear el entorno fueron como la seda. La historia está en los siguientes dos.
Un consejo: si quieres que esto llegue a funcionar en tu ordenador, no ejecutes el comando "pip install -r requirements" de golpe y porrazo. Esto hará que se instale la versión de CUDA 12.2, totalmente incompatible con la versión 11.7 de Pytorch. 

![4](https://github.com/RoboticsURJC/tfg-ciglesias/assets/60138852/55945ef2-fe0d-4d8d-bac1-308621db21e5)

Lo mejor es instalar los paquetes poco a poco, a mi parecer. En mi caso, tuve que desinstalar todos los drivers de Nvidia y CUDA 12.2 para poder instalar tinny-cuda, el último de los comandos. Posteriormente logré instalar la versión correcta de CUDA 11.7 (dejaré todos los problemas pasados para otro momento). También tuve que instalar la versión correcta del nvida-cuda-toolkit, tarea bastante más sencilla en comparación. 
Una vez resuelto todo lo anterior,logré ejecutar el script de prueba para la generación de, no de un mesh a partir de una imagen, sino imágenes desde distintas perspectivas y diferentes máscaras de un búho. El proceso llevó 2-3 minutos.

![Screenshot from 2024-02-25 13-45-08](https://github.com/RoboticsURJC/tfg-ciglesias/assets/60138852/fd894f3b-c587-4690-a1cf-782d88620384)

## Estimación de pose y reconstrucción

En el este [repositorio](https://github.com/ZhongqunZHANG/awesome-6d-object?tab=readme-ov-file) de Github encontramos implementaciones de papers muy interesantes para nuestro proyecto. ¡Actualizaremos en cuanto pongamos en práctica alguna de ellas!

## Rethinking Inductive Biases for Surface Normal Estimation
Este [artículo](https://raw.githubusercontent.com/baegwangbin/DSINE/main/paper.pdf) me ha gustado mucho. A partir de una imagen RGB es capaz de estimar las normales a las superficies que aparecen en la imagen. Además, con una velocidad impresionante (lo que más tarda es en cargar el modelo preentrenado). Las imágenes con las que lo hemos testado proceden de la webcam de mi portátil. Tras un calibrado rápido para obtener los parámetros intrínsecos de la cámara, estos son los resultados:

![8](https://github.com/RoboticsURJC/tfg-ciglesias/assets/60138852/77411817-c6d8-45b0-9d41-f2727cc83788)

![8](https://github.com/RoboticsURJC/tfg-ciglesias/assets/60138852/50265f75-be25-4ec1-8d03-7fa3488d7625)

![3](https://github.com/RoboticsURJC/tfg-ciglesias/assets/60138852/02dbc870-d408-4722-84d5-949ff7760291)

![3](https://github.com/RoboticsURJC/tfg-ciglesias/assets/60138852/66329e63-c3d7-4558-9a80-70a773a0f025)


![5](https://github.com/RoboticsURJC/tfg-ciglesias/assets/60138852/7ea67bed-bced-4428-9c03-1cf1844f9517)
![5](https://github.com/RoboticsURJC/tfg-ciglesias/assets/60138852/d38ae050-5f6c-4e88-9012-fd8c54a9f299)


![1](https://github.com/RoboticsURJC/tfg-ciglesias/assets/60138852/706af742-ceb0-4f1c-8aa3-ec7403d5aa35)

![1](https://github.com/RoboticsURJC/tfg-ciglesias/assets/60138852/5b965a41-3ce6-441a-8c79-e87576efddae)


## Distancia a píxel en imagen
Puesto que hemos conseguido reproducir con éxito el anterior paper para la estimación de normales en superficies, un buen punto para continuar sería calcular la distancia a un píxel en la imagen. El siguiente código permite el cálculo de distancia con gran precisión a un píxel seleccionado con el ratón en la imagen.

```
import pyrealsense2 as rs
import numpy as np
import math
import cv2

# Inicialización del pipeline de RealSense
pipeline = rs.pipeline()
config = rs.config()
config.enable_stream(rs.stream.depth, 1280, 720, rs.format.z16, 30)  # Configurar el stream de profundidad
config.enable_stream(rs.stream.color, 1280, 720, rs.format.bgr8, 30)  # Configurar el stream de color
pipeline.start(config)

# Objeto para alinear los fotogramas de color y profundidad
align_to = rs.stream.depth
align = rs.align(align_to)

# Función para manejar eventos de ratón
def select_pixel(event, x, y, flags, param):
    if event == cv2.EVENT_LBUTTONDOWN:
        # Obtener la distancia desde la cámara hasta el objeto en el píxel seleccionado
        depth = depth_frame.get_distance(x, y)  # Obtener el valor de profundidad del píxel
        dx ,dy, dz = rs.rs2_deproject_pixel_to_point(color_intrin, [x,y], depth)  # Convertir el píxel a coordenadas 3D
        distance = math.sqrt(((dx)**2) + ((dy)**2) + ((dz)**2))  # Calcular la distancia 3D
        print("Coordenadas del píxel seleccionado:", (x, y))
        print("Valor de profundidad del píxel seleccionado:", depth)
        print("Distancia desde la cámara hasta el píxel seleccionado:", distance)

try:
    while True:
        # Esperar hasta que haya un nuevo conjunto coherente de fotogramas disponibles en un dispositivo
        frames = pipeline.wait_for_frames()
        
        # Alinear el fotograma de color con el fotograma de profundidad
        aligned_frames = align.process(frames)
        depth_frame = aligned_frames.get_depth_frame()
        aligned_color_frame = aligned_frames.get_color_frame()

        if not depth_frame or not aligned_color_frame:
            continue

        color_intrin = aligned_color_frame.profile.as_video_stream_profile().intrinsics
        depth_image = np.asanyarray(depth_frame.get_data())
        color_image = np.asanyarray(aligned_color_frame.get_data())

        # Mostrar la imagen de color y esperar a que se seleccione un píxel con el ratón
        cv2.imshow("Color Image", color_image)
        cv2.setMouseCallback("Color Image", select_pixel)
        cv2.waitKey(1)

except Exception as e:
    print(e)
    pass

finally:
    pipeline.stop()

´´´










## FoundationPose: Unified 6D Pose Estimation and Tracking of Novel Objects

Este proyecto pertenece a NVIDIA LABS. Proponen la estimación de la pose de objetos desconocidos, aunque luego necesitan de alguna cosa para poder hacer el tracking del mismo. No me atrevería a decir desconocidos, pues la demo a la que yo he podido acceder precisa de un mesh del objeto a seguir.

Este es el resultado para el bote de mostaza:

[Vídeo](https://youtu.be/K0IYoTMi6uA)

Para el caso del taladro que también proponen en su github no hubo tanta suerte. La gráfica se quedó sin memoria. La verdad es que está muy interesante, pero algo que consume tantísima gpu no cuadra en mis planes. Probaré a ver si esto podría funcionar con un solo frame y no con un vídeo entero, pues la intención que tengo no es de coger objetos en movimiento. Quizá más adelante...

![Screenshot from 2024-04-23 22-10-10](https://github.com/RoboticsURJC/tfg-ciglesias/assets/60138852/523fb451-e395-41f9-8a97-cc505d4a22bc)
