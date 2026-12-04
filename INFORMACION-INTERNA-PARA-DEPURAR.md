# Información interna para depurar de la interfaz

Este documento reúne referencias de proyectos, textos editoriales y detalles de implementación que conviene retirar de la interfaz pública del generador de curvas o trasladar a documentación interna. No implica eliminar funcionalidades útiles para quien utiliza la herramienta.

## 1. Referencias a proyectos y marcas concretas

Estas referencias hacen que una herramienta general parezca diseñada para proyectos o clientes específicos. Si no forman parte de una demostración pública intencional, conviene quitarlas de los textos visibles y mantenerlas, si hace falta, en documentación interna.

- **Laurel Agencia 360°**: nombre en el encabezado o subtítulo, referencias a identidad y composición editorial, y mención en el pie de página.
- **Nexo**: etiqueta «Nexo · Manual de Marca», tagline «El ADN de tu fuerza» y referencias a su paleta Coral/Azul/Negro/Hielo.
- **Modo Zen**: etiqueta «Modo Zen · Velas & Aromas», tagline «Crafted for Well-Being» y paleta Pizarra/Lavanda/Blanco/Marfil.
- **Match Empleos**: preset «Onda Logarítmica (Match)», grupo de paleta Match Empleos y descripción «Portal de Empleo — Ondas Logarítmicas».

**Criterio recomendado:** reemplazar nombres de clientes por categorías genéricas como «Paleta cálida», «Paleta fría» o «Curva logarítmica». Si los presets son útiles, conservarlos con nombres descriptivos y sin referencias comerciales.

## 2. Textos editoriales que no ayudan a operar la herramienta

Se pueden retirar de la interfaz o reducir a una descripción breve:

- «Arquitectura de Curvas Armónicas».
- Explicaciones sobre la respuesta del ojo humano, frecuencias Fibonacci y desfase áureo.
- Explicaciones sobre el tono oficial de marca, la opacidad y el grosor decrecientes y la jerarquía visual.
- «Identidad & Composición».
- «Sistema Editorial · EB Garamond & Montserrat».

La interfaz debería priorizar qué hace cada control y qué resultado produce. La fundamentación conceptual puede quedar en una sección «Acerca de» o en documentación técnica, si realmente aporta contexto.

## 3. Terminología técnica demasiado específica para la interfaz general

Conviene simplificar estas etiquetas y dejar los términos especializados en ayuda avanzada:

| Etiqueta o término técnico | Alternativa más clara |
| --- | --- |
| «Bézier + SSAA 4x» | «Suavizado de curvas» |
| «Bézier C1 · Frec. [1, 1, 2]» | «Curva suave» o «Patrón de frecuencia» |
| «Lupa 300% · AA» | «Vista ampliada» |
| «Bézier Catmull-Rom» | «Curva suavizada» |
| «Polilínea» | «Línea por segmentos» |
| «Supermuestreo PNG (SSAA)» | «Mejor calidad de exportación» |

También se identificó una dimensión fija de **6.5 × 0.60 pulgadas (1950 × 180 px a 300 DPI)**. Para una herramienta general, es preferible mostrar las dimensiones como valores configurables o derivarlas de la configuración de exportación, en lugar de presentarlas como una especificación editorial fija.

El indicador de amplitud con el límite editorial **≤ 15 %** también parece una regla de diseño específica. Si es una recomendación y no una restricción funcional, debería presentarse como sugerencia opcional o eliminarse de la interfaz general.

## 4. Comentarios internos del HTML

Los siguientes comentarios describen decisiones de implementación o referencias de marca. No son contenido para el usuario final:

- «Barra Superior con Identidad Laurel Agencia 360°».
- «Tarjeta 1: Paletas de Marca (Laurel, Nexo y Personalizado)».
- «Grupo 2: Nexo (Cliente — Manual de Marca)».
- «Grupo 3: Modo Zen (Velas & Aromas)».
- «Grupo 4: Match Empleos (Portal de Empleo — Ondas Logarítmicas)».
- «Lupa de Inspección de Anti-Aliasing (300%)».
- «Transición de Curva y Pie de Página Laurel Agencia 360°».

Estos comentarios no necesitan aparecer en la interfaz. Pueden conservarse en el código si ayudan al mantenimiento; en ese caso, conviene que describan la función del componente y no información comercial innecesaria.

## 5. Detalles que corresponden a documentación para desarrolladores

No hace falta exponer estos conceptos en la interfaz principal:

- Configuración de Tailwind CSS, tipografías, variables y clases CSS.
- Renderizado SVG y conversión a PNG mediante canvas.
- Uso de Blob y ObjectURL, y reducción progresiva de resolución.
- Registro de eventos con `addEventListener` y sincronización del estado.
- Nombres de funciones internas como `bindSlider`, `applyColor`, `setMultiColor`, `setFreqMode`, `setCurveMode` y `syncSlidersToState`.
- Implementación de presets, paletas, fondos, cuadrícula, lupa y vista editorial.
- Detalles de anti-aliasing, supermuestreo y procesamiento de imagen.

Esta información puede permanecer en el código fuente o trasladarse a comentarios y documentación técnica. No es necesario borrarla del proyecto: el objetivo es separar la interfaz de usuario de la implementación.

## 6. Funcionalidades que conviene conservar

Aunque se simplifique el texto, estas capacidades sí tienen utilidad directa:

- Presets de curvas con nombres comprensibles.
- Controles de ciclos, amplitud, frecuencia, armónicos y capas.
- Selección y combinación de colores.
- Ajuste de grosor y separación.
- Vista previa y configuración de fondo o cuadrícula.
- Copiar y descargar en SVG.
- Exportar PNG con transparencia y elegir resolución.
- Mostrar las dimensiones finales de exportación según la configuración elegida.
- Inspector SVG, preferentemente dentro de una sección avanzada.

## 7. Criterio general de edición

La interfaz principal debería responder con claridad a tres preguntas: qué puedo modificar, cómo cambia el resultado y cómo puedo exportarlo. Las referencias a clientes, los textos conceptuales extensos y los detalles de implementación deberían quedar fuera del recorrido principal.

**Importante:** simplificar etiquetas no significa eliminar controles ni capacidades. Primero se debe distinguir entre texto meramente descriptivo, restricciones de diseño específicas y funcionalidades reales; después, retirar o reubicar únicamente lo que no sea necesario para el usuario general.
