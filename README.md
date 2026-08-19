🧠 imagenes_ia — Plugin de Geometría Bidireccional para Agentes de IA
=====================================================================

Versión: 1.0 (Prototipo funcional)
Arquitectura: Hexagonal modular con bus de eventos
Licencia: AGPL-3.0

----------------------------------------
📐 Filosofía: Geometría + Acotaciones = Comprensión Visual
----------------------------------------

imagenes_ia es un plugin independiente que permite a un agente de inteligencia artificial analizar imágenes (extrayendo líneas, colores, regiones de texto y formas geométricas) y generar imágenes a partir de comandos geométricos expresados en JSON. Todo ello basado en un enfoque de geometría y acotaciones, eliminando la necesidad de redes neuronales de visión para tareas básicas de comprensión y síntesis visual.

Este plugin está diseñado para ser integrado en sistemas como DeepSeek Harness, DevSuite Fusion o cualquier otro entorno de agentes modulares, pero también puede usarse de forma independiente en aplicaciones web.

En lugar de depender de modelos de IA "caja negra" para interpretar o dibujar imágenes, imagenes_ia aplica principios geométricos clásicos:

- Análisis: Convierte píxeles en una descripción estructurada (JSON) de líneas, rectángulos, círculos, colores dominantes y regiones de texto (detección simulada de zonas de alta varianza). Utiliza detección de bordes con Sobel y Transformada de Hough, segmentación por componentes conectados y cuantificación de color con K-means++.
- Generación: Recibe un JSON con comandos geométricos (rectángulo, círculo, línea, texto) y los renderiza en un canvas, añadiendo automáticamente acotaciones (distancias y dimensiones) para que el agente pueda entender las relaciones espaciales.

Este enfoque reduce drásticamente los sesgos, los costes computacionales y las alucinaciones, ya que la representación visual se convierte en un problema matemático determinista.

----------------------------------------
🚀 Características principales
----------------------------------------

- Bidireccional: un solo plugin que hace análisis (imagen → JSON) y síntesis (JSON → imagen).
- Independiente: no requiere librerías externas; solo usa la API Canvas del navegador.
- Acotaciones automáticas: añade distancias y dimensiones a los elementos dibujados, similar a un software CAD.
- Arquitectura hexagonal: separación clara entre dominio, aplicación e infraestructura, con comunicación por eventos.
- Preparado para extender: puedes añadir nuevas primitivas geométricas o mejorar la detección de formas sin tocar la lógica central.
- Bus de eventos: la UI y los casos de uso se comunican mediante eventos, facilitando la integración con agentes externos.
- Licencia AGPL-3.0: garantiza que las mejoras y derivados permanezcan abiertos.

----------------------------------------
🧩 Cómo funciona
----------------------------------------

El plugin expone una API basada en puertos (interfaces) y casos de uso. Para un uso rápido, se instancia el contenedor de dependencias y se invocan los casos de uso.

// Análisis: imagen → JSON
const analyzeUseCase = new AnalyzeImageUseCase(analyzer, eventBus);
const result = analyzeUseCase.execute(imageData, opciones);

// Generación: JSON → imagen
const renderUseCase = new RenderCommandsUseCase(renderer, eventBus);
renderUseCase.execute(comandos, { addDimensions: true });

El flujo completo de análisis → reconstrucción → renderizado se realiza con el caso de uso ConvertAndRenderUseCase, que convierte el resultado del análisis en comandos y los dibuja.

JSON de comandos para generación
--------------------------------
{
  "commands": [
    { "type": "rect", "x": 50, "y": 50, "width": 200, "height": 150, "fill": "#3b82f6", "stroke": "#fff" },
    { "type": "circle", "cx": 400, "cy": 300, "r": 80, "fill": "#f59e0b" },
    { "type": "line", "x1": 50, "y1": 400, "x2": 600, "y2": 100, "stroke": "#ef4444", "width": 4 },
    { "type": "text", "x": 100, "y": 500, "content": "Hola geometría", "font": "24px sans-serif", "fill": "#fff" }
  ]
}

Ejemplo de análisis (JSON de salida)
------------------------------------
{
  "width": 800,
  "height": 600,
  "lines": [ { "x1": 100, "y1": 100, "x2": 300, "y2": 300, "length": 282.8 } ],
  "shapes": [ { "type": "rectangle", "x": 50, "y": 50, "width": 200, "height": 150, "confidence": 0.85 } ],
  "colors": [ { "r": 59, "g": 130, "b": 246, "hex": "#3b82f6", "percentage": 45 } ],
  "textRegions": [ { "x": 120, "y": 200, "width": 40, "height": 20 } ]
}

----------------------------------------
🏗️ Arquitectura (Hexagonal + Eventos)
----------------------------------------

El código se organiza en capas independientes:

