# Proyecto: Desarrollo de una Plataforma de Redes Profesionales

## **Requisitos funcionales**

### **1. Registro de Usuario**
* RF-01: El sistema debe permitir a los usuarios crear una cuenta proporcionando su nombre completo, dirección de correo electrónico y una contraseña segura.

* El sistema debe validar el formato del correo electrónico y la fortaleza de la contraseña antes de permitir el registro.
*  Debe mostrar un mensaje de error en caso de que el correo ya esté en uso o si la contraseña no cumple los requisitos de seguridad.
* RF-02: El sistema debe permitir a los usuarios registrarse utilizando cuentas de redes sociales (Google, Facebook, LinkedIn).

* Debe utilizarse un protocolo de autorización seguro como OAuth para conectarse a las APIs de las redes sociales.
* El sistema debe obtener los datos de perfil del usuario (nombre, correo electrónico, foto de perfil) y guardarlos automáticamente.
* RF-03: El sistema debe permitir al usuario elegir una contraseña durante el registro, con un validador de requisitos en tiempo real.

* El validador debe mostrar el nivel de seguridad de la contraseña mediante colores (rojo, amarillo, verde).
* los requisitos de seguridad deben incluir al menos 8 caracteres, un número, una mayúscula y un carácter especial.
* RF-04: El sistema debe enviar un correo de confirmación al usuario tras el registro para validar su dirección de correo electrónico.

* El correo debe contener un enlace de activación con un tiempo de expiración (ej: 24 horas).
* Si el usuario no activa su cuenta en el tiempo asignado, debe permitirse reenviar el correo.
* RF-05: El sistema debe permitir a los usuarios completar campos adicionales opcionales durante el registro, como:

* Puesto actual
* Sector de trabajo
* Ubicación geográfica
* Descripción personal o biografía
* RF-06: El sistema debe permitir al usuario aceptar los términos y condiciones y la política de privacidad durante el registro.

* El checkbox de aceptación debe ser obligatorio antes de finalizar el registro.
* RF-07: El sistema debe permitir a los usuarios recibir un correo de bienvenida tras la activación de su cuenta.

* El correo debe incluir consejos iniciales sobre cómo usar la plataforma.
###  **2. Inicio de Sesión**
* RF-08: El sistema debe permitir a los usuarios iniciar sesión proporcionando su correo electrónico y contraseña.

* El sistema debe mostrar mensajes claros en caso de error en las credenciales ingresadas.
* Debe mostrarse un botón de “Mostrar/Ocultar Contraseña” en el campo de la contraseña para facilitar su entrada.
* RF-09: El sistema debe permitir a los usuarios iniciar sesión utilizando redes sociales.

* El sistema debe permitir la autenticación OAuth para las redes sociales vinculadas (Google, Facebook, LinkedIn).
* Si la red social no está vinculada, se debe ofrecer la opción de crear una nueva cuenta o vincular la cuenta existente.
* RF-10: El sistema debe permitir a los usuarios activar la opción "Recordar sesión" durante el inicio de sesión.

* El sistema debe mantener la sesión del usuario activa durante un periodo determinado (ej: 30 días) si se selecciona esta opción.
* El sistema debe almacenar la sesión utilizando cookies seguras o tokens JWT.
* RF-11: El sistema debe permitir a los usuarios iniciar sesión en múltiples dispositivos simultáneamente.

* Cada sesión debe ser gestionada de forma independiente y permitir la sincronización de datos entre dispositivos.
* RF-12: El sistema debe mostrar el último inicio de sesión en la cuenta del usuario, con detalles como la fecha, hora y ubicación aproximada.

* Esto debe incluir la IP y dispositivo desde donde se realizó el último inicio de sesión.
* RF-13: El sistema debe bloquear la cuenta del usuario tras 5 intentos fallidos consecutivos de inicio de sesión.

* Debe enviarse un correo de alerta al usuario notificándole del bloqueo.
* El usuario debe poder desbloquear su cuenta mediante un enlace de recuperación o CAPTCHA.
* RF-14: El sistema debe permitir al usuario habilitar la autenticación multifactor (MFA) para mejorar la seguridad.

El sistema debe enviar un código de verificación al correo electrónico o teléfono móvil del usuario durante el inicio de sesión.
También puede integrarse con aplicaciones de autenticación como Google Authenticator o Authy.
### **3. Recuperación de Contraseña**
RF-15: El sistema debe permitir a los usuarios recuperar su contraseña mediante un formulario de recuperación donde se introduzca el correo registrado.

* Debe enviarse un enlace de recuperación de contraseña al correo proporcionado.
* El enlace debe tener una duración limitada, por ejemplo, 1 hora.
* RF-16: El sistema debe permitir a los usuarios restablecer su contraseña a través del enlace enviado por correo electrónico.

* El enlace debe redirigir a una página segura donde el usuario pueda ingresar una nueva contraseña.
* Debe requerirse la confirmación de la nueva contraseña (doble entrada).
* RF-17: El sistema debe validar que la nueva contraseña proporcionada no sea igual a ninguna de las últimas 3 contraseñas utilizadas.

* Esto es para mejorar la seguridad y evitar que los usuarios reutilicen contraseñas anteriores.
* RF-18: El sistema debe permitir al usuario recibir una notificación confirmando que la contraseña fue restablecida correctamente.

### **4. Cierre de Sesión**
* RF-19: El sistema debe permitir al usuario cerrar sesión desde cualquier dispositivo.

* Debe haber una opción clara en el menú de usuario para cerrar sesión de forma manual.
* RF-20: El sistema debe invalidar la sesión del usuario en todos los dispositivos si el usuario selecciona la opción "Cerrar todas las sesiones activas".

* Esto es para proteger al usuario en caso de sospecha de acceso no autorizado.
* RF-21: El sistema debe redirigir al usuario a la página principal o de inicio de sesión tras el cierre de sesión exitoso.

### **5. Gestión de Seguridad**
* RF-22: El sistema debe garantizar que todas las contraseñas sean almacenadas utilizando un algoritmo de cifrado seguro como bcrypt.

* No debe almacenarse ninguna contraseña en texto plano.
* RF-23: El sistema debe gestionar los tokens de sesión de forma segura, utilizando tokens JWT con tiempos de expiración automáticos.

* RF-24: El sistema debe ofrecer una verificación de identidad en caso de cambios importantes en el perfil, como la modificación del correo electrónico o contraseña.

* El sistema debe enviar un correo de verificación para confirmar los cambios antes de actualizarlos.
### **6. Gestión de Perfiles Vinculados**
* RF-25: El sistema debe permitir al usuario vincular y desvincular cuentas de redes sociales en cualquier momento desde su perfil.

* El usuario debe poder ver todas las cuentas vinculadas a su perfil y gestionarlas fácilmente.
* RF-26: El sistema debe permitir que los usuarios eliminen su cuenta de la plataforma si así lo desean.

* Debe requerirse una confirmación adicional para evitar eliminaciones accidentales.
* Una vez eliminada, todos los datos asociados a la cuenta deben ser borrados de forma permanente después de un periodo de gracia (por ejemplo, 30 días).
**### 7. Notificaciones de Seguridad**
* RF-27: El sistema debe enviar una notificación por correo electrónico cada vez que el usuario inicie sesión desde un nuevo dispositivo o ubicación geográfica.

* Esto es para alertar al usuario de accesos potencialmente no autorizados.
* RF-28: El sistema debe permitir a los usuarios habilitar o deshabilitar las notificaciones de seguridad desde su perfil.

* Esto incluye notificaciones de inicio de sesión, recuperación de contraseña, y cambios en la cuenta.















