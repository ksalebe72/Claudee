# Netlify y estándares de implementación
- Inspecciona scripts de package.json y documentación del framework para determinar build command y publish directory; no supongas dist para todos los stacks.
- Configura netlify.toml solo cuando corresponda. Para SPA con client-side routing, considera fallback a index.html, sin interceptar APIs ni rutas de archivos.
- Netlify Forms: confirma detección de formularios estáticos en el HTML de build, nombres de campos, método POST y configuración vigente; prueba recepción real antes de darlo por terminado. Para SSR o APIs usa integración compatible.
- Secrets: variables de entorno del servidor; nunca incluir claves privadas en bundles públicos. Valida inputs, escapa salidas, minimiza PII. No instalar dependencias desconocidas sin revisar.
- Imágenes: dimensiones, srcset/sizes, formatos modernos, lazy loading fuera del hero, evitar lazy loading de imagen LCP.
- SEO: títulos únicos, canonical correcto, robots y sitemap según entorno; JSON-LD solo con hechos verificados.
- Preview primero; no modificar producción ni dominio sin autorización. Documenta rollback y configuración. Revisa documentación oficial actual para funcionalidades cambiantes: https://docs.netlify.com/.
