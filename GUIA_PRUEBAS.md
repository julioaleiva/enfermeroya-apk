# Guía de pruebas de acceso

Entrega v2026.12.16. Consultar acceso_google_20261215.md y la evidencia de publicación para las verificaciones y sus límites.

## Versiones preparadas

- Enfermero: 0.1.11, código Android 12, nombre Enf.Enf.YA!.
- Paciente: 0.1.7, código Android 8, nombre Pac.Enf.YA!.
- Administración: se conserva el APK 0.1.9, código 10, nombre Ad.Enf.YA!.

Las fechas incorporadas y los SHA-256 están en apk_verificacion_google_20261215.json. Cada web recibe metadatos propios al exportarse; no comparar su hora con la del APK como si fueran el mismo artefacto.

## Instalar o actualizar

Cuando se publique, descargar la APK del rol correspondiente desde la nueva release y abrirla para actualizar la aplicación existente. No desinstalar ni borrar almacenamiento para actualizar: se conservan paquete y firma. Los datos del servidor no se borran al actualizar. Los APK incluyen JavaScript y no requieren Metro; el ingreso y las operaciones conectadas requieren Internet. La firma vigente es de pruebas Expo, no una publicación de Google Play.

## Google

En Paciente, abrir Perfil. En Enfermero, abrir el acceso. Pulsar Continuar con Google y elegir la cuenta en el selector oficial. Google puede pedir comprobaciones propias; EnfermeroYa nunca pide la contraseña de Google dentro de su formulario.

La cuenta conserva un solo rol. Usar cuentas Google distintas para probar ambos roles. Si ya tiene otro rol, debe aparecer un aviso de incompatibilidad y Cambiar cuenta; no se transforma el perfil ni se duplica la identidad.

Una cuenta nueva de Paciente completa nombre, DNI, teléfono y dirección. Una cuenta nueva de Enfermero completa los datos profesionales solicitados y su legajo. El nombre de Google se sugiere, pero no autoriza permisos. Ser Enfermero no implica aprobación profesional: se mantienen revisión de documentación, condiciones y restricciones por deuda.

## Correo existente

Pulsar Otro · Ingresar con correo y usar las credenciales vigentes de EnfermeroYa. También se conservan las cuentas de prueba @enfermeroya.test. Esta opción no permite crear cuentas públicas nuevas con contraseña. Usar Recuperar contraseña cuando corresponda; no comunicar contraseñas por chat ni registrarlas en documentación.

Administración mantiene su acceso por correo y contraseña y no incorpora Google.

## Sesión y cambio de cuenta

Después de ingresar, cerrar y volver a abrir la app; en web, recargar. Debe mostrarse brevemente la recuperación y conservar la sesión mientras sea válida. No es necesario volver a elegir Google. Una cuenta suspendida no obtiene permisos por tener una sesión guardada.

En Perfil, pulsar Cambiar cuenta. Debe cerrarse solo esa aplicación, desaparecer la información anterior y permitirse otro ingreso. No debe cerrarse Google del teléfono ni la otra aplicación de EnfermeroYa.

## Revisión visual y errores

Comprobar acceso con fuente ampliada, pantalla estrecha y teclado abierto. El contenido debe desplazarse para alcanzar los controles. Cancelar el selector Google debe permitir volver a intentar. Sin conexión no debe anunciarse un ingreso exitoso; al recuperar Internet debe poder reintentarse.

Las comprobaciones actuales incluyen Google real en navegador y emulador Android, persistencia tras cierre del proceso y aislamiento entre aplicaciones. No se dispone de prueba con teléfono físico. Las pruebas automáticas de errores y permisos se detallan por separado; no equivalen a interacciones reales del proveedor.