- Dominio: Entidades (AnalysisResult, Color, Point), puertos (AnalyzerPort, RendererPort, ImageLoaderPort) y servicios de dominio (convertidor).
- Aplicación: Casos de uso (AnalyzeImageUseCase, RenderCommandsUseCase, ConvertAndRenderUseCase) que orquestan el flujo y emiten eventos a través del bus.
- Infraestructura: Adaptadores concretos (FileReaderAdapter, CanvasRendererAdapter) y algoritmos de análisis (SobelEdgeDetector, HoughLineDetector, ConnectedComponentShapeDetector, KMeansColorExtractor, TextRegionDetector).
- UI: Controlador que recibe acciones del usuario y se suscribe a eventos para actualizar la vista.

La comunicación entre capas se realiza mediante un bus de eventos (EventBus). Eventos típicos:
- IMAGE_LOADED
- ANALYSIS_STARTED / ANALYSIS_COMPLETED / ANALYSIS_ERROR
- RENDER_STARTED / RENDER_COMPLETED / RENDER_ERROR
- CONVERT_AND_RENDER_COMPLETED

Esto permite que un agente externo se suscriba a estos eventos y reaccione en tiempo real.

----------------------------------------
🔧 Configuración y opciones
----------------------------------------

Opciones de análisis (pueden activarse o desactivarse en la interfaz):
- edges: detección de bordes y líneas (Sobel + Hough)
- colors: extracción de colores dominantes (K-means++, 6 colores)
- text: detección de regiones de texto (simulado por varianza local)
- shapes: detección de formas (componentes conectados) — siempre activa

Opciones de renderizado:
- addDimensions: muestra acotaciones automáticas (líneas de extensión, flechas y etiquetas de distancia)

Umbrales internos configurables en el código:
- HoughLineDetector: minVotes, lineThreshold
- ConnectedComponentShapeDetector: minArea, luminanceThreshold
- KMeansColorExtractor: número de iteraciones y muestreo de píxeles
- TextRegionDetector: bloque de análisis y umbral de varianza

----------------------------------------
📦 Uso básico (independiente)
----------------------------------------

Incluye el script en tu HTML:

<script src="imagenes_ia.js"></script>
<script>
  // El contenedor se crea automáticamente al cargar el DOM
  // Puedes acceder a la instancia global:
  const { container } = window.geometryApp;
  
  // Análisis
  const result = container.analyzeUseCase.execute(imageData, { edges: true, colors: true, text: true });
  
  // Renderizado
  container.renderUseCase.execute(commands, { addDimensions: true });
</script>

O impórtalo como módulo ES6 si prefieres.

Integración con un agente (ej. EventBus)
----------------------------------------
const { eventBus } = container;

eventBus.on('analysis:completed', (result) => {
  console.log('Análisis terminado:', result);
});

eventBus.on('render:completed', (count) => {
  console.log('Se renderizaron', count, 'comandos');
});

// El agente puede emitir eventos para disparar acciones
eventBus.emit('image:loaded', imageData);

----------------------------------------
⚠️ Estado del prototipo y limitaciones conocidas
----------------------------------------

Este es un prototipo funcional destinado a demostrar la idea de análisis y síntesis geométrica sin dependencias de aprendizaje automático. Aunque los algoritmos son robustos para casos simples, presentan limitaciones:

- La detección de líneas funciona mejor con imágenes de alto contraste y bordes definidos.
- La detección de formas asume objetos claros sobre fondo oscuro (umbral de luminosidad configurable).
- Las "regiones de texto" son una heurística basada en varianza local; no realizan OCR real.
- La extracción de colores con K-means++ puede variar ligeramente si no se fija una semilla aleatoria.
- Las acotaciones son simplificadas y no siguen normas estrictas de dibujo técnico.

Para aplicaciones críticas se recomienda mejorar los detectores o integrar bibliotecas especializadas (OpenCV.js, Tesseract.js) manteniendo la arquitectura hexagonal.

----------------------------------------
📜 Licencia
----------------------------------------

Este proyecto se distribuye bajo la Licencia Pública General Affero de GNU (AGPL-3.0).
Eres libre de usarlo, modificarlo y distribuirlo, pero cualquier uso en red (por ejemplo, como servicio web) debe liberar el código fuente completo bajo la misma licencia.

Consulta el archivo LICENSE para más detalles.

----------------------------------------
🤝 Contribuciones
----------------------------------------

Las contribuciones son bienvenidas. Si deseas mejorar la detección de formas, añadir soporte para más primitivas geométricas o integrar OCR real (Tesseract.js), puedes hacerlo creando un fork y proponiendo cambios.

----------------------------------------
🧠 Inspiración
----------------------------------------

Este plugin nace de la necesidad de dar a los agentes de IA una comprensión visual precisa y controlable, inspirándose en los maestros del Renacimiento (Da Vinci, Brunelleschi) que sistematizaron la perspectiva y la geometría como lenguajes universales.
