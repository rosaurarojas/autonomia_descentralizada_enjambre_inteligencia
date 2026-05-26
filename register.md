**Reporte de Registro de Investigación**

* **Title**: Arquitecturas de Autonomía Descentralizada en Sistemas de Inteligencia de Enjambre: Robustez, Escalabilidad y Consenso en Redes Dinámicas Heterogéneas

* **Description**: El trabajo propone una arquitectura híbrida por capas para sistemas de inteligencia de enjambre multi-agente con autonomía descentralizada. Se abordan algoritmos de consenso resiliente en grafos dinámicos heterogéneos, integrando control basado en teoría de grafos, mecanismos de auto-organización y gestión de heterogeneidad. Mediante simulaciones a gran escala se evalúa la robustez ante fallos (hasta 35%), escalabilidad (hasta 500 agentes) y eficiencia en comunicación, superando baselines centralizados y descentralizados existentes en métricas clave de convergencia, consumo energético y éxito misional.

* **General Objective**: Desarrollar y validar una arquitectura de autonomía descentralizada para sistemas de inteligencia de enjambre que garantice robustez, escalabilidad y consenso eficiente en entornos dinámicos y heterogéneos.

* **Specific Objectives**: 
  - Revisar el estado del arte en algoritmos de consenso multi-agente y control basado en grafos.
  - Diseñar una estructura por capas con mecanismos de consenso resiliente y auto-organización.
  - Implementar y simular la arquitectura propuesta en escenarios con fallos, movilidad y heterogeneidad.
  - Evaluar comparativamente robustez, escalabilidad y rendimiento frente a enfoques baselines.
  - Analizar limitaciones e identificar líneas de investigación futuras para implementación en hardware real.

* **Justification**: Los sistemas de enjambre descentralizados son fundamentales para aplicaciones críticas como búsqueda y rescate, monitoreo ambiental, inspección de infraestructuras y operaciones en entornos hostiles donde la conectividad centralizada es inviable. Técnicamente, abordan limitaciones actuales de robustez y escalabilidad en redes dinámicas. Socialmente, potencian capacidades autónomas colectivas que mejoran la eficiencia operativa, reducen riesgos humanos y habilitan soluciones sostenibles en escenarios de gran escala con recursos limitados.

* **Methodology**: Enfoque mixto teórico-práctico basado en teoría de grafos dinámicos, protocolos de consenso distribuido y control multi-agente. Se desarrolla una arquitectura por capas (misión, coordinación y reactiva) con integración de técnicas de fusión resiliente de información. La validación se realiza mediante simulaciones a gran escala en entornos con perturbaciones, comparando contra baselines existentes mediante métricas cuantitativas de convergencia, robustez y eficiencia energética.

* **Scope**: Desarrollo y validación en simulación de arquitectura descentralizada para enjambres de hasta 500 agentes heterogéneos (UAV y robots terrestres) en entornos dinámicos. (87 caracteres)

* **Activities**: 
  1. Revisión exhaustiva del estado del arte y análisis de limitaciones.
  2. Diseño de la arquitectura propuesta (estructura por capas y mecanismos de consenso).
  3. Implementación y ejecución de simulaciones experimentales.
  4. Análisis cuantitativo de resultados y comparación con baselines.
  5. Discusión de implicaciones, limitaciones y recomendaciones para trabajos futuros.

* **Resources**: Software de simulación (MATLAB/Simulink o ROS/Gazebo), herramientas de modelado de grafos dinámicos, plataformas de cómputo de alto rendimiento para simulaciones a gran escala, y referencias bibliográficas especializadas en control distribuido y swarm intelligence.

* **Limitations**: Los resultados se basan principalmente en simulaciones; la validación en hardware real a gran escala presenta desafíos logísticos y de costo. Sensibilidad a modelos de ruido e interferencias no completamente capturados en simulación. Dependencia de suposiciones sobre ancho de banda y dinámica de agentes que pueden variar en entornos operativos reales.