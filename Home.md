# Proyecto: Desarrollo de una Plataforma de Redes Profesionales

## **Requisitos funcionales**

**Registro de Usuario**
* RF-01: El sistema debe permitir a los usuarios crear una cuenta proporcionando su nombre completo, dirección de correo electrónico y una contraseña segura.

* El sistema debe validar el formato del correo electrónico y la fortaleza de la contraseña antes de permitir el registro.
Debe mostrar un mensaje de error en caso de que el correo ya esté en uso o si la contraseña no cumple los requisitos de seguridad.

* RF-02: El sistema debe permitir a los usuarios registrarse utilizando cuentas de redes sociales (Google, Facebook, LinkedIn).

* Debe utilizarse un protocolo de autorización seguro como OAuth para conectarse a las APIs de las redes sociales.
El sistema debe obtener los datos de perfil del usuario (nombre, correo electrónico, foto de perfil) y guardarlos automáticamente.
RF-03: El sistema debe permitir al usuario elegir una contraseña durante el registro, con un validador de requisitos en tiempo real.

* El validador debe mostrar el nivel de seguridad de la contraseña mediante colores (rojo, amarillo, verde).
Los requisitos de seguridad deben incluir al menos 8 caracteres, un número, una mayúscula y un carácter especial.
RF-04: El sistema debe enviar un correo de confirmación al usuario tras el registro para validar su dirección de correo electrónico.

* El correo debe contener un enlace de activación con un tiempo de expiración (ej: 24 horas).
Si el usuario no activa su cuenta en el tiempo asignado, debe permitirse reenviar el correo.
RF-05: El sistema debe permitir a los usuarios completar campos adicionales opcionales durante el registro, como:

Puesto actual
Sector de trabajo
Ubicación geográfica
Descripción personal o biografía
RF-06: El sistema debe permitir al usuario aceptar los términos y condiciones y la política de privacidad durante el registro.

El checkbox de aceptación debe ser obligatorio antes de finalizar el registro.
RF-07: El sistema debe permitir a los usuarios recibir un correo de bienvenida tras la activación de su cuenta.

El correo debe incluir consejos iniciales sobre cómo usar la plataforma.















