# Proyecto: Desarrollo de una Plataforma de Redes Profesionales

Listado Extendido de Historias de Usuario
1. Registro y Autenticación
1.1. Historia: Como usuario, quiero poder registrarme utilizando mi dirección de correo electrónico para crear una cuenta y acceder a la plataforma.

Criterios de Aceptación:
El usuario puede ingresar su nombre, correo electrónico, y contraseña para crear una cuenta.
Se envía un correo de verificación para activar la cuenta.
La cuenta solo se activa una vez que el usuario confirme el correo de verificación.
1.2. Historia: Como usuario, quiero poder registrarme utilizando una cuenta de redes sociales (Google, LinkedIn) para agilizar el proceso de registro.

Criterios de Aceptación:
El usuario puede seleccionar una opción para iniciar sesión con su cuenta de Google o LinkedIn.
La autenticación se realiza de forma segura mediante OAuth 2.0.
Los datos esenciales como nombre y correo se extraen automáticamente del perfil de la red social.
1.3. Historia: Como usuario, quiero poder iniciar sesión utilizando mi dirección de correo electrónico y contraseña para acceder a la plataforma.

Criterios de Aceptación:
El sistema permite al usuario ingresar su correo electrónico y contraseña.
Si las credenciales son correctas, el usuario es redirigido a su página de perfil.
Si las credenciales son incorrectas, el sistema muestra un mensaje de error.
1.4. Historia: Como usuario, quiero poder recuperar mi contraseña en caso de haberla olvidado, para poder acceder nuevamente a mi cuenta.

Criterios de Aceptación:
El usuario puede solicitar un correo de recuperación de contraseña ingresando su dirección de correo electrónico.
Se envía un enlace de recuperación válido durante un período específico (24 horas).
El usuario puede restablecer su contraseña a través de este enlace.
2. Perfil de Usuario
2.1. Historia: Como usuario, quiero poder crear y editar un perfil profesional con mi información laboral, educativa, y habilidades, para mostrar mi experiencia a otros profesionales.

Criterios de Aceptación:
El usuario puede ingresar y modificar información como nombre, experiencia laboral, educación, habilidades y certificaciones.
El perfil muestra una vista clara y estructurada de toda la información ingresada.
Los cambios realizados en el perfil se reflejan inmediatamente tras guardarse.
2.2. Historia: Como usuario, quiero poder subir una foto de perfil y un banner personalizado para hacer mi perfil más profesional y atractivo.

Criterios de Aceptación:
El usuario puede cargar una foto de perfil y un banner de hasta un tamaño máximo definido (por ejemplo, 5MB).
El sistema ajusta la imagen a las dimensiones requeridas y muestra una vista previa.
El usuario puede cambiar o eliminar su foto de perfil en cualquier momento.
3. Conexiones y Red de Contactos
3.1. Historia: Como usuario, quiero poder enviar solicitudes de conexión a otros profesionales para construir mi red de contactos.

Criterios de Aceptación:
El usuario puede enviar una solicitud de conexión desde el perfil de otro usuario.
La persona que recibe la solicitud tiene la opción de aceptarla o rechazarla.
El sistema notifica al usuario si su solicitud fue aceptada o rechazada.
3.2. Historia: Como usuario, quiero gestionar mis conexiones y ver las actualizaciones de mis contactos en un feed de noticias.

Criterios de Aceptación:
El feed de noticias muestra las actualizaciones de las conexiones del usuario (nuevas publicaciones, cambios en el perfil, etc.).
El usuario puede eliminar o bloquear conexiones no deseadas.
Las actualizaciones del feed deben aparecer en tiempo real o tras una actualización manual.
4. Publicaciones y Contenido
4.1. Historia: Como usuario, quiero poder crear publicaciones y compartir contenido multimedia como imágenes y documentos para interactuar con mi red de contactos.

Criterios de Aceptación:
El usuario puede escribir una publicación de texto y adjuntar imágenes, videos o documentos.
Las publicaciones se muestran en el feed de noticias de las conexiones del usuario.
El sistema permite la edición y eliminación de publicaciones por parte del autor.
4.2. Historia: Como usuario, quiero poder dar “me gusta” y comentar en publicaciones de otros para interactuar con sus contenidos.

