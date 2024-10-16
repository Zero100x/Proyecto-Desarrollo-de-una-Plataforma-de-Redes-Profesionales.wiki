

### 1. Seguridad - Cifrado de Contraseñas
- **Fuente**: Usuario
- **Estímulo**: Intento de inicio de sesión
- **Artefacto**: Cifrado de contraseñas
- **Entorno**: Condiciones normales
- **Respuesta**: Las contraseñas se cifran de manera robusta
- **Medida de Respuesta**: Algoritmo bcrypt o SHA-256

### 2. Rendimiento - Tiempo de Respuesta en Autenticación
- **Fuente**: Usuario
- **Estímulo**: Intento de inicio de sesión
- **Artefacto**: Proceso de autenticación
- **Entorno**: Sistema en operación
- **Respuesta**: La autenticación se completa en menos de 2 segundos
- **Medida de Respuesta**: Tiempo de autenticación (≤ 2 segundos)

### 3. Rendimiento - Carga de Imágenes
- **Fuente**: Usuario
- **Estímulo**: Subida de imagen
- **Artefacto**: Almacenamiento de imágenes
- **Entorno**: Sistema en operación
- **Respuesta**: Las imágenes cargadas se comprimen
- **Medida de Respuesta**: Tamaño máximo 5 MB

### 4. Rendimiento - Actualización de Perfil
- **Fuente**: Usuario
- **Estímulo**: Actualización de perfil
- **Artefacto**: Sistema de perfiles
- **Entorno**: Sistema en operación
- **Respuesta**: La actualización se refleja en el sistema en menos de 3 segundos
- **Medida de Respuesta**: Tiempo de actualización (≤ 3 segundos)

### 5. Escalabilidad - Conexiones Simultáneas
- **Fuente**: Usuarios Concurrentes
- **Estímulo**: Conexiones simultáneas
- **Artefacto**: Gestión de conexiones
- **Entorno**: Sistema bajo alta carga
- **Respuesta**: El rendimiento no se degrada
- **Medida de Respuesta**: 100,000 usuarios concurrentes

### 6. Disponibilidad - Tiempo de Actividad (Uptime)
- **Fuente**: Sistema
- **Estímulo**: Solicitud de tiempo de actividad
- **Artefacto**: Disponibilidad del sistema
- **Entorno**: Operación diaria
- **Respuesta**: El sistema está disponible el 99.95% del tiempo
- **Medida de Respuesta**: Porcentaje de tiempo de actividad (99.95%)

### 7. Rendimiento - Carga de Archivos Multimedia
- **Fuente**: Usuario
- **Estímulo**: Subida de archivo multimedia
- **Artefacto**: Sistema de almacenamiento de contenido
- **Entorno**: Sistema en operación
- **Respuesta**: La carga se completa con archivos de hasta 10 MB
- **Medida de Respuesta**: Capacidad total 1 TB

### 8. Rendimiento - Publicación de Publicaciones
- **Fuente**: Usuario
- **Estímulo**: Publicación de un post
- **Artefacto**: Sistema de publicación
- **Entorno**: Sistema en operación
- **Respuesta**: El post se publica en menos de 5 segundos
- **Medida de Respuesta**: Tiempo de publicación (≤ 5 segundos)

### 9. Rendimiento - Búsqueda de Información
- **Fuente**: Usuario
- **Estímulo**: Búsqueda de información
- **Artefacto**: Motor de búsqueda
- **Entorno**: Sistema en operación
- **Respuesta**: La búsqueda se completa en menos de 2 segundos
- **Medida de Respuesta**: Tiempo de búsqueda (≤ 2 segundos)

### 10. Rendimiento - Creación/Modificación de Perfil
- **Fuente**: Usuario
- **Estímulo**: Creación o modificación de un perfil
- **Artefacto**: Sistema de perfiles y motor de búsqueda
- **Entorno**: Sistema en operación
- **Respuesta**: El perfil se indexa correctamente
- **Medida de Respuesta**: Perfil indexado correctamente

