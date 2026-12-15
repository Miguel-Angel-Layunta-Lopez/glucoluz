# Politicas de seguridad - GlucoLuz

Ultima actualizacion: 2026-12-15 (app 1.6.7)

## Versiones soportadas

| Version | Soportada |
|---------|-----------|
| 1.6.x   | SI        |
| < 1.6   | NO (sin parches; datos locales no se migran) |

## Como reportar una vulnerabilidad

1. Usa **GitHub Private Vulnerability Reporting**: pestana "Security" del
   repositorio -> "Report a vulnerability".
2. Alternativa: correo a [SUSTITUIR-POR-TU-EMAIL] (cifrado disponible bajo
   peticion).
3. **No abras un issue publico** ni comentes el fallo en foros hasta que se
   coordine la correccion.

Compromiso de respuesta:
- Acuse de recibo: 5 dias habiles.
- Evaluacion y plan: 30 dias habiles.
- Credito en el changelog si lo deseas (divulgacion coordinada).

## Modelo de seguridad

GlucoLuz es una PWA **sin servidores**: no existe backend, API, analitica ni
cesion de datos. La superficie de ataque es el dispositivo y el navegador.

Protecciones implementadas:
- Datos cifrados por perfil: AES-256-GCM; clave derivada de la contrasena
  con PBKDF2-HMAC-SHA256 (150.000 iteraciones, salt aleatorio 16 B).
- La contrasena no se almacena ni se envia a ningun destino.
- Clave y espejo en claro solo en sessionStorage: mueren al cerrar la
  pestana. Persistencia cifrada automatica en pagehide/visibilitychange.
- Auto-bloqueo a los 15 minutos de inactividad.
- Escape de HTML en todo contenido dinamico (prevencion XSS en render por
  innerHTML).
- HTTPS obligatorio (GitHub Pages): requisito para crypto.subtle y camara.
- Enlaces externos con rel="noopener"; sin ejecucion de codigo remoto.

## Limitaciones conocidas (documentadas, no son reportes nuevos)

- PBKDF2 a 150.000 iteraciones (OWASP recomienda >= 600.000): mejora
  planificada con re-cifrado progresivo.
- Autenticacion local simple: sin MFA, sin registro de intentos, sin
  revocacion remota. No equivale a autenticacion certificada.
- Sin recuperacion de contrasena: por diseno, la perdida = perdida de la
  boveda (mitigacion: exportaciones JSON del usuario).
- El envio por correo/WhatsApp saca los datos del dispositivo bajo la
  politica del canal: advertido en la app; no es canal clinico seguro.
- Un dispositivo comprometido por malware con permisos del navegador esta
  fuera del alcance del cifrado en reposo.
- Modo demo: caja aislada SIN cifrar, por diseno (no usar datos reales).

## Fuera de ambito

- Ataques fisicos al dispositivo o robo sin bloqueo de pantalla.
- Vulnerabilidades del propio navegador o extensiones de terceros.
- Repositorios de apps enlazadas (ecosistema Re-Late, Open Food Facts):
  reportar en sus proyectos respectivos.

## Nota regulatoria

La seguridad tecnica no equivale a validacion clinica. GlucoLuz esta
pendiente de validacion como producto sanitario (Reglamento UE 2017/745);
los hallazgos de seguridad se gestionan aparte del expediente clinico.
