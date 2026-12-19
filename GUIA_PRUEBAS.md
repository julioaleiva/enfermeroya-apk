# Guía de pruebas — correo y cuentas de prueba

Actualizar instalando la APK sobre la aplicación existente, sin desinstalar ni borrar datos. Se conservan nombres Android, paquetes y firma de pruebas Expo; no es una publicación de Google Play. Las funciones conectadas requieren Internet.

## Recuperación

En cualquiera de las tres apps, pedir recuperación para una cuenta @enfermeroya.test: debe aparecer «Esta es una cuenta de prueba. Contactá al administrador para restablecer tu contraseña». No se envía correo. Mayúsculas y espacios exteriores se normalizan. El ingreso con su contraseña actual continúa funcionando.

Para cuentas reales se conserva el circuito anterior. El correo predeterminado de Supabase sigue limitado a destinatarios del equipo y su cuota; no se contrató ni habilitó otro proveedor. Una solicitud aceptada no acredita recepción. No hacer envíos repetidos ni usar direcciones ficticias para comprobarlo.

## Restablecer una cuenta de prueba

Ingresar como Admin autorizado y activo, abrir Usuarios y buscar la cuenta. Restablecer contraseña solo aparece para cuentas cuyo correo real de Auth es de prueba; no aparece para el propio administrador.

Abrir el formulario, verificar la cuenta, escribir nueva contraseña y confirmación. Los campos están ocultos y se pueden mostrar/ocultar. Pulsar Revisar cambio y luego confirmar únicamente si corresponde. Se aplica la política real de Supabase. La acción conserva estado, rol e historial y no envía enlaces de recuperación.

No compartir la contraseña por chat ni guardarla en capturas. Para una prueba positiva sobre una cuenta existente, el propietario debe identificarla y autorizarla o ejecutar personalmente el cambio; el despliegue no cambió ninguna clave.

Después de un éxito confirmado, comprobar un ingreso nuevo con la contraseña nueva y que la anterior se rechace. Las sesiones renovables previas se revocan; los JWT de acceso ya emitidos pueden durar hasta expirar. La recuperación del propietario desde Supabase se mantiene si ningún Admin consigue ingresar.

## Si hay un problema

Conservar solo el ID de operación/solicitud y la hora, nunca la clave. Si no se confirmó el resultado, usar Consultar estado. No repetir el cambio ni abrir otra operación para esa cuenta. Pedir al propietario revisar la auditoría de EnfermeroYa y Auth.

En Auditoría buscar CLAVE_PRUEBA o el identificador. Los logs técnicos de la Edge Function permiten correlacionar etapa, código y HTTP. Las omisiones operativas aparecen como CORREO_PRUEBA_OMITIDO y nunca como correo enviado. Los bloqueos preautenticados quedan en la consola local, sin mandar datos a Supabase.

Esta actualización no bloquea llamadas directas a Auth ni APK antiguas. No demuestra que Supabase retire una advertencia anterior de rebotes.

## Qué se verificó

Pruebas automáticas aisladas de lógica y permisos, rechazos seguros en producción y revisión visual web. Ninguna contraseña existente fue restablecida durante QA. La comprobación positiva real de contraseña/sesiones y la prueba en teléfono físico quedan a cargo del propietario con una cuenta autorizada.