### 11. Escalabilidad - Gestión de Ofertas de Trabajo
- **Fuente**: Usuario
- **Estímulo**: Ofertas de trabajo activas
- **Artefacto**: Sistema de gestión de trabajo
- **Entorno**: Sistema bajo alta carga
- **Respuesta**: El sistema gestiona hasta 500,000 ofertas sin degradación en el rendimiento
- **Medida de Respuesta**: Número de ofertas gestionadas

### 12. Seguridad - Cumplimiento en el Acceso a Datos
- **Fuente**: Usuario
- **Estímulo**: Acceso a datos de trabajos y aplicaciones
- **Artefacto**: Sistema de gestión de datos
- **Entorno**: Sistema en operación
- **Respuesta**: Cumplimiento con las normas de protección de datos GDPR
- **Medida de Respuesta**: Cumplimiento de las normativas

### 13. Rendimiento - Mensajes Directos
- **Fuente**: Usuario
- **Estímulo**: Envío de mensajes directos
- **Artefacto**: Sistema de mensajería
- **Entorno**: Sistema en operación
- **Respuesta**: Los mensajes se entregan en menos de 1 segundo
- **Medida de Respuesta**: Tiempo de entrega del mensaje (≤ 1 segundo)

### 14. Escalabilidad - Gestión de Notificaciones
- **Fuente**: Usuario
- **Estímulo**: Notificaciones simultáneas
- **Artefacto**: Sistema de notificaciones
- **Entorno**: Sistema bajo alta carga
- **Respuesta**: Maneja hasta 500,000 notificaciones sin retraso
- **Medida de Respuesta**: Número de notificaciones gestionadas

### 15. Seguridad - Registro de Cambios en Configuración de Privacidad
- **Fuente**: Sistema
- **Estímulo**: Actualización de configuración de privacidad
- **Artefacto**: Registro de auditoría
- **Entorno**: Sistema en operación
- **Respuesta**: Los cambios en la configuración de privacidad se registran
- **Medida de Respuesta**: Cambios registrados por 5 años

### 16. Rendimiento - Sincronización de Datos
- **Fuente**: Usuario
- **Estímulo**: Sincronización de datos
- **Artefacto**: Sistema de sincronización
- **Entorno**: Conexión a plataformas externas
- **Respuesta**: La sincronización se completa en menos de 10 segundos
- **Medida de Respuesta**: Tiempo de sincronización (≤ 10 segundos)

### 17. Interoperabilidad - Uso de Servicios de Terceros
- **Fuente**: Usuario
- **Estímulo**: Uso de servicios de terceros
- **Artefacto**: Sistema de interoperabilidad
- **Entorno**: Conexión con servicios externos
- **Respuesta**: Compatibilidad con los estándares OAuth 2.0 y REST API
- **Medida de Respuesta**: Compatibilidad con estándares

### 18. Rendimiento - Carga Inicial del Sistema
- **Fuente**: Usuario
- **Estímulo**: Carga inicial del sistema
- **Artefacto**: Interfaz gráfica
- **Entorno**: Conexión de banda ancha estándar
- **Respuesta**: La interfaz se carga en menos de 3 segundos
- **Medida de Respuesta**: Tiempo de carga de la interfaz (≤ 3 segundos)

### 19. Compatibilidad - Acceso Multidispositivo
- **Fuente**: Usuario
- **Estímulo**: Acceso al sistema desde diferentes dispositivos
- **Artefacto**: Interfaz gráfica responsiva
- **Entorno**: Diferentes dispositivos (móvil, tablet, navegadores web)
- **Respuesta**: La interfaz es funcional en todos los dispositivos
- **Medida de Respuesta**: Pruebas de compatibilidad multidispositivo

### 20. Seguridad - Mitigación de Ataques DDoS
- **Fuente**: Atacante externo
- **Estímulo**: Ataque DDoS al sistema
- **Artefacto**: Sistema de protección DDoS
- **Entorno**: Sistema bajo ataque DDoS
- **Respuesta**: El ataque se mitiga y el sistema sigue funcionando
- **Medida de Respuesta**: Tiempo de mitigación, impacto en la disponibilidad

