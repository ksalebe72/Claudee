# Estándares y aprobación

## Inspección
- Identifica framework, repo, gestor de paquetes, scripts y carpeta de salida a partir de archivos reales.
- Evidencia: registra archivo, fuente, decisión o comprobación correspondiente. Si no existe, marca pendiente.

## Configuración
- Propón netlify.toml coherente con el framework; SPA fallback solo cuando corresponde. Revisa variables sin revelar secretos.
- Evidencia: registra archivo, fuente, decisión o comprobación correspondiente. Si no existe, marca pendiente.

## Validación
- Ejecuta build y pruebas disponibles, revisa logs y dependencias. Consulta documentación actual para límites, precios y features.
- Evidencia: registra archivo, fuente, decisión o comprobación correspondiente. Si no existe, marca pendiente.

## Publicación
- Prepara deploy preview, verifica formularios, DNS, HTTPS, redirecciones y rollback. No cambies DNS ni publiques producción sin autorización.
- Evidencia: registra archivo, fuente, decisión o comprobación correspondiente. Si no existe, marca pendiente.

## Estado final
- Aprobado: criterios críticos comprobados.
- Condicional: faltan verificaciones no críticas.
- Bloqueado: datos esenciales o errores críticos pendientes.
