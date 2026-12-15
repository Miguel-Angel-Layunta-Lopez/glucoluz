# Politica de privacidad - GlucoLuz

Ultima actualizacion: 2026-12-15 (v1.6.6)

## 1. Ambito y naturaleza de la app
GlucoLuz es una aplicacion web progresiva (PWA) de apoyo educativo para el
autocontrol de la diabetes, desarrollada por Miguel Angel Layunta Lopez.
NO es un producto sanitario certificado: funciones como el modulo Consulta,
el control de acceso con perfiles y los enlaces al ecosistema Re-Late estan
PENDIENTES DE VALIDACION CLINICA (Reglamento UE 2017/745 - MDR) y no
sustituyen la atencion de profesionales sanitarios ni el criterio medico.

## 2. Donde se almacenan los datos
TODO se guarda exclusivamente en el navegador del dispositivo del usuario
(localStorage / sessionStorage). GlucoLuz no tiene servidores propios, no
envia datos a terceros, no usa cookies de seguimiento ni analitica.

Datos tratados localmente:
- Registros de salud: glucemias, comidas, insulina, tension, peso, notas.
- Perfiles de acceso: nombre/alias, usuario, rol y "salt" de derivacion.
  La contrasena NUNCA se almacena en ningun formato.
- Boveda cifrada por perfil: AES-256-GCM con clave derivada por PBKDF2-SHA256
  (150.000 iteraciones).
- Claves tecnicas empleadas: glucoluz_auth_v1, glucoluz_sess_v1,
  glucoluz_mirror_v1, glucoluz_key_v1, glucoluz_vault_v1::<usuario>,
  glucoluz_demo_v1 y las claves propias de la app.

## 3. Comunicacion con el equipo sanitario (modulo Consulta)
La app REDACTA mensajes e informes en el dispositivo. El envio lo realizan
tu propio gestor de correo o WhatsApp: al pulsar "Correo" o "WhatsApp", el
contenido sale del dispositivo y pasa a regirse por la politica del canal
elegido. El correo electronico ordinario y WhatsApp NO son canales clinicos
seguros: deben usarse solo con el consentimiento de tu centro, o mediante el
portal de paciente oficial cuando exista.

## 4. Videovisita
GlucoLuz no aloja videollamadas: abre la plataforma que indique tu equipo
sanitario. Los datos tratados en esa plataforma se rigen por su propia
politica de privacidad.

## 5. Enlaces a otras aplicaciones
La app enlaza a re-late-nutricion, re-late-compra, re-late y
re-late-ejercicio (mismo autor, mismo modelo: datos solo locales, pendientes
de validacion clinica) y a la plataforma externa de videovisita que el
usuario configure.

## 6. Modo demo
El modo demo abre una caja de pruebas AISLADA, sin cifrar, pensada para
ensayar la interfaz. No debe contener datos reales de pacientes.

## 7. Eliminar los datos
Al no existir servidores, basta con borrar los datos del navegador de la app
o la opcion "Bloquear y cambiar de usuario" seguida de borrado. Los datos
cifrados son IRRECUPERABLES si olvidas la contrasena: no existe mecanismo de
recuperacion por diseno.

## 8. Menores de edad
La app esta pensada para adultos o para uso bajo supervision del tutor.
No se recaban datos de menores de forma independiente.

## 9. Limites de la seguridad
El cifrado local protege el almacenamiento del dispositivo. No equivale a
autenticacion certificada ni a un canal clinico seguro. Recomendaciones:
activar el desbloqueo del dispositivo, no usar ordenadores compartidos y
cerrar la sesion al terminar.

## 10. Cambios en esta politica
Cualquier modificacion se documentara en CHANGELOG.md y en la propia pagina.
