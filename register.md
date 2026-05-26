**Reporte de Registro de Investigación**

**Title**: Enlaces de Baja Latencia para Comunicaciones en Espacio Profundo: Optimización de Retardos en Control Remoto en Tiempo Real

**Description**: El proyecto aborda el desafío crítico de la latencia en comunicaciones de espacio profundo causada por la distancia interplanetaria y limitaciones físicas. Propone un framework híbrido que integra enlaces ópticos de alta capacidad (inspirados en DSOC), protocolos DTN mejorados y gemelos digitales en edge computing para minimizar la latencia efectiva y habilitar control remoto en tiempo real de sistemas telerobóticos en misiones lunares y marcianas. Se incluye modelado matemático de retardos, simulación avanzada y análisis de resultados que demuestran reducciones significativas en latencia percibida manteniendo alto throughput.

**General Objective**: Desarrollar y validar una arquitectura híbrida de comunicaciones de baja latencia efectiva para habilitar el control remoto en tiempo real de vehículos y sistemas robóticos en espacio profundo.

**Specific Objectives**: 
- Modelar matemáticamente los componentes de latencia en enlaces deep space y analizar su impacto en la estabilidad de control remoto.
- Diseñar un framework híbrido que combine enlaces ópticos, protocolos DTN y gemelos digitales en edge computing.
- Implementar y ejecutar simulaciones de alto detalle para validar la reducción de latencia efectiva en escenarios lunares y marcianos.
- Evaluar trade-offs técnicos y comparar el rendimiento de la propuesta con tecnologías RF tradicionales y ópticas puras.
- Identificar implicaciones prácticas y limitaciones para su aplicación en futuras misiones de exploración espacial.

**Justification**: Las comunicaciones actuales en espacio profundo imponen retardos de minutos que limitan severamente las operaciones telerobóticas y futuras misiones tripuladas. La capacidad de ejercer control remoto ágil es esencial para la exploración sostenible de la Luna y Marte, la respuesta a eventos imprevistos y la seguridad de astronautas. Esta investigación aporta una solución técnica viable que aprovecha avances recientes en óptica láser y edge computing, contribuyendo al avance de la exploración espacial humana-robótica y fortaleciendo la posición tecnológica en un área estratégica de alto impacto científico y geopolítico.

**Methodology**: Se emplea una metodología mixta de investigación teórico-práctica. Se realiza una revisión sistemática del estado del arte, seguida del desarrollo de un modelo analítico de latencia (propagación + procesamiento + cola). La propuesta de arquitectura se valida mediante simulaciones de Monte Carlo en plataforma híbrida (NS-3 extendido con módulos DTN y gemelos digitales). Se efectúan análisis comparativos de métricas clave (latencia efectiva, throughput y fiabilidad) y se discuten trade-offs mediante tablas y gráficos técnicos.

**Scope**: Análisis, modelado y validación por simulación de una arquitectura híbrida óptico-DTN con gemelos digitales para misiones lunares y marcianas (no incluye implementación en hardware de vuelo).

**Activities**: 
1. Revisión bibliográfica y modelado de latencia.
2. Diseño detallado de la arquitectura híbrida.
3. Implementación y ejecución de simulaciones.
4. Análisis de resultados y comparación con estado del arte.
5. Redacción de discusión, conclusiones y recomendaciones.

**Resources**: Plataforma de simulación NS-3, módulos DTN, frameworks de gemelos digitales, herramientas de análisis numérico (MATLAB/Python), bibliografía especializada en DSOC y DTN, y capacidad computacional para corridas Monte Carlo.

**Limitations**: Los resultados se basan en simulaciones y requieren validación en entornos de prueba análogos y posteriores pruebas en órbita; dependencia de la precisión de los gemelos digitales; sensibilidad a condiciones ambientales reales (polvo marciano, disrupciones atmosféricas) y limitaciones actuales de procesamiento rad-hard en edge computing.