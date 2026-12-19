# EnfermeroYa para Android

Entrega v2026.12.19: Administración 0.1.10/11, Enfermero 0.1.12/13 y Paciente 0.1.8/9.

## Descargas latest

- [Ad.Enf.YA!](https://github.com/julioaleiva/enfermeroya-apk/releases/latest/download/enfermeroya-admin.apk)
- [Enf.Enf.YA!](https://github.com/julioaleiva/enfermeroya-apk/releases/latest/download/enfermeroya-enfermero.apk)
- [Pac.Enf.YA!](https://github.com/julioaleiva/enfermeroya-apk/releases/latest/download/enfermeroya-paciente.apk)
- [Release](https://github.com/julioaleiva/enfermeroya-apk/releases/latest)

Se bloquean solicitudes de correo para el dominio exacto enfermeroya.test en las aplicaciones actualizadas. Usuarios de Admin incorpora restablecimiento de contraseñas de prueba con confirmación, autorización de servidor, auditoría y consulta ante respuesta incierta. Login con correo y Google conservados; no se cambia rol, estado ni historial.

El correo predeterminado de Supabase sigue limitado a destinatarios del equipo y cuota, por decisión expresa. No se cambió proveedor ni se habilitó el correo operativo. La protección cliente no bloquea endpoints directos ni versiones antiguas y no garantiza que desaparezcan advertencias de rebotes.

146 tests, tipos y 57 comprobaciones aprobados. Rechazos seguros en producción y revisión visual web; no se cambiaron contraseñas existentes ni se comprobó un restablecimiento positivo real. Las pruebas positivas de Edge son aisladas con SDK sustituido. Ver GUIA_PRUEBAS.md para prueba manual autorizada y diagnóstico. Teléfono físico pendiente.

Actualizar sobre la app existente sin desinstalar ni borrar datos. Los APK de archivos/ están ignorados por Git y se distribuyen en Releases; incluyen JavaScript, sin Metro. Se conservan paquetes, nombres y firma histórica de pruebas Expo, no Google Play. Metadatos en version.json; SHA-256 en SHA256SUMS.txt. Releases anteriores conservadas.

Código: https://github.com/julioaleiva/EnfermeroYa/commit/767cdab
