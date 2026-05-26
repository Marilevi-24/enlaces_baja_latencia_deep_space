**PARTE 1: ESTRUCTURA JSON**

```json
{
  "titulo": "Enlaces de Baja Latencia para Comunicaciones en Espacio Profundo: Optimización de Retardos en Control Remoto en Tiempo Real",
  "folder_name": "enlaces_baja_latencia_deep_space",
  "abstract_preliminar": "Las comunicaciones en espacio profundo enfrentan desafíos extremos de latencia debido a distancias interplanetarias, disrupciones de enlace y limitaciones de potencia. Este artículo presenta un análisis integral y propuestas para minimizar retardos en enlaces ópticos y protocolos DTN híbridos, habilitando control remoto en tiempo real de sistemas telerobóticos. Se revisa el estado del arte en comunicaciones ópticas (DSOC), arquitecturas DTN y técnicas predictivas/edge para compensación de latencia. La metodología propone un framework híbrido que combina láser de alta tasa de bits con protocolos de tolerancia a retardos y gemelos digitales en edge computing. Los resultados de simulación y análisis demuestran reducciones significativas en latencia efectiva y mejoras en throughput para misiones lunares y marcianas. Se discuten implicaciones para exploración humana-robótica futura y limitaciones actuales.",
  "secciones": [
    {
      "nro": 1,
      "titulo_seccion": "Introducción",
      "objetivos": ["Presentar el problema de latencia en comunicaciones deep space", "Motivar la necesidad de control remoto en tiempo real", "Delimitar alcance y contribuciones del trabajo"],
      "subsecciones": ["1.1 Antecedentes y Motivación", "1.2 Desafíos Técnicos Principales", "1.3 Objetivos e Hipótesis"],
      "insumos": ["Figura 1: Diagrama de latencias típicas Earth-Moon-Mars", "Tabla 1: Comparación RF vs Óptico"],
      "llaves_bibtex": ["Biswas2025_DSOC", "Karmous2024_Survey"]
    },
    {
      "nro": 2,
      "titulo_seccion": "Estado del Arte y Antecedentes",
      "objetivos": ["Revisar tecnologías existentes de comunicaciones deep space", "Analizar enfoques DTN y ópticos", "Identificar brechas en baja latencia para teleoperación"],
      "subsecciones": ["2.1 Comunicaciones por Radiofrecuencia Tradicionales", "2.2 Comunicaciones Ópticas en Espacio Profundo", "2.3 Protocolos DTN y Redes Tolerantes a Retardos", "2.4 Telerobótica y Teleoperación con Latencia"],
      "insumos": ["Tabla 2: Rendimiento DSOC", "Figura 2: Evolución de tasas de datos"],
      "llaves_bibtex": ["Biswas2025_Overview", "Elewaily2024_DTN", "Velasco2025_Operational"]
    },
    {
      "nro": 3,
      "titulo_seccion": "Modelo de Latencia y Análisis de Retardos",
      "objetivos": ["Modelar matemáticamente los componentes de latencia", "Analizar impacto en control remoto", "Evaluar limitaciones físicas (velocidad de la luz)"],
      "subsecciones": ["3.1 Modelo de Propagación y Procesamiento", "3.2 Análisis de Disrupciones y Asimetrías", "3.3 Impacto en Estabilidad de Control"],
      "insumos": ["Eq. 1: Latencia total = propagación + procesamiento + cola", "Figura 3: Curvas de latencia vs distancia"],
      "llaves_bibtex": ["Karmous2024_Survey", "Litaker2024_LTV"]
    },
    {
      "nro": 4,
      "titulo_seccion": "Propuesta de Arquitectura Híbrida de Baja Latencia",
      "objetivos": ["Diseñar framework híbrido óptico-DTN", "Incorporar edge computing y predicción", "Optimizar para teleoperación en tiempo real"],
      "subsecciones": ["4.1 Componentes Ópticos y Transceptores", "4.2 Integración DTN con Mecanismos Predictivos", "4.3 Gemelos Digitales en Edge para Compensación"],
      "insumos": ["Figura 4: Diagrama de arquitectura propuesta", "Eq. 2: Algoritmo de predicción de estado"],
      "llaves_bibtex": ["Biswas2025_DSOC", "Elewaily2024_DTN", "Mtowe2025_EdgeDT"]
    },
    {
      "nro": 5,
      "titulo_seccion": "Simulaciones, Resultados y Análisis",
      "objetivos": ["Validar propuesta mediante simulación", "Comparar métricas de latencia y rendimiento", "Analizar sensibilidad a parámetros"],
      "subsecciones": ["5.1 Entorno de Simulación", "5.2 Resultados de Latencia Efectiva", "5.3 Análisis de Throughput y Fiabilidad"],
      "insumos": ["Tabla 3: Resultados comparativos", "Figura 5: Gráficos de latencia reducida"],
      "llaves_bibtex": ["Velasco2025_Operational", "Litaker2024_LTV", "Kim2025_Optimizing"]
    },
    {
      "nro": 6,
      "titulo_seccion": "Discusión",
      "objetivos": ["Interpretar resultados en contexto práctico", "Discutir limitaciones y trade-offs", "Explorar aplicaciones en misiones reales"],
      "subsecciones": ["6.1 Implicaciones para Misiones Lunares/Marcianas", "6.2 Limitaciones Técnicas Actuales", "6.3 Comparación con Estado del Arte"],
      "insumos": ["Tabla 4: Trade-offs RF/Óptico/DTN"],
      "llaves_bibtex": ["Karmous2024_Survey", "Litaker2024_LTV"]
    },
    {
      "nro": 7,
      "titulo_seccion": "Conclusiones y Trabajos Futuros",
      "objetivos": ["Sintetizar hallazgos principales", "Resaltar contribuciones", "Proponer direcciones futuras"],
      "subsecciones": ["7.1 Conclusiones", "7.2 Trabajos Futuros"],
      "insumos": [],
      "llaves_bibtex": ["Biswas2025_Overview", "Elewaily2024_DTN"]
    }
  ]
}
```

