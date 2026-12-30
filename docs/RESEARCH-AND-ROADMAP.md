# NOVA Lite — investigación y plan de mejora

## Referencias estudiadas
- Xubuntu ofrece una edición Desktop completa y una Core reducida: buena referencia para mantener una ISO ligera y permitir que el usuario añada aplicaciones.
- Debian Live permite separar listas de paquetes por etapa y por función, evitando meter software pesado en todas las imágenes.
- Linux Mint destaca por una experiencia lista para usar y actualizaciones centralizadas.

## Objetivo de NOVA Lite
Un escritorio XFCE rápido para equipos modestos, sin prometer que cualquier PC antiguo funcionará igual. La prioridad es arranque, memoria libre, compatibilidad de hardware y estabilidad.

## Contenido recomendado
- XFCE mínimo, LightDM, NetworkManager, PipeWire, navegador Firefox ESR, gestor de archivos, lector PDF y herramientas básicas.
- NOVA Store ligera con APT y Flatpak opcional, detección de paquetes instalados y descripciones.
- Gestor de actualizaciones, controlador de hardware, configuración de idioma, impresoras, Bluetooth y energía.
- Herramienta de diagnóstico que muestre RAM, CPU, GPU, disco, temperatura disponible y espacio.
- Perfil de instalación mínimo y perfil estándar, sin duplicar escritorios.
- ZRAM opcional y servicios controlados con perfiles reversibles; no desactivar servicios críticos a ciegas.

## Límites de diseño
- Evitar KDE/GNOME completos, máquinas virtuales y suites de desarrollo en la ISO Lite.
- No instalar optimizadores milagrosos ni aplicar ajustes agresivos al sistema.
- Medir consumo real en reposo y tras abrir navegador, vídeo y varias pestañas.

## Próximos hitos
1. Crear base Debian Live reproducible y lista de paquetes comprobada.
2. Añadir tema NOVA, menú, panel y lanzadores.
3. Implementar NOVA Store y actualizador con acciones reales.
4. Probar en VM con 2 GB y 4 GB de RAM y en hardware físico.
5. Publicar ISO, SHA256, lista de paquetes, requisitos y limitaciones solo después de validar.

## Criterios de aceptación
Arranque UEFI y Legacy probado por separado; instalación y primer inicio completados; red, audio, vídeo, suspensión y actualizaciones comprobados; sin errores críticos en logs.