Criterios de Aceptación:
Los usuarios pueden hacer clic en un botón de "me gusta" en cualquier publicación visible en su feed.
Los usuarios pueden agregar comentarios en cualquier publicación.
El autor de la publicación recibe notificaciones cuando otros interactúan con su contenido.
5. Búsqueda y Exploración de Perfiles
5.1. Historia: Como usuario, quiero poder buscar perfiles, empresas y ofertas de empleo utilizando filtros avanzados para encontrar resultados relevantes.

Criterios de Aceptación:
El sistema permite buscar perfiles de usuarios y empresas utilizando múltiples filtros (ubicación, industria, experiencia, etc.).
Los resultados se muestran en una lista ordenada y se pueden explorar de manera detallada.
La búsqueda es rápida y eficiente, incluso con múltiples filtros aplicados.
6. Ofertas de Empleo
6.1. Historia: Como empresa, quiero poder publicar ofertas de empleo para atraer a profesionales que puedan postularse a los puestos disponibles.

Criterios de Aceptación:
Las empresas pueden crear ofertas de empleo que incluyan título, descripción, requisitos y ubicación.
Las ofertas se publican en una sección visible para los usuarios que estén buscando trabajo.
La empresa puede editar o eliminar la oferta en cualquier momento.
6.2. Historia: Como usuario, quiero poder postularme a ofertas de empleo publicadas en la plataforma para aplicar a puestos que coincidan con mi perfil.

Criterios de Aceptación:
El usuario puede postularse a una oferta de empleo completando un formulario con su información relevante (CV, carta de presentación, etc.).
El sistema confirma que la postulación ha sido enviada correctamente.
El usuario puede gestionar y revisar el estado de sus postulaciones desde una sección específica.
7. Mensajería y Notificaciones
7.1. Historia: Como usuario, quiero poder enviar y recibir mensajes privados a mis conexiones para comunicarme directamente con otros profesionales.

Criterios de Aceptación:
El sistema permite enviar mensajes directos a conexiones establecidas.
Los mensajes son enviados en tiempo real y almacenados para consulta posterior.
El usuario recibe una notificación cuando tiene un mensaje nuevo.
7.2. Historia: Como usuario, quiero recibir notificaciones en tiempo real sobre solicitudes de conexión, mensajes y actualizaciones relevantes para estar al tanto de las interacciones en mi red.

Criterios de Aceptación:
Las notificaciones se muestran en la interfaz y pueden incluir alertas sobre nuevas solicitudes, mensajes o cambios en las publicaciones.
El usuario puede configurar qué notificaciones desea recibir (por correo, en la plataforma o en ambos).
8. Privacidad y Configuración de Cuenta
8.1. Historia: Como usuario, quiero poder ajustar la privacidad de mi perfil para decidir qué información puede ser visible para otros usuarios.

Criterios de Aceptación:
El usuario puede configurar quién puede ver su perfil completo (todos, solo conexiones, privado).
El usuario puede seleccionar qué secciones de su perfil desea mantener privadas (contacto, experiencia laboral, etc.).
8.2. Historia: Como usuario, quiero poder gestionar las configuraciones de mi cuenta y notificaciones para personalizar mi experiencia en la plataforma.

Criterios de Aceptación:
El usuario puede modificar su configuración de cuenta, incluyendo cambio de correo, contraseña, idioma y preferencias de notificación.
Los cambios son aplicados de manera inmediata y el usuario recibe una confirmación visual.
9. Integración con Otras Plataformas
9.1. Historia: Como usuario, quiero poder importar datos de mis perfiles de otras plataformas (por ejemplo, LinkedIn) para evitar ingresar información manualmente.

Criterios de Aceptación:
El sistema permite conectar con cuentas de otras plataformas (LinkedIn, Google) mediante OAuth.
El usuario puede seleccionar qué datos desea importar (educación, experiencia, certificaciones, etc.).
Los datos importados se muestran en el perfil del usuario, listos para ser editados si es necesario.
10. Interfaz y Experiencia de Usuario
10.1. Historia: Como usuario, quiero una interfaz intuitiva y amigable, adaptable a dispositivos móviles, para poder utilizar la plataforma en cualquier dispositivo.

