# 🤖 Proyecto ORION – Robot de bajo costo para interacción humano-robot en ROS 2

Bienvenido a la wiki del proyecto **ORION**: un robot económico, modular y extensible diseñado para aplicaciones de **Interacción Humano-Robot (HRI)** sobre el ecosistema **ROS 2 Jazzy**.
ORION combina múltiples tecnologías como ROS 2, **GZ Sim**, **µ-ROS**, **visión por computador (CV)** e **inteligencia artificial (IA)**, ofreciendo una plataforma robusta y educativa para universidades, centros de investigación y entusiastas de la robótica.

---

## 🗂️ Sobre esta wiki

Esta wiki está pensada para guiarte a través de la **construcción**, **versionado**, **despliegue**, y **personalización** de ORION.
Aquí encontrarás información técnica, guías paso a paso, simulaciones, hardware abierto y documentación detallada de cada componente del robot.

> Ya sea que quieras simular, montar el robot o expandirlo con tus propios módulos, este es el lugar para comenzar.

---

## 🧠 [orion_common](https://github.com/Tesis-ORION/orion_common/tree/control_dev) – Funcionalidades mínimas del sistema

Este repositorio incluye los paquetes esenciales que permiten que ORION funcione tanto en simulación como en hardware real.


| 📦 Paquete               | Descripción                                                                                                    |
| ------------------------ | -------------------------------------------------------------------------------------------------------------- |
| [orion](https://github.com/Tesis-ORION/orion_common/tree/control_dev/orion)             | Meta-paquete que agrupa los paquetes base para facilitar compilación y despliegue.                             |
| [orion_base](https://github.com/Tesis-ORION/orion_common/tree/control_dev/orion_base)       | Nodo principal del robot base: incluye la lógica de odometría, control diferencial y publicación de `tf`.      |
| [orion_bringup](https://github.com/Tesis-ORION/orion_common/tree/control_dev/orion_bringup)     | Scripts y launch files para arrancar el robot en simulación o en hardware físico con un solo comando.          |
| [orion_control](https://github.com/Tesis-ORION/orion_common/tree/control_dev/orion_control)     | Integración con [ros2_control](https://control.ros.org/) y drivers personalizados para motores y actuadores. |
| [orion_description](https://github.com/Tesis-ORION/orion_common/tree/control_dev/orion_description) | Modelos URDF/XACRO del robot, sensores, frames, mallas y definiciones de `robot_state_publisher`.              |
| [orion_docker](https://chatgpt.com/c/682ba4fb-3438-8012-8661-1d6711567554#)      | Archivos y scripts para construir contenedores Docker listos para correr la plataforma con ayuda de DevContainers.             |
| [orion_utils_py](https://github.com/Tesis-ORION/orion_common/tree/control_dev/orion_utils_py)    | Herramientas auxiliares en Python: manejo de configuraciones, visualización y cálculos útiles.                 |

> ⚙️ Este repositorio es el corazón funcional de ORION. Si estás comenzando, te recomendamos clonarlo primero y explorar cada uno de sus paquetes.

---

## 🧰 Otras herramientas del proyecto

Además del núcleo funcional, ORION integra herramientas adicionales que extienden sus capacidades hacia la HRI, el mapeo, la navegación, y la comunicación multimodal.

| 📦 Repositorio             | Descripción                                                                                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [emotion_detector](https://github.com/Tesis-ORION/emotion_detector)    | Módulo de detección de emociones en tiempo real usando visión por computadora y CNNs. Permite al robot adaptar su comportamiento según la emoción percibida. |
| [orion_chat](https://github.com/Tesis-ORION/orion_chat)          | Integración de STT (speech-to-text), TTS (text-to-speech) y modelos de IA para permitir conversaciones naturales con el usuario.                             |
| [orion_tools](https://github.com/Tesis-ORION/orion_tools/tree/dev)         | Conjunto de herramientas y configuraciones para navegación (`nav2`), SLAM (`slam_toolbox`, `cartographer`) y teleoperación por teclado o joystick.           |
| [orion_web_interface](https://github.com/Tesis-ORION/orion_web_interface) | Interfaz web para monitoreo, visualización y control remoto del robot vía WebSockets.                                                           |
| [audio_messages](https://github.com/Tesis-ORION/audio_messages)     | Tipos de mensajes personalizados para transmitir texto y audio dentro del sistema ROS 2.                                                                     |
| [depth_ydlidar_os30a](https://github.com/Tesis-ORION/Depth_ydlidar_os30a) | Driver y configuración para el LIDAR OS30A, con soporte para generación de nube de puntos y mapeo 2D.                                                        |
| [depth_maixsense](https://github.com/Tesis-ORION/depth_maixsense_a010)     | Nodo para la cámara MaixSense A010, compatible con ROS 2 para capturar profundidad y video RGB.                                                              |
| [depth_orbbec_astra](https://github.com/Tesis-ORION/depth_orbbec_astra)  | Driver para la cámara Astra S de Orbbec, compatible con ROS 2 Jazzy e ideal para visión en HRI.                                                                    |

> 🚀 Estos módulos pueden utilizarse de forma independiente o integrada con [orion_common](https://github.com/Tesis-ORION/orion_common/tree/control_dev) para dotar a ORION de capacidades avanzadas de percepción y comunicación.

---

## 🧭 ¿Por dónde empezar?

1. 👉 Revisa la sección [orion_common](https://github.com/Tesis-ORION/orion_common/tree/control_dev) para conocer los fundamentos.
2. 👉 Consulta el hardware en la [wiki de montaje](https://github.com/Tesis-ORION/orion_common/wiki/Building-your-own-ORION-robot) para ensamblar tu ORION.
3. 👉 Usa [orion_bringup](https://github.com/Tesis-ORION/orion_common/tree/control_dev/orion_bringup) para lanzar la simulación o ejecución en físico.
4. 👉 Explora los paquetes adicionales según tus intereses (SLAM, voz, emociones...).

---
