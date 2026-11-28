# Checklist de aceptación
- P0: exposición de secretos o datos sensibles, indisponibilidad general, pérdida de datos. P1: CTA/checkout/formulario crítico roto, navegación principal rota, barrera grave de accesibilidad. P2: defecto relevante no bloqueante. P3: pulido menor.
- Funcional: rutas, enlaces externos, tel/mailto, menú móvil, estados de error y éxito, 404, envío autorizado con datos de prueba; verificar destino y no solo mensaje de éxito.
- Responsive: 320/375/768/1024/1440 px, zoom 200%, sin overflow horizontal no intencional; prueba navegador real si disponible.
- Accesibilidad: teclado, orden/foco visible, etiquetas, alt, headings, landmarks, contraste, reduced motion. Auditoría automática no certifica WCAG.
- Rendimiento: objetivos Core Web Vitals LCP <=2.5 s, INP <=200 ms, CLS <=0.1 al percentil 75 de datos de campo; distingue métricas de laboratorio, dispositivo y red. No inventes datos de campo.
- SEO: status HTTP, indexabilidad intencional, title/meta, canonical, sitemap, robots, contenido y datos estructurados reales.
- Seguridad: HTTPS, contenido mixto, secretos expuestos, validación, dependencias según herramientas, privacidad de formularios. No realizar explotación activa.
- Contenido: ortografía, datos de contacto, marca, licencias de imágenes, afirmaciones comprobables.
- Regresión: build, consola, rutas afectadas, dispositivos y flujo crítico. Guarda evidencia sin información privada.
