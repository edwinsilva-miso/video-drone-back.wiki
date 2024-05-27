# Entrega 1

[Demo Entrega 1 - Sistema Conversión Cloud - Entorno Tradicional](https://youtu.be/jSiHPDcqubw)

[Plan de Pruebas de Capacidad.pdf](https://github.com/edwinsilva-miso/video-drone-back/files/14973651/Plan.de.Pruebas.de.Capacidad.pdf)

# Entrega 3

En la presente entrega se trabajaron los conceptos de escalabilidad en la nube, herramientas usadas en una nube pública y balanceadores de carga.

## Modelo de componentes

![video_drone_diagrams-components-model](https://github.com/edwinsilva-miso/video-drone-back/assets/142602650/68692d97-3097-4f97-bc26-6dda9dc9223e)

## Modelo de despliegue cloud

![video_drone_diagrams-deploy-model drawio](https://github.com/edwinsilva-miso/video-drone-back/assets/142602650/da56ced2-bd34-4a65-be1d-8994df3dd8a2)

_Más detalles que soportan las decisiones de arquitectura de los modelos presentes, en los anexos del documento de arquitectura_

## Anexos

Release de los artefactos con los ajustes realizados [RELEASE_1.0.3](https://github.com/edwinsilva-miso/video-drone-back/releases/tag/RELEASE_1.0.3)

[Demo Entrega 3 - Sistema de Conversión Cloud - Escalabilidad en la Capa Web](https://youtu.be/GbDWoLyJ0JU)

[E3-Análisis de capacidad.pdf](https://github.com/edwinsilva-miso/video-drone-back/files/15216036/E3-Analisis.de.capacidad.pdf)

[E3-G17-Arquitectura de la aplicación.pdf](https://github.com/edwinsilva-miso/video-drone-back/files/15215610/E3-G17-Arquitectura.de.la.aplicacion.pdf)

# Entrega 4

En esta entrega se migra de RabbitMQ a GCP pub/sub y un modelo de publicador/subscriptor. Adicionalmente, se considera implementar autoscaling en la capa worker.

## Modelo de componentes

![video_drone_diagrams-components-model-v2 drawio](https://github.com/edwinsilva-miso/video-drone-back/assets/142602650/40d71085-8636-4110-813b-748ad54ebbf8)

## Modelo de despliegue cloud

![video_drone_diagrams-deploy-model-v2 drawio](https://github.com/edwinsilva-miso/video-drone-back/assets/142602650/adbb42cb-416d-497f-9f39-61ada21b7e38)

_Más detalles que soportan las decisiones de arquitectura de los modelos presentes, en los anexos del documento de arquitectura_

## Anexos

Release de los artefactos con los ajustes realizados [RELEASE_1.0.4](https://github.com/edwinsilva-miso/video-drone-back/releases/tag/RELEASE_1.0.4)

[Demo Entrega 4 - Sistema de Conversión Cloud - Escalabilidad en el Backend](https://youtu.be/yRaGjijHQNU)

[E4-G17-Arquitectura de la aplicación.pdf](https://github.com/edwinsilva-miso/video-drone-back/files/15288781/E4-G17-Arquitectura.de.la.aplicacion.pdf)

[E4-Análisis de capacidad.pdf](https://github.com/edwinsilva-miso/video-drone-back/files/15289654/E4-Analisis.de.capacidad.pdf)

# Entrega 5

En esta entrega se realiza el despliegue de las funcionalidades de la capa web (msvc-drone-back) y worker (msvc-drone-worker) a un entorno serverless, mediante el uso de Cloud Functions.

## Modelo de componentes

![video_drone_diagrams-components-model-v2 drawio](https://github.com/edwinsilva-miso/video-drone-back/assets/142602650/40d71085-8636-4110-813b-748ad54ebbf8)

## Modelo de despliegue cloud

Para esta entrega, se realiza el rediseño de la solución desacoplando las funcionalidades en varias funciones que son desplegadas en Cloud Run y Cloud Functions, tal como lo muestra la figura:

![video_drone_diagrams-deploy-model-v3 drawio](https://github.com/edwinsilva-miso/video-drone-back/assets/142602650/df0c47fc-774e-42fa-8949-631293ab5632)

El código fuente de la solución se encuentra en este repositorio que extiende de esta solución: [serverless-e5-misw-4204](https://github.com/MaAvilaT/serverless-e5-misw-4204)

_Más detalles que soportan las decisiones de arquitectura de los modelos presentes, en los anexos del documento de arquitectura_

## Anexos

Release de los artefactos con los ajustes realizados [RELEASE_1.0.5](https://github.com/MaAvilaT/serverless-e5-misw-4204/tree/RELEASE_1.0.5)

[Demo Entrega 5 - Sistema de Conversión Cloud - Despliegue PaaS](https://www.youtube.com/watch?v=ZQ3aBlJ5yrQ)

[E5-G17-Arquitectura de la aplicación.pdf](https://github.com/edwinsilva-miso/video-drone-back/files/15450288/E5-G17-Arquitectura.de.la.aplicacion.pdf)

[E5-Análisis de capacidad.pdf](https://github.com/edwinsilva-miso/video-drone-back/files/15450291/E5-Analisis.de.capacidad.pdf)