Criterios de Aceptación:
La plataforma debe ser completamente responsiva, ajustándose a diferentes tamaños de pantalla (escritorio, tablet, móvil).
El diseño debe seguir los principios de usabilidad y accesibilidad, permitiendo una navegación fluida y clara.
Las interacciones comunes, como crear publicaciones, enviar mensajes y buscar empleos, deben ser fácilmente accesibles.
Listado Extendido de Requerimientos No Funcionales
1. Rendimiento
Descripción: El sistema debe ser rápido y eficiente para no afectar la experiencia del usuario.
Requerimientos:
El tiempo de respuesta debe ser inferior a 2 segundos en el 95% de las interacciones.
La plataforma debe poder soportar un tráfico concurrente de al menos 10,000 usuarios activos sin afectar el rendimiento.
Las búsquedas deben completarse en menos de 3 segundos.
2. Escalabilidad
Descripción: La plataforma debe ser capaz de crecer a medida que aumenta la base de usuarios.
Requerimientos:
La arquitectura debe permitir agregar más servidores y recursos conforme aumenten los usuarios.
La base de datos debe estar optimizada para manejar grandes volúmenes de datos (perfiles, publicaciones, mensajes).
3. Seguridad
Descripción: La seguridad de los datos de los usuarios es crucial para mantener la confianza y privacidad.
Requerimientos:
Las contraseñas deben estar encriptadas usando algoritmos seguros como bcrypt.
El sistema debe soportar autenticación de dos factores (2FA).
Todas las conexiones deben realizarse sobre HTTPS con certificados SSL/TLS para proteger los datos en tránsito.
El sistema debe ser resistente a ataques comunes como SQL injection, XSS y CSRF.
4. Disponibilidad
Descripción: La plataforma debe estar disponible en todo momento para los usuarios.
Requerimientos:
La plataforma debe tener un tiempo de disponibilidad del 99.9%.
Se deben implementar planes de contingencia y recuperación ante desastres (backups automáticos, alta disponibilidad).
5. Mantenibilidad
Descripción: El sistema debe ser fácil de mantener y actualizar.
Requerimientos:
El código debe seguir principios de desarrollo limpio y modular.
Las actualizaciones del sistema deben poder implementarse sin afectar el servicio en línea (mantenimiento en caliente).
6. Compatibilidad
Descripción: El sistema debe ser accesible desde múltiples dispositivos y navegadores.
Requerimientos:
La plataforma debe ser compatible con los principales navegadores (Chrome, Firefox, Safari, Edge).
Debe ser accesible desde dispositivos móviles (iOS y Android), con una interfaz adaptable.
7. Usabilidad
Descripción: La plataforma debe ser intuitiva y fácil de usar.
Requerimientos:
El diseño de la interfaz debe seguir principios de diseño centrado en el usuario (UX), facilitando la navegación y ejecución de tareas.
El sistema debe ser accesible para personas con discapacidades, cumpliendo con los estándares WCAG 2.1 de accesibilidad.
8. Integración con Terceros
Descripción: La plataforma debe poder integrarse con otros servicios para importar y exportar datos.
Requerimientos:
El sistema debe poder conectarse con APIs de plataformas como LinkedIn, Google y servicios de correo.
Las integraciones deben realizarse de manera segura mediante OAuth 2.0.
Diagrama de Contexto
El Diagrama de Contexto proporciona una vista general de cómo interactúa la plataforma con los actores externos. A continuación, se describe la interacción de los actores clave con el sistema.

Sistema de Redes Profesionales (Plataforma)
Actores Externos:

Usuarios (Profesionales)

Interacción: Los profesionales se registran, crean perfiles, publican contenido, buscan empleos, y se conectan con otros usuarios.
Datos Intercambiados: Información de perfil, publicaciones, mensajes, solicitudes de conexión.
Empresas

Interacción: Las empresas crean perfiles de compañía, publican ofertas de empleo, y gestionan postulaciones.
Datos Intercambiados: Información sobre la compañía, ofertas de empleo, postulaciones de usuarios.
Plataformas de Terceros (LinkedIn, Google, etc.)

Interacción: La plataforma se conecta con otros servicios mediante APIs para importar datos de perfiles y compartir contenido.
Datos Intercambiados: Información del perfil (educación, experiencia, certificaciones).
Sistema de Autenticación Externo (OAuth 2.0)

Interacción: La autenticación de usuarios mediante redes sociales se realiza a través de OAuth.
Datos Intercambiados: Credenciales seguras y tokens de acceso.
Servidor de Correos