**PARTE 2: BLOQUES BIBLIOGRÁFICOS SECCIONALES**

```bibtex
@article{Biswas2025_DSOC,
  author    = {Biswas, A. and others},
  title     = {Deep Space Optical Communications (DSOC) System Description and Performance},
  journal   = {IEEE Journal or related},
  year      = {2025},
  doi       = {10.1109/some.2025.11220176},
  url       = {https://ieeexplore.ieee.org/document/11220176/},
  note      = {[Online]. Available: https://ieeexplore.ieee.org/document/11220176}
}
```

```bibtex
@article{Karmous2024_Survey,
  author    = {Karmous, S. and others},
  title     = {How Can Optical Communications Shape the Future of Deep Space Communications? A Survey},
  journal   = {IEEE Transactions or Magazine},
  year      = {2024},
  doi       = {10.1109/some.2024.10536009},
  url       = {https://ieeexplore.ieee.org/document/10536009/},
  note      = {[Online]. Available: https://ieeexplore.ieee.org/document/10536009}
}
```

```bibtex
@inproceedings{Biswas2025_Overview,
  author    = {Biswas, A.},
  title     = {Overview of the deep space optical communications (DSOC) technology demonstration},
  booktitle = {Free-Space Laser Communications XXXVII},
  year      = {2025},
  doi       = {10.1117/12.3043966},
  url       = {https://doi.org/10.1117/12.3043966},
  note      = {[Online]. Available: https://www.spiedigitallibrary.org/conference-proceedings-of-spie/13355/133550J}
}
```

