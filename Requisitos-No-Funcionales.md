**Requerimientos No Funcionales (RNF)**

* **RNF-001 - Seguridad de la Información:**
   El sistema debe asegurar que todas las contraseñas y datos sensibles sean almacenados usando un algoritmo de cifrado robusto como (bcrypt o SHA-256).

* **RNF-002 - Tiempo de Respuesta de Autenticación:**  
   El tiempo de respuesta para el proceso de autenticación no debe exceder los 2 segundos.

* **RNF-003 - Capacidad de Almacenamiento de Imágenes:**
   El sistema debe soportar la subida de imágenes con un tamaño máximo de 5 MB, y comprimirlas automáticamente para optimizar el almacenamiento.

* **RNF-004 - Consistencia de Datos:**  
   Las actualizaciones en el perfil del usuario deben reflejarse en todo el sistema en menos de 3 segundos.

* **RNF-005 - Escalabilidad en la Gestión de Conexiones:**  
   El sistema debe soportar hasta 100,000 usuarios concurrentes sin afectar el rendimiento en la gestión de conexiones.

* **RNF-006 - Disponibilidad del Sistema:**  
   El sistema debe garantizar una disponibilidad del 99.95 %, con una ventana de mantenimiento máximo de 4 horas al mes.

* **RNF-007 - Capacidad de Almacenamiento de Contenido:**  
   El sistema debe permitir la carga de archivos multimedia de hasta 10 MB por archivo, con una capacidad total de 1 TB de almacenamiento en la base de 
   datos.

* **RNF-008 - Tiempo de Carga de Publicaciones:**  
   El tiempo de publicación de un post, incluyendo multimedia, no debe superar los 5 segundos.

* **RNF-009 - Optimización de Búsquedas:**  
   El sistema debe procesar búsquedas en menos de 2 segundos para búsquedas con menos de 100,000 resultados.

* **RNF-010 - Indexación de Datos:**
    Todos los perfiles deben ser indexados para permitir una búsqueda eficiente mediante un motor de búsqueda como ElasticSearch.

* **RNF-011 - Capacidad de Escalabilidad en Ofertas:** 
    El sistema debe poder gestionar un máximo de 500,000 ofertas de empleo activas sin comprometer el rendimiento.

* **RNF-012 - Protección de Datos:**  
    Toda la información relacionada con postulaciones y ofertas debe cumplir con las normativas de protección de datos como GDPR.

* **RNF-013 - Tiempo de Entrega de Mensajes:**  
    Los mensajes directos deben entregarse en menos de 1 segundo en conexiones de banda ancha estándar.

* **RNF-014 - Escalabilidad de Notificaciones:** 
    El sistema debe poder gestionar hasta 500,000 notificaciones simultáneas sin retrasos perceptibles.

* **RNF-015 - Conformidad con Normativas de Privacidad:**  
    El sistema debe cumplir con todas las normativas de privacidad locales e internacionales, como el Reglamento General de Protección de Datos (GDPR).

* **RNF-016 - Auditoría de Cambios en Configuración:**  
    Cada cambio en la configuración de privacidad del usuario debe ser registrado en un log de auditoría por un periodo de 5 años.

* **RNF-017 - Tiempo de Sincronización:** 
    La sincronización de datos con plataformas externas, como redes sociales o portales de empleo, debe completarse en menos de 10 segundos.

* **RNF-018 - Interoperabilidad:**  
    El sistema debe ser compatible con servicios de terceros que utilicen estándares como OAuth 2.0 y REST API.

* **RNF-019 - Tiempo de Carga Inicial:**  
    El sistema debe cargar completamente la interfaz gráfica en menos de 3 segundos en conexiones estándar de banda ancha.

* **RNF-020 - Compatibilidad Multidispositivo:** 
    La interfaz debe ser completamente funcional en dispositivos móviles, tabletas y navegadores web utilizando principios de diseño responsive.

* **RNF-021 - Resistencia a Ataques DDoS:** 
    El sistema debe implementar medidas de protección contra ataques DDoS, utilizando servicios de mitigación como Cloudflare o similares.

* **RNF-022 - Monitoreo y Alerta de Fallos:** 
    El sistema debe contar con un servicio de monitoreo en tiempo real que alerte sobre caídas o fallos en menos de 1 minuto.

* **RNF-023 - Mantenimiento y Actualización:**  
    Las actualizaciones del sistema deben realizarse sin interrumpir el servicio, utilizando técnicas de deployment en caliente.

* **RNF-024 - Portabilidad :** El sistema debe ser portátil y ejecutarse en diferentes entornos (nube, servidores locales, etc.) sin modificaciones significativas.
* **