Interacción: El servidor de correos gestiona el envío de correos electrónicos para verificar cuentas y recuperar contraseñas.
Datos Intercambiados: Direcciones de correo, mensajes de verificación.
Servicios de Mensajería y Notificaciones

Interacción: Los servicios externos de mensajería en tiempo real envían notificaciones sobre mensajes y actividades relevantes.
Datos Intercambiados: Notificaciones push, mensajes directos.
Diagrama de Clases Inicial del Proyecto
El Diagrama de Clases define la estructura de objetos en la plataforma. A continuación, te presento un diseño preliminar con las clases más relevantes.

Clases Principales
Usuario

Atributos:
idUsuario: Identificador único.
nombre: Nombre completo del usuario.
email: Correo electrónico del usuario.
contraseña: Contraseña encriptada del usuario.
fotoPerfil: Imagen del perfil.
banner: Imagen de banner personalizada.
privacidad: Nivel de privacidad del perfil.
Métodos:
registrarUsuario(): Permite crear un nuevo usuario.
autenticarUsuario(): Permite autenticar a un usuario en la plataforma.
editarPerfil(): Permite modificar la información del perfil.
Perfil

Atributos:
idPerfil: Identificador único.
experienciaLaboral[]: Lista de experiencias laborales del usuario.
educacion[]: Lista de formaciones académicas.
habilidades[]: Lista de habilidades del usuario.
certificaciones[]: Lista de certificaciones.
conexiones[]: Lista de conexiones del usuario.
Métodos:
agregarExperiencia(): Agrega una nueva experiencia laboral.
agregarEducacion(): Agrega una nueva educación.
agregarHabilidad(): Agrega una habilidad.
agregarCertificacion(): Agrega una certificación.
Conexion

Atributos:
idConexion: Identificador único.
usuarioSolicitante: Usuario que envía la solicitud de conexión.
usuarioReceptor: Usuario que recibe la solicitud.
estado: Estado de la conexión (pendiente, aceptada, rechazada).
Métodos:
enviarSolicitud(): Envía una solicitud de conexión a otro usuario.
aceptarSolicitud(): Acepta una solicitud de conexión.
rechazarSolicitud(): Rechaza una solicitud de conexión.
Publicacion

Atributos:
idPublicacion: Identificador único de la publicación.
texto: Contenido textual de la publicación.
multimedia: Archivos adjuntos (imágenes, videos, documentos).
fechaPublicacion: Fecha y hora de la publicación.
autor: Usuario que creó la publicación.
meGusta[]: Lista de usuarios que dieron "me gusta".
comentarios[]: Lista de comentarios en la publicación.
Métodos:
crearPublicacion(): Crea una nueva publicación.
editarPublicacion(): Permite editar una publicación existente.
eliminarPublicacion(): Permite eliminar una publicación.
agregarComentario(): Agrega un comentario a la publicación.
darMeGusta(): Permite dar "me gusta" a una publicación.
OfertaEmpleo

Atributos:
idOferta: Identificador único de la oferta.
empresa: Empresa que publica la oferta.
titulo: Título del puesto.
descripcion: Descripción del puesto.
requisitos: Requisitos del puesto.
ubicacion: Ubicación del trabajo.
fechaPublicacion: Fecha de publicación de la oferta.
postulaciones[]: Lista de postulaciones recibidas.
Métodos:
crearOferta(): Crea una nueva oferta de empleo.
editarOferta(): Edita una oferta de empleo existente.
eliminarOferta(): Elimina una oferta de empleo.
gestionarPostulaciones(): Gestiona las postulaciones recibidas.
Postulacion

Atributos:
idPostulacion: Identificador único.
usuario: Usuario que se postula a la oferta.
oferta: Oferta de empleo a la que se postula.
cvAdjunto: Archivo adjunto del CV.
estado: Estado de la postulación (en revisión, aceptada, rechazada).
Métodos:
enviarPostulacion(): Permite al usuario enviar una postulación.
actualizarEstado(): Permite a la empresa actualizar el estado de una postulación.
Mensaje

Atributos:
idMensaje: Identificador único del mensaje.
emisor: Usuario que envía el mensaje.
receptor: Usuario que recibe el mensaje.
contenido: Contenido del mensaje.
fechaEnvio: Fecha y hora del mensaje.
Métodos:
enviarMensaje(): Envía un mensaje a otro usuario.
leerMensaje(): Marca un mensaje como leído.