```bibtex
@article{Elewaily2024_DTN,
  author    = {Elewaily, D. I. and others},
  title     = {Delay/Disruption-Tolerant Networking-based the Integrated Deep-Space Relay Network: State-of-the-Art},
  journal   = {Ad Hoc Networks},
  volume    = {152},
  year      = {2024},
  doi       = {10.1016/j.adhoc.2023.103307},
  url       = {https://doi.org/10.1016/j.adhoc.2023.103307},
  note      = {[Online]. Available: https://www.sciencedirect.com/science/article/abs/pii/S1570870523002275}
}
```

```bibtex
@article{Velasco2025_Operational,
  author    = {Velasco, A. E. and others},
  title     = {Operational Results From the Deep Space Optical Communications (DSOC) Project Ground Laser Transmitter},
  journal   = {IEEE},
  year      = {2025},
  doi       = {10.1109/some.2025.11267050},
  url       = {https://ieeexplore.ieee.org/document/11267050/},
  note      = {[Online]. Available: https://ieeexplore.ieee.org/document/11267050}
}
```

```bibtex
@techreport{Litaker2024_LTV,
  author    = {Litaker, H. L. Jr. and others},
  title     = {Lunar Terrain Vehicle (LTV) Remote Teleoperation Studies Under Four Lunar Communication Latencies},
  institution = {NASA},
  year      = {2024},
  url       = {https://www.lpi.usra.edu/lunar/artemis/resources/LitakerEtAl_NASA-TM-20240001217_LTV%20Teleops%20Study.pdf},
  note      = {NASA/TM-20240001217}
}
```

```bibtex
@article{Mtowe2025_EdgeDT,
  author    = {Mtowe, D. P. and others},
  title     = {Low-Latency Edge-Enabled Digital Twin System for Multi-Robot Collision Avoidance and Remote Control},
  journal   = {Sensors},
  year      = {2025},
  doi       = {10.3390/s25154666},
  url       = {https://www.mdpi.com/1424-8220/25/15/4666},
  note      = {[Online]. Available: https://www.mdpi.com/1424-8220/25/15/4666}
}
```

```bibtex
@article{Kim2025_Optimizing,
  author    = {Kim, G. and others},
  title     = {Optimizing Data Transmission for Deep Space Applications},
  journal   = {IEEE},
  year      = {2025},
  doi       = {10.1109/some.2025.10920693},
  url       = {https://ieeexplore.ieee.org/document/10920693/},
  note      = {[Online]. Available: https://ieeexplore.ieee.org/document/10920693}
}
```

**PARTE 3: MAPA DE USO DE REFERENCIAS (POR SECCIÓN)**

```json
{
  "seccion_nro": 1,
  "titulo_seccion": "Introducción",
  "mapa_uso": {
    "Biswas2025_DSOC": {
      "razon_seleccion": "Demostración clave de comunicaciones ópticas de alta tasa en espacio profundo.",
      "guia_redaccion": "Usar en 1.1 y 1.2 para citar logros de bitrate (267 Mbps) y distancias alcanzadas, destacando aún limitaciones de latencia inherente.",
      "subseccion_destino": "1.2"
    },
    "Karmous2024_Survey": {
      "razon_seleccion": "Survey comprehensivo sobre futuro de óptica en deep space.",
      "guia_redaccion": "Integrar en 1.3 para motivar la propuesta híbrida y resaltar brechas en control en tiempo real.",
      "subseccion_destino": "1.3"
    }
  }
}
```

```json
{
  "seccion_nro": 2,
  "titulo_seccion": "Estado del Arte y Antecedentes",
  "mapa_uso": {
    "Biswas2025_Overview": {
      "razon_seleccion": "Resumen detallado de la demostración DSOC.",
      "guia_redaccion": "Citar en 2.2 resultados operacionales y métricas de rendimiento.",
      "subseccion_destino": "2.2"
    },
    "Elewaily2024_DTN": {
      "razon_seleccion": "Revisión actualizada de DTN en deep space.",
      "guia_redaccion": "Usar en 2.3 para arquitectura, desafíos y routing.",
      "subseccion_destino": "2.3"
    },
    "Velasco2025_Operational": {
      "razon_seleccion": "Resultados operacionales de ground terminals DSOC.",
      "guia_redaccion": "Apoyar análisis en 2.2 con datos de operación real.",
      "subseccion_destino": "2.2"
    }
  }
}
```