### 21. Disponibilidad - Fallo del Sistema
- **Fuente**: Sistema
- **Estímulo**: Falla del sistema
- **Artefacto**: Servicio de monitoreo en tiempo real
- **Entorno**: Sistema en fallo
- **Respuesta**: Alerta generada en menos de 1 minuto
- **Medida de Respuesta**: Tiempo de alerta (≤ 1 minuto)

### 22. Disponibilidad - Actualizaciones del Sistema
- **Fuente**: Administrador del Sistema
- **Estímulo**: Actualización del sistema
- **Artefacto**: Sistema de despliegue continuo
- **Entorno**: Sistema en operación
- **Respuesta**: Las actualizaciones se completan sin interrupciones
- **Medida de Respuesta**: Tiempo de inactividad cero

### 23. Mantenibilidad - Facilidad de Actualización
- **Fuente**: Administrador del Sistema
- **Estímulo**: Nueva versión del software
- **Artefacto**: Sistema de despliegue
- **Ambiente**: Sistema en operación
- **Respuesta**: Las actualizaciones de software deben realizarse con un impacto mínimo en los servicios existentes
- **Medida de Respuesta**: Tiempo de implementación de actualizaciones (≤ 30 minutos)

### 24. Usabilidad - Facilidad de Uso
- **Fuente**: Usuario
- **Estímulo**: Interacción con la interfaz de usuario
- **Artefacto**: Sistema de interfaz de usuario
- **Ambiente**: Uso en condiciones normales
- **Respuesta**: El sistema debe ser fácil de usar, con un flujo de navegación claro y accesible
- **Medida de Respuesta**: Evaluaciones de satisfacción del usuario ≥ 85% de puntuación positiva

### 25. Confiabilidad - Recuperación ante Fallos
- **Fuente**: Sistema
- **Estímulo**: Fallo crítico en el sistema
- **Artefacto**: Sistema de recuperación ante fallos
- **Ambiente**: Sistema en operación
- **Respuesta**: El sistema debe recuperarse automáticamente de fallos críticos sin pérdida de datos
- **Medida de Respuesta**: Tiempo de recuperación (≤ 5 minutos), sin pérdida de datos

### 26. Portabilidad - Despliegue en Diferentes Entornos
- **Fuente**: Administrador del Sistema
- **Estímulo**: Despliegue en diferentes entornos (nube, servidores locales)
- **Artefacto**: Sistema completo
- **Ambiente**: Variación de entornos de despliegue
- **Respuesta**: El sistema debe ser portable a diferentes entornos sin modificaciones significativas
- **Medida de Respuesta**: Tiempo para realizar ajustes al sistema (≤ 2 horas)

### 27. Interoperabilidad - Integración con Otros Sistemas
- **Fuente**: Sistema externo
- **Estímulo**: Peticiones de integración o intercambio de datos
- **Artefacto**: API del sistema
- **Ambiente**: Integración con sistemas de terceros
- **Respuesta**: El sistema debe ser capaz de integrarse y comunicarse eficazmente con otros sistemas a través de APIs
- **Medida de Respuesta**: Tiempo de integración (≤ 1 día por sistema)

### 28. Localización - Soporte Multilingüe
- **Fuente**: Usuario internacional
- **Estímulo**: Cambio de idioma en la interfaz
- **Artefacto**: Sistema de interfaz de usuario
- **Ambiente**: Sistema en operación en diferentes regiones
- **Respuesta**: El sistema debe ofrecer soporte para múltiples idiomas sin degradación en la experiencia de usuario
- **Medida de Respuesta**: Soporte para al menos 5 idiomas sin pérdida de funcionalidad

### 29. Eficiencia Energética - Optimización de Recursos
- **Fuente**: Sistema
- **Estímulo**: Operación bajo alta demanda
- **Artefacto**: Infraestructura de servidores
- **Ambiente**: Operación prolongada bajo carga moderada o alta
- **Respuesta**: El sistema debe optimizar el uso de recursos para minimizar el consumo energético
- **Medida de Respuesta**: Consumo energético (≤ 10% de aumento durante la carga alta)
