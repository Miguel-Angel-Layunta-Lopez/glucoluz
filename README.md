# GlucoLuz

**Aplicacion web progresiva (PWA) de apoyo a la diabetes tipo 1 y tipo 2**

Conteo de hidratos, calculador de bolo, panel metabolico, informes AGP, comunicacion
con el equipo sanitario y educacion terapeutica, todo en una sola app que funciona sin
conexion y guarda tus datos unicamente en tu dispositivo, ahora **cifrados por perfil de
usuario**.

[![Version](https://img.shields.io/badge/versi%C3%B3n-1.6.1-0d9488)](CHANGELOG.md)
[![Licencia](https://img.shields.io/badge/licencia-MIT-blue)](LICENSE)
[![PWA](https://img.shields.io/badge/PWA-instalable-5A0FC8)](manifest.json)
[![Sin dependencias](https://img.shields.io/badge/dependencias-0-success)](#tecnologia)

> **Aviso importante.** GlucoLuz es una herramienta de apoyo educativo. **No diagnostica,
> no prescribe y no sustituye el criterio de tu equipo sanitario.** Las funciones de
> calculo de dosis deben validarse con tu medico o educador en diabetes antes de usarlas.
> El modulo "Consulta" y la capa de acceso por perfiles estan **pendientes de validacion
> sanitaria** (ver [Marco regulatorio](#marco-regulatorio)).

---

## Indice

- [Que es GlucoLuz](#que-es-glucoluz)
- [Novedades de la 1.6](#novedades-de-la-16)
- [Acceso por perfiles y cifrado](#acceso-por-perfiles-y-cifrado)
- [Caracteristicas](#caracteristicas)
- [Ecosistema Re-Late](#ecosistema-re-late)
- [Instalacion y uso](#instalacion-y-uso)
- [Despliegue en GitHub Pages](#despliegue-en-github-pages)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Tecnologia](#tecnologia)
- [Fuentes de datos y referencias](#fuentes-de-datos-y-referencias)
- [Privacidad y RGPD](#privacidad-y-rgpd)
- [Marco regulatorio](#marco-regulatorio)
- [Hoja de ruta](#hoja-de-ruta)
- [Historial de cambios](#historial-de-cambios)
- [Autor](#autor)
- [Licencia](#licencia)

---

## Que es GlucoLuz

GlucoLuz nace de una idea sencilla: que una persona con diabetes tenga en el bolsillo una
herramienta **clara, rigurosa y sin ruido** para el dia a dia, y que su equipo sanitario
disponga de un puente de comunicacion trazable con ella.

La app se adapta al tipo de diabetes desde el primer arranque:

| | **Diabetes tipo 1** | **Diabetes tipo 2** |
|---|---|---|
| **Enfoque** | Insulina intensiva, conteo preciso | Habitos, medicacion y seguimiento |
| **Modulos** | Calculador de bolo, IOB, MCG, modo cuidador | Raciones visuales, recordatorios, panel metabolico |
| **Interfaz** | Completa, con todos los parametros | Simplificada, sin calculo de dosis |

No hay servidores, no hay cuentas remotas, no hay publicidad. **Tus datos no salen de tu
dispositivo** y, desde la version 1.6, quedan **cifrados segun quien inicie sesion**.

---

## Novedades de la 1.6

1. **Pantalla de acceso con roles**: paciente, facultativo, enfermeria y administracion.
   Cada usuario tiene su propia **boveda de datos cifrada** en el dispositivo.
2. **Modo demo**: entra sin contrasena para evaluar el funcionamiento de la app sin tocar
   los datos reales (caja de pruebas aislada).
3. **Pestana "Consulta"**: equipo sanitario, mensajes e informes por correo o WhatsApp,
   pautas por rol, videovisita mediante la plataforma del centro y registro local de
   intercambios.
4. **Enlaces al ecosistema Re-Late** integrados en Comidas, Salud y Consejos.
5. **Despliegue sin Jekyll** (`.nojekyll`): la PWA se sirve tal cual, mas rapida y sin
   fallos de codificacion.

---

## Acceso por perfiles y cifrado

- **Cifrado en reposo**: los datos de cada perfil se guardan como un unico bloque cifrado
  con AES-256-GCM. La clave se deriva de la contrasena con PBKDF2-SHA256 (150.000
  iteraciones y sal aleatoria por cuenta). La contrasena **nunca** se almacena.
- **Sesion viva**: mientras la pestana esta abierta, los datos en claro residen en
  `sessionStorage` y desaparecen al cerrarla. Al reabrir, se pide la contrasena de nuevo.
- **Auto-bloqueo** tras 15 minutos de inactividad.
- **Migracion**: la primera cuenta creada absorbe automaticamente los datos anteriores
  (hasta entonces en claro) a su boveda cifrada.
- **Separacion real**: un perfil medico no ve las glucemias del perfil paciente, y cada
  perfil gestiona su propio equipo de contacto, pautas y registro de mensajes.

### Limitaciones declaradas (transparencia)

- La contrasena olvidada **no tiene recuperacion**: sin respaldo exportado, los datos de
  ese perfil se pierden.
- Es una capa de confidencialidad **a nivel de dispositivo**: protege el almacenamiento
  local, no la red (que no existe) ni un navegador comprometido.
- No sustituye una autenticacion certificada ni un sistema de informacion clinica. Para
  uso asistencial real se requiere backend validado, identidad federada y cumplimiento
  MDR/RGPD (ver [Marco regulatorio](#marco-regulatorio)).

---

## Caracteristicas

### Alimentacion y conteo de hidratos
- Base local de **mas de 160 alimentos** con hidratos, indice glucemico (IG) y racion
  habitual, adaptada a productos de consumo habitual en Espana.
- Buscador con filtros por categoria y **calculo automatico de hidratos, carga glucemica
  e IG medio** de la comida.
- **Escaner real de codigos de barras** con la camara: lee el EAN del producto y consulta
  **Open Food Facts** para obtener hidratos, azucares, grasas, sal, fibra, Nutri-Score y
  grupo NOVA.
- Los productos escaneados se guardan en la categoria **"Mis alimentos"**.
- **Comidas frecuentes**: guarda una combinacion de alimentos y recargala con un toque.

### Calculo de insulina (DT1)
- Calculador de bolo con **ratio insulina/hidratos por franja horaria**, factor de
  sensibilidad, glucemia objetivo e **insulina activa (IOB)**.
- **Bloqueado por defecto** hasta que el usuario confirma que ha validado los parametros
  con su equipo sanitario.
- Advertencias automaticas ante hipoglucemia y ante dosis elevadas.

### Monitorizacion y analisis
- **Tiempo en rango (TIR)**, GMI, coeficiente de variacion y desglose por rangos.
- **Grafica AGP** (Perfil Ambulatorio de Glucosa) con percentiles 5, 25, 50, 75 y 95.
- Grafica de las **ultimas 24 horas** con marcadores de eventos.
- **Informe PDF** listo para llevar a consulta, con datos del paciente, metricas y AGP.

### Panel metabolico (pestana Salud)
- **Semaforo de control**: glucemia media, GMI, TIR, peso, perimetro abdominal, tension
  arterial y actividad fisica, con objetivos personalizables.
- **IMC** con clasificacion y barra de progreso.
- Graficas de **evolucion del peso** y de **tension arterial** a 90 dias.
- **Glucemia media por momento del dia** (ayunas, preprandial, postprandial, aleatoria).
- **Cribado de complicaciones**: fondo de ojo, microalbuminuria, exploracion del pie y
  perfil lipidico, con recordatorio anual.
- **Adherencia a la medicacion** de los ultimos 7 dias.
- Infografia del **plato saludable**.

### Educacion y fuentes oficiales (pestana Consejos)
- **8 pilldoras educativas**: metodo del plato, indice y carga glucemica,
  hipoglucemias, hiperglucemias y cetonas, ejercicio, dias de enfermedad, cuidado de los
  pies y etiquetado nutricional (semaforo UE 1924/2006).
- Enlaces a fuentes verificadas y al ecosistema Re-Late.

### Consulta (pestana nueva, pendiente de validacion)
- **Tu equipo**: directorio local de facultativo, enfermeria y administracion.
- **Mensaje o informe**: redaccion con plantillas (revision de pautas, envio de informe,
  hipoglucemias, solicitud de cita) y envio por el gestor propio del usuario
  (correo electronico o WhatsApp). GlucoLuz no intermedia el envio.
- **Pautas del equipo**: el profesional redacta y marca como enviada; el paciente la
  consulta en modo lectura (en el mismo dispositivo; el intercambio entre dispositivos
  se realiza a traves del canal elegido).
- **Videovisita**: acceso al enlace de la plataforma que indique el centro.
- **Registro de intercambios**: trazabilidad local de que se envio, a quien y cuando.
- Avisos permanentes de que el canal debe contar con el consentimiento del centro y de
  que la funcion esta pendiente de validacion sanitaria.
  - **Consulta**: comunicacion con tu equipo sanitario (mensajes, informes,
  pautas, videovisita). Pendiente de validacion clinica.
- **Acceso por perfiles**: usuario/contrasena con roles y datos cifrados
  localmente (AES-256-GCM) por usuario. Sin recuperacion de contrasena.
- **Modo demo**: entorno de pruebas aislado.


---

## Ecosistema Re-Late

Aplicaciones complementarias del mismo autor, todas locales, gratuitas e instalables:

| App | Para que sirve | Enlace |
|---|---|---|
| Nutricion Saludable | Registro de comidas, recetario cardiosaludable y seguimiento de tension, pulso y peso | https://miguel-angel-layunta-lopez.github.io/re-late-nutricion/ |
| Aprende a comprar sano | Escaner de etiquetas y diagnostico de la cesta segun perfil (diabetes, celiaquia, cardiopatia) | https://miguel-angel-layunta-lopez.github.io/re-late-compra/ |
| Riesgo Cardiovascular | Calculadora de riesgo cardiovascular | https://miguel-angel-layunta-lopez.github.io/re-late/ |
| Ejercicio Saludable | Sesiones de ejercicio, zonas de frecuencia cardiaca y consejos cardiovasculares | https://miguel-angel-layunta-lopez.github.io/re-late-ejercicio/ |

GlucoLuz enlaza a estas apps desde sus pestanas (Comidas, Salud y Consejos) con la misma
advertencia: **pendientes de validacion clinica**.

---

## Instalacion y uso

1. Abre https://miguel-angel-layunta-lopez.github.io/glucoluz/ en Chrome, Edge o Safari.
2. Crea la cuenta del dispositivo (nombre, usuario, contrasena y rol). Se recomienda
   respaldar los datos con la exportacion de la app antes de probar funciones nuevas.
3. Instala la PWA: menu del navegador -> "Instalar aplicacion" / "Anadir a pantalla de
   inicio". Funciona despues sin conexion.
4. Para evaluar la app sin crear cuentas, usa el boton **Modo demo** de la pantalla de
   acceso.

> **Atencion**: la contrasena no se puede recuperar. Guardala en un gestor de contrasenas.

---

## Despliegue en GitHub Pages

- La publicacion usa el despliegue clasico desde la rama `main`.
- El archivo **`.nojekyll`** (vacio, en la raiz) desactiva el procesado Jekyll: la PWA se
  sirve tal cual. Esto evita errores de codificacion al renderizar los `.md` y acorta el
  build.
- Tras cada push a `main`, la pestana **Actions** ("pages build and deployment") debe
  terminar en verde; si falla, el sitio publicado NO se actualiza.
- El service worker (`sw.js`) se actualiza subiendo su constante `VERSION` en cada
  release.

---

## Estructura del proyecto

```
glucoluz/
|- index.html                  App completa (HTML + CSS + JS en un unico archivo)
|- consulta.js                 Modulo v1.6: acceso por roles, boveda cifrada,
|                              pestana Consulta y enlaces Re-Late
|- manifest.json               Manifiesto PWA
|- sw.js                       Service worker (precache del shell + network-first)
|- .nojekyll                   Desactiva Jekyll en Pages
|- package.json                Metadatos y version
|- CHANGELOG.md                Historial de cambios
|- PRIVACY.md                  Politica de privacidad
|- DISCLAIMER.md               Aviso legal y exencion de responsabilidad
|- LICENSE                     Licencia MIT
|- .github/workflows/          (opcional) pipeline de despliegue
|- icons/                      Iconos de la app
```

---

## Tecnologia

- HTML, CSS y JavaScript puros. **Sin frameworks ni dependencias de compilacion.**
- `consulta.js` se auto-inyecta en la app: anade la capa de acceso, la boveda cifrada y
  la pestana Consulta sin modificar el codigo interno de `index.html`.
- Cifrado con la Web Crypto API nativa (PBKDF2-SHA256 + AES-256-GCM).
- Open Food Facts (API publica) y ZXing desde CDN como respaldo del escaner.
- PWA instalable con service worker de estrategia app-shell.

---

## Fuentes de datos y referencias

- Base de alimentos adaptada de tablas de composicion de alimentos de uso habitual en
  Espana (BEDCA) y fichas de Open Food Facts.
- Metricas de control (TIR, GMI, IC) segun las recomendaciones internacionales de
  monitorizacion continua (consenso ATTD / ADA).
- Semaforo de etiquetado segun el Reglamento (UE) 1924/2006 (alegaciones nutricionales)
  y el Reglamento (UE) 1169/2011 (informacion alimentaria).
- Avisos de producto sanitario conforme al Reglamento (UE) 2017/745 (MDR).

---

## Privacidad y RGPD

Resumen (detalle completo en [PRIVACY.md](PRIVACY.md)):

- Sin servidores propios, sin cuentas remotas, sin analitica, sin cookies de seguimiento.
- Desde la v1.6, los datos de cada perfil permanecen **cifrados en el almacenamiento
  local** del navegador; la clave deriva de la contrasena del usuario y no se persiste.
- El modulo Consulta no transmite datos por si mismo: el envio lo realiza la aplicacion
  elegida por el usuario (correo o WhatsApp), cuyos responsables del tratamiento son los
  proveedores correspondientes. Se recomienda el canal indicado por el centro.
- El usuario es el unico controlador de su informacion y puede eliminarla por completo
  (incluida la boveda: "Eliminar usuario" o borrando los datos del navegador).

---

## Marco regulatorio

- GlucoLuz se distribuye como **software de apoyo de codigo abierto**, no como producto
  sanitario (ver [DISCLAIMER.md](DISCLAIMER.md)).
- El modulo de comunicacion con profesionales y la gestion de pautas estan **preparados
  pero pendientes de validacion**: antes de su uso asistencial exigen, como minimo,
  evaluacion clinica formal, protocolizacion de la telescripcion, verificacion de
  canales de comunicacion conformes con el RGPD y analisis de inclusion bajo el
  MDR 2017/745 (marcado CE si procede).
- Los avisos de estas limitaciones son visibles dentro de la propia aplicacion.

---

## Hoja de ruta

- [x] v1.5: escaner de codigos de barras + Open Food Facts
- [x] v1.6: acceso por roles, boveda cifrada por perfil, pestana Consulta, ecosistema
- [ ] Validacion clinica del modulo Consulta con equipo sanitario
- [ ] Exportacion/importacion cifrada de boveda (copia de seguridad portable)
- [ ] Firma de pautas y acuse de recibo local
- [ ] Sonda de integracion con bombas/MCG (estandar)
- [ ] Auditoria de cumplimiento (MDR/RGPD) previa a cualquier uso profesional real

---

## Historial de cambios

Ver [CHANGELOG.md](CHANGELOG.md).

---

## Autor

**Miguel Angel Layunta Lopez**

---

## Licencia

MIT - ver [LICENSE](LICENSE).
