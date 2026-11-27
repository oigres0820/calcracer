# 🏁 CalcRacer

Juego web para repasar **Cálculo Multivariable**: un carrito estilo arcade donde cada cierto tramo de la pista aparece un **pit** que te detiene a responder una pregunta antes de seguir corriendo.

**▶️ Juégalo aquí: https://oigres0820.github.io/calcracer/**

Lo usamos en clase en la UTS para estudiar para los parciales del curso.

## Qué hace

- Pista en pseudo-3D con 3 carriles, conos y manchas de aceite para esquivar.
- **10 pits por carrera**: cada uno pausa la carrera y hace una pregunta de opción múltiple. Cada respuesta correcta suma 1.0 sobre una nota de 10.0.
- Dificultad seleccionable (Intermedio o Difícil) y botón **📚 Temas** con un resumen del temario.
- Al terminar: nota, aciertos, errores, colisiones y un **repaso de todas las preguntas** con la respuesta correcta y la explicación.
- Reporte descargable en **PDF** o **TXT** para entregarlo como evidencia.
- Historial de carreras guardado en el navegador.
- Controles con teclado (← → o A/D, y 1-4 para responder) y **botones táctiles** en celular.

## Temas que evalúa (tercer corte)

Derivadas direccionales, multiplicadores de Lagrange, máximos y mínimos, integrales dobles y volúmenes mediante el jacobiano. El banco de preguntas se fue reemplazando en cada corte del semestre.

## Tecnologías

- HTML, CSS y JavaScript en un solo archivo (`index.html`), sin dependencias que instalar
- **Canvas 2D** para la pista, el auto y los obstáculos
- **Web Audio API** para sintetizar el sonido del motor, sin archivos de audio
- **jsPDF** para generar el reporte en PDF
- **localStorage** para el historial
- Publicado con **GitHub Pages**

## Cómo ejecutarlo

Abre `index.html` en cualquier navegador moderno, o entra al enlace de arriba.

## Equipo

Proyecto del curso de Cálculo Multivariable, Unidades Tecnológicas de Santander (UTS), 2026.

- **Sergio Andrés Meneses Flórez** — líder del grupo y desarrollo del juego
- Johann Camilo Martínez Serrano
- Joan Franssuat Millán Vargas

Desarrollado con apoyo de herramientas de IA, como lo permitió y documentó el curso.