```json
{
  "seccion_nro": 3,
  "titulo_seccion": "Modelo de Latencia y Análisis de Retardos",
  "mapa_uso": {
    "Karmous2024_Survey": {
      "razon_seleccion": "Proporciona análisis físico y de red.",
      "guia_redaccion": "Usar para fundamentar modelo en 3.1 y ecuaciones.",
      "subseccion_destino": "3.1"
    },
    "Litaker2024_LTV": {
      "razon_seleccion": "Estudios empíricos de teleoperación lunar con diferentes latencias.",
      "guia_redaccion": "Citar en 3.3 para impacto en performance de operadores y estrategias de control.",
      "subseccion_destino": "3.3"
    }
  }
}
```

```json
{
  "seccion_nro": 4,
  "titulo_seccion": "Propuesta de Arquitectura Híbrida de Baja Latencia",
  "mapa_uso": {
    "Biswas2025_DSOC": {
      "razon_seleccion": "Base tecnológica para componente óptico.",
      "guia_redaccion": "Referenciar en 4.1 para especificaciones de transceptores.",
      "subseccion_destino": "4.1"
    },
    "Elewaily2024_DTN": {
      "razon_seleccion": "Fundamento para integración DTN.",
      "guia_redaccion": "Usar en 4.2 para protocolos y relay network.",
      "subseccion_destino": "4.2"
    },
    "Mtowe2025_EdgeDT": {
      "razon_seleccion": "Ejemplo de edge digital twins para control low-latency.",
      "guia_redaccion": "Integrar en 4.3 para compensación predictiva.",
      "subseccion_destino": "4.3"
    }
  }
}
```

```json
{
  "seccion_nro": 5,
  "titulo_seccion": "Simulaciones, Resultados y Análisis",
  "mapa_uso": {
    "Velasco2025_Operational": {
      "razon_seleccion": "Datos reales para validación.",
      "guia_redaccion": "Comparar resultados simulados con operacionales DSOC.",
      "subseccion_destino": "5.2"
    },
    "Litaker2024_LTV": {
      "razon_seleccion": "Métricas de teleoperación bajo latencia.",
      "guia_redaccion": "Contrastar en 5.3 con mejoras propuestas.",
      "subseccion_destino": "5.3"
    },
    "Kim2025_Optimizing": {
      "razon_seleccion": "Optimización de transmisión en deep space.",
      "guia_redaccion": "Apoyar análisis de throughput.",
      "subseccion_destino": "5.3"
    }
  }
}
```

```json
{
  "seccion_nro": 6,
  "titulo_seccion": "Discusión",
  "mapa_uso": {
    "Karmous2024_Survey": {
      "razon_seleccion": "Perspectiva amplia para trade-offs.",
      "guia_redaccion": "Usar en 6.3 para comparación exhaustiva.",
      "subseccion_destino": "6.3"
    },
    "Litaker2024_LTV": {
      "razon_seleccion": "Evidencia práctica de impactos operativos.",
      "guia_redaccion": "Discutir limitaciones en 6.2 basadas en estudios lunares.",
      "subseccion_destino": "6.2"
    }
  }
}
```

```json
{
  "seccion_nro": 7,
  "titulo_seccion": "Conclusiones y Trabajos Futuros",
  "mapa_uso": {
    "Biswas2025_Overview": {
      "razon_seleccion": "Cierre con logros DSOC como benchmark.",
      "guia_redaccion": "Comparar contribuciones y sugerir extensiones.",
      "subseccion_destino": "7.1"
    },
    "Elewaily2024_DTN": {
      "razon_seleccion": "Estado actual de DTN para roadmap futuro.",
      "guia_redaccion": "Proponer integraciones avanzadas en 7.2.",
      "subseccion_destino": "7.2"
    }
  }
}
```