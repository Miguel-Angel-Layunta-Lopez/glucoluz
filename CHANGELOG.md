/* =========================================================
 GlucoLuz · Módulo Consulta + Ecosistema Re-Late
 + Acceso por roles + BÓVEDA CIFRADA POR PERFIL
 Versión: 1.6.7-rc1  ·  Autor: Miguel Ángel Layunta López
 Licencia: MIT
### Anadido
- Manuales de usuario y tecnico (HTML autonomos, con QR y diseno de
  impresion continua) enlazados desde la pestaana Consulta.
- SECURITY.md: politica de divulgacion responsable y modelo de seguridad.
- Pestana "Consulta": equipo sanitario, mensajes/informes (correo, WhatsApp,
  copiar), plantillas, pautas por rol, videovisita por enlace externo y
  registro local de intercambios.
- Acceso con usuario/contrasena y roles (paciente, facultativo, enfermeria,
  administracion) con boveda cifrada independiente por perfil.
- Cifrado local AES-256-GCM, clave derivada por PBKDF2-SHA256 (150.000
  iteraciones). La contrasena no se almacena; sin recuperacion posible.
- Modo demo: caja de pruebas aislada, sin cifrar.
- Auto-bloqueo a los 15 minutos de inactividad y boton de bloqueo.
- Enlaces del ecosistema Re-Late integrados en sus pestanas correspondientes:
  Comidas (Nutricion y Comprar), Salud (Riesgo cardiovascular) y
  Consejos (Ejercicio).
- Modulo de inyeccion "vigilante": re-poner pestana y tarjetas tras cada
  re-render de la aplicacion.

### Cambiado
- sw.js: VERSION a v1.6.7 y consulta.js incluido en la cache de la app shell.
- sw.js: VERSION v1.6.7; los dos manuales entran en el precache (IFU
  disponible offline).
- consulta.js a 1.6.7-rc1.

### Corregido
- index.html: meta "mobile-web-app-capable" (elimina aviso de deprecacion).

### Avisos
- Funciones pendientes de validacion clinica (MDR 2017/745).
- GlucoLuz no sustituye la atencion profesional.

 INSTALACIÓN (importante el ORDEN):
 1) Guardar este archivo como  consulta.js  en la raíz del repo.
 2) En index.html, colocar esta línea LO MÁS TEMPRANO POSIBLE,
    justo después de la etiqueta de apertura <body> (o en <head>),
    SIEMPRE ANTES del script principal de la app:
      <script src="consulta.js"></script>
    (Si ya la pusiste antes de </body>, MUÉVELA a esa posición:
     la capa de cifrado debe instalarse antes de que la app lea.)
 3) En sw.js: añadir './consulta.js' a APP_SHELL y subir
    VERSION a 'v1.6.1'.

 CRIPTOGRAFÍA:
 - Clave AES-GCM-256 derivada de la contraseña con
   PBKDF2-SHA256 (150 000 iteraciones, salt aleatorio por usuario).
 - La bóveda completa se guarda cifrada en localStorage.
 - La contraseña NUNCA se almacena. La clave derivada reside en
   sessionStorage solo mientras la pestaña está abierta.
 - Si olvidas la contraseña, NO HAY RECUPERACIÓN (sin respaldo
   exportado, los datos de ese perfil se pierden).

 LÍMITES DECLARADOS (no es un producto sanitario):
 - Cifrado "at rest" local: protege ante acceso físico al
   almacenamiento, no ante XSS activo ni ante el propio navegador.
 - Mientras la sesión está abierta, los datos en claro viven en
   sessionStorage (volátil). Al cerrar la pestaña desaparecen.
 - Para uso clínico real: identidad federada, backend validado,
   MDR 2017/745 y evaluación RGPD completa.
 ========================================================= */
(function () {
'use strict';

var VER = '1.6.1-rc2';
var ITER = 150000;                 /* PBKDF2-SHA256 */
var AUTO_LOCK_MIN = 15;            /* 0 = desactivar auto-bloqueo */
var K = {
auth:   'glucoluz_auth_v1',      /* público: usuarios y roles      */
sess:   'glucoluz_sess_v1',      /* público: quién está logueado   */
mirror: 'glucoluz_mirror_v1',    /* sessionStorage: datos en claro */
key:    'glucoluz_key_v1',       /* sessionStorage: clave AES      */
vault:  'glucoluz_vault_v1::',   /* localStorage: bóveda cifrada   */
demo:   'glucoluz_demo_v1'       /* localStorage: caja arena demo  */
};
/* Claves que NUNCA pasan por la bóveda (gestión global del módulo) */
function allow(k) {
return k === K.auth || k === K.sess || k === K.demo ||
       k.indexOf(K.vault) === 0;
}

/* ---------- Utilidades ---------- */
function $(s, c) { return (c || document).querySelector(s); }
function $$(s, c) { return Array.prototype.slice.call((c || document).querySelectorAll(s)); }
function esc(s) { return String(s == null ? '' : s).replace(/[&<>"']/g, function (m) {
return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[m]; }); }
function norm(t) { return (t || '').replace(/\s+/g, ' ').trim(); }
function uid() { return (crypto && crypto.randomUUID) ? crypto.randomUUID() : 'id' + Date.now() + Math.random().toString(36).slice(2, 7); }
function fmtDate(ts) { var d = new Date(ts); return d.toLocaleDateString('es-ES') + ' ' + d.toLocaleTimeString('es-ES', { hour: '2-digit', minute: '2-digit' }); }

/* Acceso directo al localStorage REAL (sin proxy), solo interno */
var real = window.localStorage;
function rLoad(k, d) { try { var v = JSON.parse(real.getItem(k)); return v == null ? d : v; } catch (e) { return d; } }
function rSave(k, v) { try { real.setItem(k, JSON.stringify(v)); } catch (e) {} }

/* ---------- Crypto ---------- */
function b64(buf) {
var a = new Uint8Array(buf), s = '', CH = 0x8000;
for (var i = 0; i < a.length; i += CH) s += String.fromCharCode.apply(null, a.subarray(i, i + CH));
return btoa(s);
}
function unb64(str) { var bin = atob(str), a = new Uint8Array(bin.length); for (var i = 0; i < bin.length; i++) a[i] = bin.charCodeAt(i); return a; }
function randBytes(n) { var a = new Uint8Array(n); crypto.getRandomValues(a); return a; }
function hasCrypto() { return !!(window.crypto && crypto.subtle); }

function deriveKey(pass, saltBytes, iter) {
return crypto.subtle.importKey('raw', new TextEncoder().encode(pass), 'PBKDF2', false, ['deriveKey'])
  .then(function (bk) {
    return crypto.subtle.deriveKey({ name: 'PBKDF2', salt: saltBytes, iterations: iter, hash: 'SHA-256' },
      bk, { name: 'AES-GCM', length: 256 }, true, ['encrypt', 'decrypt']);
  });
}
function importRawKey(bytes) {
return crypto.subtle.importKey('raw', bytes, { name: 'AES-GCM' }, true, ['encrypt', 'decrypt']);
}
function encJSON(key, obj) {
var iv = randBytes(12);
return crypto.subtle.encrypt({ name: 'AES-GCM', iv: iv }, key, new TextEncoder().encode(JSON.stringify(obj)))
  .then(function (ct) { return { v: 1, alg: 'AES-256-GCM', kdf: 'PBKDF2-SHA256', iter: ITER, iv: b64(iv), ct: b64(ct) }; });
}
function decJSON(key, blob) {
return crypto.subtle.decrypt({ name: 'AES-GCM', iv: unb64(blob.iv) }, key, unb64(blob.ct))
  .then(function (pt) { return JSON.parse(new TextDecoder().decode(pt)); });
}
function exportRaw(key) {
return crypto.subtle.exportKey('raw', key).then(function (buf) { return b64(buf); });
}

/* =========================================================
 1) SHIM DE ALMACENAMIENTO (bóveda transparente por perfil)
 ========================================================= */
var S = { key: null, mirror: null, demo: false, lastAct: Date.now(), locked: false };

function managed(k) { return !allow(k); }
function vaultKey(u) { return K.vault + String(u).toLowerCase(); }

function vget(k) { return S.mirror ? (S.mirror[k] != null ? S.mirror[k] : null) : null; }
function vset(k, v) {
S.lastAct = Date.now();
if (!S.mirror) { console.info('[GlucoLuz·Vault] Escritura ignorada (sesión bloqueada):', k); return; }
S.mirror[k] = String(v);
persist();
}
function vremove(k) { if (S.mirror) { delete S.mirror[k]; persist(); } }
function vclear() { if (S.mirror) { S.mirror = {}; persist(); } }
function vkeys() { return S.mirror ? Object.keys(S.mirror) : []; }

function persist() {
if (!S.mirror) return;
var json = JSON.stringify(S.mirror);
try {
  if (S.demo) { real.setItem(K.demo, json); return; }
  /* espejo volátil para sobrevivir a un recargo de pestaña */
  sessionStorage.setItem(K.mirror, json);
  if (S.key) {
    encJSON(S.key, S.mirror).then(function (blob) {
      real.setItem(vaultKey((getSession() || {}).u || 'anon'), JSON.stringify(blob));
    }).catch(function (e) { console.error('[GlucoLuz·Vault] fallo cifrando', e); });
  }
} catch (e) { console.error('[GlucoLuz·Vault] persist error', e); }
}

function installShim() {
if (window.__glShim) return;
window.__glShim = true;
var handler = {
  get: function (t, k) {
    if (k === 'getItem') return function (key) { key = String(key); return managed(key) ? vget(key) : t.getItem(key); };
    if (k === 'setItem') return function (key, val) { key = String(key); managed(key) ? vset(key, val) : t.setItem(key, val); };
    if (k === 'removeItem') return function (key) { key = String(key); managed(key) ? vremove(key) : t.removeItem(key); };
    if (k === 'clear') return vclear;
    if (k === 'key') return function (i) { return vkeys()[i] || null; };
    if (k === 'length') return vkeys().length;
    if (typeof k === 'string') {
      if (managed(k)) return vget(k);
      var v = t[k]; return typeof v === 'function' ? v.bind(t) : v;
    }
    return t[k];
  },
  set: function (t, k, v) { if (typeof k === 'string' && managed(k)) { vset(k, v); return true; } t[k] = v; return true; },
  has: function (t, k) { return typeof k === 'string' && managed(k) ? vget(k) !== null : k in t; },
  deleteProperty: function (t, k) { if (typeof k === 'string' && managed(k)) vremove(k); else delete t[k]; return true; }
};
try {
  Object.defineProperty(window, 'localStorage', { configurable: true, value: new Proxy(real, handler) });
  console.info('[GlucoLuz·Vault] shim Proxy activo');
} catch (e) {
  /* fallback: parchear prototipo (solo llamadas a métodos) */
  var P = Storage.prototype, gi = P.getItem, si = P.setItem, ri = P.removeItem;
  P.getItem = function (k) { return (this === real && managed(k)) ? vget(k) : gi.call(this, k); };
  P.setItem = function (k, v) { if (this === real && managed(k)) return vset(k, v); return si.call(this, k, v); };
  P.removeItem = function (k) { if (this === real && managed(k)) return vremove(k); return ri.call(this, k); };
  console.info('[GlucoLuz·Vault] shim por prototipo activo (fallback)');
}
}

/* Migración: la primera cuenta absorbe los datos en claro heredados */
function migrateLegacy(mirror) {
var moved = 0;
Object.keys(real).forEach(function (k) {
  if (allow(k)) return;
  mirror[k] = real.getItem(k);
  real.removeItem(k);
  moved++;
});
if (moved) console.info('[GlucoLuz·Vault] Migrados ' + moved + ' claves heredadas a la bóveda cifrada.');
}

/* =========================================================
 2) SESIÓN Y BLOQUEO
 ========================================================= */
function getSession() {
var s = null;
try { s = JSON.parse(sessionStorage.getItem(K.sess)); } catch (e) {}
if (!s) s = rLoad(K.sess, null);
return s;
}
function setSession(s, remember) {
var json = JSON.stringify(s);
sessionStorage.setItem(K.sess, json);
if (remember) rSave(K.sess, json); else real.removeItem(K.sess);
}
function wipeVolatile() {
sessionStorage.removeItem(K.mirror);
sessionStorage.removeItem(K.key);
S.key = null; S.mirror = null;
}
function lockNow() {
wipeVolatile();
real.removeItem(K.sess);
location.reload();
}
function startAutoLock() {
if (!AUTO_LOCK_MIN || S.demo) return;
['click', 'keydown', 'touchstart'].forEach(function (ev) {
  document.addEventListener(ev, function () { S.lastAct = Date.now(); }, { passive: true });
});
setInterval(function () {
  if (S.mirror && !S.demo && Date.now() - S.lastAct > AUTO_LOCK_MIN * 60000) lockNow();
}, 30000);
}

/* =========================================================
 3) PANTALLA DE ACCESO
 ========================================================= */
var ROLES = {
paciente:       { label: 'Paciente',       icon: '🧑',    color: '#0d9488' },
medico:         { label: 'Facultativo',    icon: '👨‍⚕️', color: '#6366f1' },
enfermera:      { label: 'Enfermería',     icon: '🩺',    color: '#0ea5e9' },
administrativo: { label: 'Administración', icon: '🗂️',    color: '#f59e0b' },
demo:           { label: 'Demo',           icon: '🎭',    color: '#64748b' }
};

function renderOverlay(prefill) {
if (getSession() && S.mirror) { removeOverlay(); return; }
var ov = $('#gl-overlay');
if (!ov) {
  ov = document.createElement('div');
  ov.id = 'gl-overlay';
  ov.setAttribute('role', 'dialog');
  ov.setAttribute('aria-modal', 'true');
  document.body.appendChild(ov);
}
var auth = rLoad(K.auth, { users: [] });
var first = auth.users.length === 0;
var html =
  '<div class="gl-box">' +
    '<div class="gl-logo">💧</div>' +
    '<h2>GlucoLuz</h2>' +
    '<p class="gl-sub">' + (first ? 'Primera configuración · crea la cuenta del dispositivo' : 'Acceso privado · datos cifrados en este dispositivo') + '</p>';

if (first) {
  html +=
    '<div class="gl-field"><label>Nombre o alias</label><input id="gl-name" class="gl-in" placeholder="p. ej., Miguel o Dra. García"></div>' +
    '<div class="gl-field"><label>Usuario</label><input id="gl-user" class="gl-in" autocomplete="username"></div>' +
    '<div class="gl-field"><label>Contraseña (mín. 6) — sin recuperación posible</label><input id="gl-pass" class="gl-in" type="password" autocomplete="new-password"></div>' +
    '<div class="gl-field"><label>Rol principal</label><select id="gl-role" class="gl-in">' +
      Object.keys(ROLES).filter(function (r) { return r !== 'demo'; }).map(function (r) {
        return '<option value="' + r + '"' + (r === 'paciente' ? ' selected' : '') + '>' + ROLES[r].icon + ' ' + ROLES[r].label + '</option>';
      }).join('') + '</select></div>' +
    '<div class="gl-err" id="gl-err"></div>' +
    '<button class="gl-btn primary" id="gl-signup" style="width:100%">Crear cuenta y cifrar mis datos</button>';
} else {
  var chips = auth.users.map(function (u) {
    return '<button class="gl-btn ghost sm" data-pick="' + esc(u.u) + '">' + (ROLES[u.role] || ROLES.demo).icon + ' ' + esc(u.name || u.u) + '</button>';
  }).join(' ');
  html +=
    (auth.users.length > 1 ? '<div class="gl-row" style="margin-bottom:10px">' + chips + '</div>' : '') +
    '<div class="gl-field"><label>Usuario</label><input id="gl-user" class="gl-in" autocomplete="username" value="' + esc(prefill || '') + '"></div>' +
    '<div class="gl-field"><label>Contraseña</label><input id="gl-pass" class="gl-in" type="password" autocomplete="current-password"></div>' +
    '<label style="font-size:12px;color:var(--muted);display:flex;gap:6px;align-items:center;margin-bottom:6px"><input type="checkbox" id="gl-rem"> Recordar usuario en este dispositivo</label>' +
    '<div class="gl-err" id="gl-err"></div>' +
    '<div class="gl-row">' +
      '<button class="gl-btn primary" id="gl-login">🔓 Desbloquear</button>' +
      '<button class="gl-btn ghost" id="gl-demo">🎭 Modo demo</button>' +
    '</div>';
}
html +=
  '<p class="gl-note">🔒 Tus datos se guardan cifrados con <b>AES-256-GCM</b> (clave derivada de tu contraseña con PBKDF2, ' +
  ITER.toLocaleString('es-ES') + ' iteraciones). La contraseña no se almacena en ningún sitio: <b>si la olvidas, no hay recuperación</b>. ' +
  'El modo demo abre una caja de pruebas aislada, sin cifrar, que no toca tus datos reales.</p>' +
  '</div>';
ov.innerHTML = html;

ov.onclick = function (e) {
  var pick = e.target.closest('[data-pick]');
  if (pick) { $('#gl-user', ov).value = pick.getAttribute('data-pick'); $('#gl-pass', ov).focus(); }
};
var on = function (id, fn) { var b = $('#' + id, ov); if (b) b.onclick = fn; };

on('gl-signup', function () {
  var name = norm($('#gl-name', ov).value), user = norm($('#gl-user', ov).value),
      pass = $('#gl-pass', ov).value, role = $('#gl-role', ov).value;
  if (!name || !user || pass.length < 6) { $('#gl-err', ov).textContent = 'Completa todos los campos (contraseña ≥ 6 caracteres).'; return; }
  if (!hasCrypto()) { $('#gl-err', ov).textContent = 'Este navegador no permite cifrado (necesita HTTPS).'; return; }
  $('#gl-signup', ov).textContent = 'Cifrando…';
  var salt = randBytes(16);
  deriveKey(pass, salt, ITER).then(function (key) {
    var mirror = {};
    migrateLegacy(mirror);
    return encJSON(key, mirror).then(function (blob) {
      real.setItem(vaultKey(user), JSON.stringify(blob));
      var a = rLoad(K.auth, { users: [] });
      a.users.push({ u: user, name: name, role: role, salt: b64(salt), iter: ITER, enc: 'aes-256-gcm', created: Date.now() });
      rSave(K.auth, a);
      setSession({ u: user, name: name, role: role, demo: false }, true);
      return exportRaw(key).then(function (kb) {
        sessionStorage.setItem(K.key, kb);
        sessionStorage.setItem(K.mirror, JSON.stringify(mirror));
        location.reload();
      });
    });
  }).catch(function (e) { $('#gl-err', ov).textContent = 'Error: ' + e.message; });
});

on('gl-login', function () {
  var user = norm($('#gl-user', ov).value), pass = $('#gl-pass', ov).value;
  var a = rLoad(K.auth, { users: [] });
  var u = a.users.filter(function (x) { return x.u.toLowerCase() === user.toLowerCase(); })[0];
  if (!u) { $('#gl-err', ov).textContent = 'Usuario no registrado.'; return; }
  if (!hasCrypto()) { $('#gl-err', ov).textContent = 'Este navegador no permite cifrado (necesita HTTPS).'; return; }
  $('#gl-login', ov).textContent = 'Descifrando…';
  var salt = u.salt ? unb64(u.salt) : new TextEncoder().encode('glucoluz-salt:' + u.u);
  deriveKey(pass, salt, u.iter || ITER).then(function (key) {
    var blobStr = real.getItem(vaultKey(u.u));
    if (!blobStr) return {};
    return decJSON(key, JSON.parse(blobStr)).then(function (m) { return { mirror: m }; });
  }).then(function (res) {
    if (res.mirror === undefined && real.getItem(vaultKey(u.u))) throw new Error('bad');
    var mirror = res.mirror || {};
    return encJSON(key, mirror).then(function (blob) {
      real.setItem(vaultKey(u.u), JSON.stringify(blob));
      setSession({ u: u.u, name: u.name, role: u.role, demo: false }, $('#gl-rem', ov).checked);
      return exportRaw(key).then(function (kb) {
        sessionStorage.setItem(K.key, kb);
        sessionStorage.setItem(K.mirror, JSON.stringify(mirror));
        location.reload();
      });
    });
  }).catch(function () {
    $('#gl-login', ov).textContent = '🔓 Desbloquear';
    $('#gl-err', ov).textContent = 'Contraseña incorrecta o bóveda no disponible.';
  });
});

on('gl-demo', function () {
  if (!real.getItem(K.demo)) real.setItem(K.demo, '{}');
  setSession({ u: 'demo', name: 'Cuenta de demostración', role: 'demo', demo: true }, false);
  location.reload();
});
}
function removeOverlay() { var ov = $('#gl-overlay'); if (ov) ov.remove(); }

/* =========================================================
 4) REFERENCIAS EXTERNAS (ecosistema Re-Late)
 ========================================================= */
var APPS = {
nutricion: { icon: '🥗', name: 'Re-Late · Nutrición Saludable',
  url: 'https://miguel-angel-layunta-lopez.github.io/re-late-nutricion/',
  desc: 'Registro de comidas, recetario cardiosaludable y seguimiento de tensión, pulso y peso.' },
compra: { icon: '🛒', name: 'Re-Late · Aprende a comprar sano',
  url: 'https://miguel-angel-layunta-lopez.github.io/re-late-compra/',
  desc: 'Escaneo de etiquetas y diagnóstico de la cesta según perfil (diabetes, celiaquía, cardiopatía).' },
riesgo: { icon: '❤️', name: 'Re-Late · Riesgo Cardiovascular',
  url: 'https://miguel-angel-layunta-lopez.github.io/re-late/',
  desc: 'Calculadora de riesgo cardiovascular para contextualizar el panel metabólico.' },
ejercicio: { icon: '🏃', name: 'Re-Late · Ejercicio Saludable',
  url: 'https://miguel-angel-layunta-lopez.github.io/re-late-ejercicio/',
  desc: 'Sesiones de ejercicio, zonas de frecuencia cardíaca y consejos cardiovasculares.' }
};
var LINKS = { Comidas: ['nutricion', 'compra'], Salud: ['riesgo'], Consejos: ['ejercicio'] };

/* =========================================================
 5) INSIGNIA DE SESIÓN + BANNER DEMO
 ========================================================= */
function injectTopbarBadge() {
var s = getSession(); if (!s) return;
if ($('#gl-user-chip')) { updateBadge(s); return; }
var target = $('.top-actions') || $('.topbar');
if (!target) return;
var chip = document.createElement('span');
chip.className = 'gl-user-chip'; chip.id = 'gl-user-chip';
var out = document.createElement('button');
out.className = 'icon-btn'; out.id = 'gl-logout'; out.title = 'Bloquear sesión'; out.textContent = '⏻';
out.onclick = lockNow;
target.insertBefore(out, target.firstChild);
target.insertBefore(chip, out);
updateBadge(s);
}
function updateBadge(s) {
var chip = $('#gl-user-chip'); if (!chip) return;
var r = ROLES[s.role] || ROLES.demo;
chip.style.background = r.color;
chip.textContent = r.icon + ' ' + (s.name || s.u) + ' · ' + r.label;
}
function renderDemoBanner() {
var s = getSession(); if (!s) return;
var main = $('main'); if (!main) return;
var old = $('#gl-demo-banner'); if (old) old.remove();
if (!s.demo) return;
var b = document.createElement('div');
b.id = 'gl-demo-banner'; b.className = 'gl-banner blue'; b.style.marginTop = '4px';
b.innerHTML = '🎭 <div><b>Modo demo (caja de arena).</b> Datos aislados y <b>sin cifrar</b>, para mostrar el funcionamiento. Sin validez clínica hasta la validación sanitaria.</div>';
main.insertBefore(b, main.firstChild);
}
function afterLogin() {
removeOverlay();
injectTopbarBadge();
renderDemoBanner();
if ($('#gl-page-consulta')) renderConsulta();
}

/* =========================================================
 6) INYECCIÓN DE PESTAÑA Y ENLACES (defensiva)
 ========================================================= */
var TAB_LABELS = ['Comidas', 'Salud', 'Consejos'];
var injected = false;
var tabButtons = {}, tabPanels = {}, navEl = null, myBtn = null, myPanel = null;

function findTabButtons() {
var els = $$('button, a'), map = {};
TAB_LABELS.forEach(function (l) {
  map[l] = els.filter(function (e) {
    var t = norm(e.textContent);
    return (t === l || (t.indexOf(l) === 0 && t.length <= l.length + 6)) && !e.closest('#gl-overlay');
  })[0];
});
return map;
}
function findPanel(label) {
var rx = { Comidas: /comid/i, Salud: /salud/i, Consejos: /consej/i }[label];
var pool = $$('main .page, main section, main [class*="page"]').filter(function (e) {
  return !e.id || e.id.indexOf('gl-') !== 0;
});
return pool.filter(function (e) { return e.id && rx.test(e.id); })[0] ||
       pool.filter(function (e) {
         var h = e.querySelector('h2, h3');
         return h && norm(h.textContent).toLowerCase().indexOf(label.toLowerCase()) >= 0;
       })[0];
}
function tryInjectTabs(attempt) {
if (injected) return;
attempt = attempt || 0;
tabButtons = findTabButtons();
var found = TAB_LABELS.filter(function (l) { return tabButtons[l]; });
if (found.length >= 2) {
  navEl = tabButtons[found[0]].parentElement;
  var g = 0;
  while (navEl && navEl.parentElement && g++ < 6) {
    if (found.every(function (l) { return navEl.contains(tabButtons[l]); })) break;
    navEl = navEl.parentElement;
  }
  var changed = true;
  while (changed) {
    changed = false;
    for (var i = 0; i < navEl.children.length; i++) {
      var c = navEl.children[i];
      if (found.every(function (l) { return c.contains(tabButtons[l]); })) { navEl = c; changed = true; break; }
    }
  }
  TAB_LABELS.forEach(function (l) { tabPanels[l] = findPanel(l); });
  if (navEl && (tabPanels.Comidas || tabPanels.Salud || tabPanels.Consejos)) {
    buildConsultaTab();
    injectEcoCards();
    injected = true;
    console.info('[GlucoLuz·Consulta] ' + VER + ' activo. Pestañas:', found.join(', '));
    return;
  }
}
if (attempt < 8) setTimeout(function () { tryInjectTabs(attempt + 1); }, 500);
else console.warn('[GlucoLuz·Consulta] No se detectó la barra de pestañas.');
}
function buildConsultaTab() {
var ref = tabButtons.Consejos || tabButtons.Comidas;
var refPanel = tabPanels.Consejos || tabPanels.Comidas;
myBtn = ref.cloneNode(true);
myBtn.id = 'gl-btn-consulta';
myBtn.removeAttribute('onclick'); myBtn.removeAttribute('href'); myBtn.removeAttribute('style');
myBtn.innerHTML = '<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg><span>Consulta</span>';
Array.prototype.slice.call(myBtn.attributes).forEach(function (at) {
  if (at.name.indexOf('data-') === 0 && /consej|comidas|salud/i.test(at.value)) at.value = 'consulta';
});
ref.parentNode.insertBefore(myBtn, ref.nextSibling);

var newId = 'gl-page-consulta';
if (refPanel && refPanel.id) { var nid = refPanel.id.replace(/consej|comidas|salud/i, 'consulta'); if (nid !== refPanel.id) newId = nid; }
myPanel = document.createElement('section');
myPanel.className = (refPanel ? refPanel.className : 'page') + ' gl-page';
myPanel.id = newId;
myPanel.style.display = 'none';
(refPanel ? refPanel.parentNode : $('main')).appendChild(myPanel);
myPanel.innerHTML = consultaHTML();

myBtn.addEventListener('click', function (e) { e.preventDefault(); showMine(); });
navEl.addEventListener('click', function (e) {
  var b = e.target.closest('button, a');
  if (b && b !== myBtn) setTimeout(hideMine, 0);
}, true);
if (window.MutationObserver) {
  new MutationObserver(function () {
    if (allPanels().some(function (p) { return p !== myPanel && visible(p); }) && visible(myPanel)) hideMine();
  }).observe(myPanel.parentNode, { subtree: true, attributes: true, attributeFilter: ['style', 'class'] });
}
}
function allPanels() {
var set = Object.keys(tabPanels).map(function (k) { return tabPanels[k]; }).filter(Boolean);
$$('.page', myPanel.parentNode).forEach(function (p) { if (set.indexOf(p) < 0) set.push(p); });
return set;
}
function visible(el) { return el && getComputedStyle(el).display !== 'none'; }
function detectActiveClass() {
var counts = {};
Object.keys(tabButtons).forEach(function (l) {
  var b = tabButtons[l]; if (!b) return;
  Array.prototype.slice.call(b.classList).forEach(function (c) { if (c.indexOf('gl-') !== 0) counts[c] = (counts[c] || 0) + 1; });
});
for (var c in counts) if (counts[c] === 1) return c;
return null;
}
function showMine() {
allPanels().forEach(function (p) { if (p !== myPanel) p.style.display = 'none'; });
myPanel.style.display = 'flex';
var ac = detectActiveClass();
Object.keys(tabButtons).forEach(function (l) { if (tabButtons[l] && ac) tabButtons[l].classList.remove(ac); });
if (ac) myBtn.classList.add(ac);
myBtn.classList.add('gl-tab-active');
renderConsulta();
window.scrollTo({ top: 0, behavior: 'smooth' });
}
function hideMine() {
if (!myPanel) return;
myPanel.style.display = 'none';
myBtn.classList.remove('gl-tab-active');
var ac = detectActiveClass(); if (ac) myBtn.classList.remove(ac);
}
function injectEcoCards() {
Object.keys(LINKS).forEach(function (label) {
  var panel = tabPanels[label];
  if (!panel || panel.querySelector('.gl-eco')) return;
  var card = document.createElement('div');
  card.className = 'gl-card gl-eco';
  card.innerHTML = ecoCardHTML(LINKS[label]);
  var header = panel.querySelector('.page-h');
  if (header) header.insertAdjacentElement('afterend', card);
  else panel.insertBefore(card, panel.firstChild);
});
}
function ecoCardHTML(keys) {
return '<div class="gl-hd"><h3>🔗 Ecosistema Re-Late</h3><span class="gl-chip">apps complementarias</span></div>' +
  '<div class="gl-links">' + keys.map(function (k) {
    var a = APPS[k];
    return '<a class="gl-link" href="' + a.url + '" target="_blank" rel="noopener"><span class="ic">' + a.icon + '</span>' +
      '<span><span class="nm">' + a.name + '</span><br><span class="ds">' + a.desc + '</span></span><span class="ar">↗</span></a>';
  }).join('') + '</div>' +
  '<p class="gl-note">Del mismo autor, con datos locales y <b>pendientes de validación clínica</b>. No sustituyen la indicación de tu equipo sanitario.</p>';
}

/* =========================================================
 7) PESTAÑA "CONSULTA"
 ========================================================= */
function cData() {
var d = null;
try { d = JSON.parse(vget('glucoluz_consulta_v1') || 'null'); } catch (e) {}
if (!d) d = { team: [], log: [], pautas: [], video: '' };
return d;
}
function cSave(d) { vset('glucoluz_consulta_v1', JSON.stringify(d)); }

function consultaHTML() {
return '' +
'<div class="page-h"><h2>🩹 Consulta</h2><p>Comunicación con tu equipo sanitario · informes, pautas y videovisita</p></div>' +
'<div class="gl-banner amber">⚠️ <div><b>Módulo en fase de preparación para validación sanitaria.</b> GlucoLuz no tiene servidores: los mensajes se redactan aquí y se envían por tu propio gestor de correo o WhatsApp, quedando registrados solo en este dispositivo y <b>cifrados por perfil</b>. Antes del uso clínico deben validarse canal, protocolo y cumplimiento del Reglamento (UE) 2017/745 (MDR) y del RGPD.</div></div>' +

'<div class="gl-card"><div class="gl-hd"><h3>🔐 Sesión y datos cifrados</h3><span class="gl-chip" id="gl-enc-state">…</span></div>' +
  '<div id="gl-enc-info" class="gl-note" style="margin:0 0 10px"></div>' +
  '<div class="gl-row">' +
    '<button class="gl-btn ghost sm" id="gl-chpass">🔁 Cambiar contraseña</button>' +
    '<button class="gl-btn danger sm" id="gl-lock">🔒 Bloquear ahora</button>' +
  '</div>' +
'</div>' +

'<div class="gl-card"><div class="gl-hd"><h3>👥 Tu equipo</h3><button class="gl-btn ghost sm" id="gl-add-team">+ Añadir</button></div>' +
  '<div id="gl-team-form" style="display:none">' +
    '<div class="gl-field"><label>Nombre</label><input id="gl-t-name" class="gl-in" placeholder="p. ej., Dra. García"></div>' +
    '<div class="gl-field"><label>Perfil</label><select id="gl-t-role" class="gl-in"><option value="medico">Facultativo</option><option value="enfermera">Enfermería</option><option value="administrativo">Administración</option><option value="paciente">Otro</option></select></div>' +
    '<div class="gl-field"><label>E-mail</label><input id="gl-t-mail" class="gl-in" type="email" placeholder="correo@ejemplo.es"></div>' +
    '<div class="gl-field"><label>Teléfono (con prefijo, p. ej. +34)</label><input id="gl-t-tel" class="gl-in" type="tel" placeholder="+34 600 000 000"></div>' +
    '<div class="gl-row"><button class="gl-btn primary sm" id="gl-t-save">Guardar contacto</button><button class="gl-btn ghost sm" id="gl-t-cancel">Cancelar</button></div>' +
  '</div>' +
  '<div id="gl-team-list"></div>' +
'</div>' +

'<div class="gl-card"><div class="gl-hd"><h3>✉️ Mensaje o informe</h3></div>' +
  '<div class="gl-field"><label>Para</label><select id="gl-m-to" class="gl-in"></select></div>' +
  '<div class="gl-field"><label>Asunto / motivo</label><input id="gl-m-sub" class="gl-in" placeholder="p. ej., Revisión de pauta de insulina"></div>' +
  '<div class="gl-field"><label>Mensaje</label><textarea id="gl-m-txt" class="gl-in" placeholder="Describe tu consulta o la información que quieras compartir..."></textarea></div>' +
  '<div class="gl-field"><label>Plantillas</label><select id="gl-m-tpl" class="gl-in"><option value="">— Elegir plantilla —</option>' +
    '<option value="revision">Solicitud de revisión de pautas</option><option value="informe">Envío del informe AGP / PDF</option>' +
    '<option value="hipo">Registro de hipoglucemias</option><option value="cita">Solicitud de cita / videovisita</option></select></div>' +
  '<div class="gl-row">' +
    '<button class="gl-btn primary sm" id="gl-m-mail">✉️ E-mail</button>' +
    '<button class="gl-btn sm" id="gl-m-wa" style="background:#25D366;color:#fff">💬 WhatsApp</button>' +
    '<button class="gl-btn ghost sm" id="gl-m-copy">📋 Copiar</button>' +
  '</div>' +
  '<p class="gl-note">📎 Adjunta el informe generándolo antes en <b>Salud → Informe PDF</b>. ⚠️ El e-mail ordinario y WhatsApp <b>no son canales cifrados de extremo a extremo para datos de salud</b>: úsalos solo con el consentimiento de tu centro, o mediante el portal de paciente oficial cuando exista.</p>' +
  '<div class="gl-sec-title">Registro de intercambios</div><div id="gl-log-list"></div>' +
'</div>' +

'<div class="gl-card"><div class="gl-hd"><h3>📋 Pautas del equipo sanitario</h3><span class="gl-chip" id="gl-pautas-mode"></span></div>' +
  '<div id="gl-pautas-edit" style="display:none">' +
    '<div class="gl-field"><label>Título de la pauta</label><input id="gl-p-title" class="gl-in" placeholder="p. ej., Ajuste de ratio en cena"></div>' +
    '<div class="gl-field"><label>Contenido</label><textarea id="gl-p-txt" class="gl-in" placeholder="Indicaciones, vigencia, próximos controles..."></textarea></div>' +
    '<div class="gl-row"><button class="gl-btn primary sm" id="gl-p-save">Guardar pauta</button></div>' +
  '</div>' +
  '<div id="gl-pautas-list"></div>' +
'</div>' +

'<div class="gl-card"><div class="gl-hd"><h3>🎥 Videovisita</h3></div>' +
  '<div class="gl-field"><label>Enlace de la plataforma de tu consulta</label><input id="gl-vid-url" class="gl-in" type="url" placeholder="https://… (plataforma de tu centro)"></div>' +
  '<button class="gl-btn primary sm" id="gl-vid-open">Abrir videovisita</button>' +
  '<p class="gl-note">GlucoLuz <b>no aloja videollamadas</b>: abre la plataforma que indique tu equipo, que debe cumplir RGPD y disponer de cifrado. La telescripción sanitaria requiere protocolo validado por el centro.</p>' +
'</div>' +

'<div class="gl-card"><div class="gl-hd"><h3>🗝️ Usuarios de este dispositivo</h3></div>' +
  '<div id="gl-users-list"></div>' +
  '<div class="gl-row" style="margin-top:8px"><button class="gl-btn ghost sm" id="gl-add-user">+ Añadir usuario</button><button class="gl-btn danger sm" id="gl-logout2">Bloquear y cambiar de usuario</button></div>' +
  '<p class="gl-note">Cada usuario tiene su <b>bóveda cifrada independiente</b>: sus datos de la app, su equipo de contacto y sus pautas no se comparten con los demás perfiles. Si se borra el navegador, se pierden las bóvedas: exporta los informes que necesites conservar.</p>' +
'</div>' +

'<div class="gl-card"><div class="gl-hd"><h3>🔗 Ecosistema Re-Late</h3></div><div class="gl-links">' +
  Object.keys(APPS).map(function (k) {
    var a = APPS[k];
    return '<a class="gl-link" href="' + a.url + '" target="_blank" rel="noopener"><span class="ic">' + a.icon + '</span><span><span class="nm">' + a.name + '</span><br><span class="ds">' + a.desc + '</span></span><span class="ar">↗</span></a>';
  }).join('') + '</div></div>' +

'<div class="gl-card"><h3>⚖️ Límites y avisos</h3><p class="gl-note" style="margin-top:6px">' +
  '• GlucoLuz es una herramienta de apoyo educativo: <b>no diagnostica, no prescribe y no sustituye el criterio profesional</b>.<br>' +
  '• Las pautas enviadas por este módulo son <b>borradores de comunicación</b>: su validez clínica exige confirmación por el canal oficial del centro.<br>' +
  '• El cifrado local protege el almacenamiento del dispositivo; no sustituye una autenticación certificada ni un canal clínico seguro.<br>' +
  '• Función pendiente de validación sanitaria (MDR 2017/745) antes de su uso como producto sanitario.</p>' +
'</div>';
}

var TPL = {
revision: { s: 'Solicitud de revisión de pautas', b: 'Hola:\n\nQuería solicitar la revisión de mis parámetros de tratamiento (ratio insulina/hidratos, factor de sensibilidad y objetivo de glucemia).\n\nÚltimas métricas registradas en GlucoLuz: [copiar de la pestaña Salud].\n\nGracias y un saludo.' },
informe: { s: 'Envío de informe GlucoLuz', b: 'Hola:\n\nAdjunto el informe PDF generado por GlucoLuz para su revisión en la próxima consulta.\n\nQuedo a disposición para cualquier aclaración.\n\nUn saludo.' },
hipo: { s: 'Registro de hipoglucemias', b: 'Hola:\n\nEn los últimos días he registrado episodios de hipoglucemia:\n\n• [fecha, hora, mg/dL, posible causa]\n\n¿Debo ajustar algo de la pauta?\n\nGracias.' },
cita: { s: 'Solicitud de cita o videovisita', b: 'Hola:\n\nSolicito cita (presencial o videovisita) para revisar el control metabólico.\n\nHorarios de preferencia: [mañana/tarde].\n\nGracias.' }
};

function renderConsulta() {
if (!myPanel) return;
var s = getSession(); if (!s) return;
var enc = $('#gl-enc-state', myPanel), info = $('#gl-enc-info', myPanel);
if (s.demo) {
  enc.textContent = '⚠️ demo · sin cifrar'; enc.style.borderColor = 'var(--high)';
  info.innerHTML = 'Caja de pruebas aislada. Los datos del modo demo no se mezclan con las bóvedas reales.';
} else {
  enc.textContent = '🔒 AES-256-GCM activo'; enc.style.borderColor = 'var(--brand)';
  info.innerHTML = 'Perfil <b>' + esc(s.name || s.u) + '</b> (' + (ROLES[s.role] || ROLES.demo).label +
    ') con bóveda propia cifrada (PBKDF2-SHA256, ' + ITER.toLocaleString('es-ES') + ' iteraciones). ' +
    (AUTO_LOCK_MIN ? 'Auto-bloqueo tras ' + AUTO_LOCK_MIN + ' min de inactividad. ' : '') +
    'La clave reside en memoria de la pestaña: al cerrarla o bloquear, los datos vuelven a quedar cifrados.';
}
renderTeam(); renderMsgTo(); renderPautas(); renderLog(); renderUsers();
var v = $('#gl-vid-url', myPanel); if (v) v.value = cData().video || '';
}

function renderTeam() {
var list = $('#gl-team-list', myPanel); if (!list) return;
var team = cData().team;
list.innerHTML = team.length ? team.map(function (c) {
  var r = ROLES[c.role] || ROLES.paciente;
  return '<div class="gl-item"><div><div class="t">' + r.icon + ' ' + esc(c.name) + '</div>' +
    '<div class="s">' + r.label + (c.mail ? ' · ' + esc(c.mail) : '') + (c.tel ? ' · ' + esc(c.tel) : '') + '</div></div>' +
    '<button class="gl-btn danger sm" data-del-team="' + c.id + '">Eliminar</button></div>';
}).join('') : '<div class="gl-empty">Aún no hay contactos. Añade a tu facultativo, enfermera o administración.</div>';
}
function bindTeam() {
var form = $('#gl-team-form', myPanel);
$('#gl-add-team', myPanel).onclick = function () { form.style.display = 'block'; };
$('#gl-t-cancel', myPanel).onclick = function () { form.style.display = 'none'; };
$('#gl-t-save', myPanel).onclick = function () {
  var name = norm($('#gl-t-name', myPanel).value);
  if (!name) return alert('Indica el nombre del contacto.');
  var d = cData();
  d.team.push({ id: uid(), name: name, role: $('#gl-t-role', myPanel).value, mail: norm($('#gl-t-mail', myPanel).value), tel: norm($('#gl-t-tel', myPanel).value) });
  cSave(d); form.style.display = 'none'; renderTeam(); renderMsgTo();
  ['#gl-t-name', '#gl-t-mail', '#gl-t-tel'].forEach(function (x) { $(x, myPanel).value = ''; });
};
}
function renderMsgTo() {
var sel = $('#gl-m-to', myPanel); if (!sel) return;
var team = cData().team;
sel.innerHTML = team.length ? team.map(function (c) { return '<option value="' + c.id + '">' + esc(c.name) + '</option>'; }).join('')
  : '<option value="">(sin contactos: añade primero tu equipo)</option>';
}
function composeText() {
var sub = norm($('#gl-m-sub', myPanel).value), txt = $('#gl-m-txt', myPanel).value;
return (sub ? sub + '\n\n' : '') + txt + '\n\n—\nEnviado desde GlucoLuz v' + VER + ' · Herramienta de apoyo. No sustituye la valoración de tu equipo sanitario.';
}
function logMsg(channel, toName, subject) {
var d = cData();
d.log.unshift({ id: uid(), ts: Date.now(), channel: channel, to: toName, subject: subject || '(sin asunto)' });
cSave(d); renderLog();
}
function renderLog() {
var list = $('#gl-log-list', myPanel); if (!list) return;
var log = cData().log;
list.innerHTML = log.length ? log.slice(0, 20).map(function (m) {
  var ic = m.channel === 'email' ? '✉️' : m.channel === 'whatsapp' ? '💬' : '📋';
  return '<div class="gl-item"><div><div class="t">' + ic + ' ' + esc(m.subject) + '</div>' +
    '<div class="s">' + esc(m.to) + ' · ' + fmtDate(m.ts) + ' · ' + m.channel + '</div></div>' +
    '<button class="gl-btn danger sm" data-del-log="' + m.id + '">✕</button></div>';
}).join('') : '<div class="gl-empty">Sin envíos registrados todavía.</div>';
}
function bindMsg() {
$('#gl-m-tpl', myPanel).onchange = function (e) {
  var t = TPL[e.target.value]; if (!t) return;
  $('#gl-m-sub', myPanel).value = t.s; $('#gl-m-txt', myPanel).value = t.b;
};
$('#gl-m-mail', myPanel).onclick = function () {
  var c = cData().team.filter(function (x) { return x.id === $('#gl-m-to', myPanel).value; })[0];
  if (!c || !c.mail) return alert('Selecciona un contacto con correo.');
  logMsg('email', c.name, $('#gl-m-sub', myPanel).value);
  location.href = 'mailto:' + encodeURIComponent(c.mail) + '?subject=' + encodeURIComponent($('#gl-m-sub', myPanel).value || 'Mensaje GlucoLuz') + '&body=' + encodeURIComponent(composeText());
};
$('#gl-m-wa', myPanel).onclick = function () {
  var c = cData().team.filter(function (x) { return x.id === $('#gl-m-to', myPanel).value; })[0];
  if (!c || !c.tel) return alert('Selecciona un contacto con teléfono.');
  logMsg('whatsapp', c.name, $('#gl-m-sub', myPanel).value);
  window.open('https://wa.me/' + c.tel.replace(/\D/g, '') + '?text=' + encodeURIComponent(composeText()), '_blank', 'noopener');
};
$('#gl-m-copy', myPanel).onclick = function () {
  var t = composeText();
  if (navigator.clipboard) navigator.clipboard.writeText(t).then(function () { alert('Mensaje copiado al portapapeles.'); });
  else { $('#gl-m-txt', myPanel).select(); document.execCommand('copy'); alert('Mensaje copiado.'); }
};
}
function isPro(s) { return s && (s.role === 'medico' || s.role === 'enfermera' || s.role === 'demo'); }
function renderPautas() {
var s = getSession(); if (!s) return;
var mode = $('#gl-pautas-mode', myPanel), edit = $('#gl-pautas-edit', myPanel);
mode.textContent = isPro(s) ? 'modo profesional' : 'solo lectura';
mode.style.borderColor = isPro(s) ? 'var(--brand)' : 'var(--line)';
edit.style.display = isPro(s) ? 'block' : 'none';
var list = $('#gl-pautas-list', myPanel);
var ps = cData().pautas;
list.innerHTML = ps.length ? ps.map(function (p) {
  return '<div class="gl-item"><div style="flex:1"><div class="t">' + esc(p.title) + '</div>' +
    '<div class="s">' + esc(p.author) + ' · ' + fmtDate(p.ts) + ' · ' + (p.sent ? 'enviada' : 'borrador') + '</div>' +
    '<div class="s" style="white-space:pre-wrap;margin-top:4px">' + esc(p.text) + '</div></div>' +
    '<div style="display:flex;flex-direction:column;gap:6px">' +
    '<button class="gl-btn ghost sm" data-send-pauta="' + p.id + '">✉️ Preparar envío</button>' +
    (isPro(s) ? '<button class="gl-btn danger sm" data-del-pauta="' + p.id + '">Eliminar</button>' : '') +
    '</div></div>';
}).join('') : '<div class="gl-empty">Sin pautas registradas.</div>';
}
function bindPautas() {
$('#gl-p-save', myPanel).onclick = function () {
  var s = getSession(), t = norm($('#gl-p-title', myPanel).value), x = $('#gl-p-txt', myPanel).value;
  if (!t || !x) return alert('Completa título y contenido.');
  var d = cData();
  d.pautas.unshift({ id: uid(), ts: Date.now(), title: t, text: x, author: (s.name || s.u) + ' (' + (ROLES[s.role] || ROLES.demo).label + ')', sent: false });
  cSave(d); $('#gl-p-title', myPanel).value = ''; $('#gl-p-txt', myPanel).value = ''; renderPautas();
};
}
function bindVideo() {
$('#gl-vid-url', myPanel).onchange = function (e) { var d = cData(); d.video = norm(e.target.value); cSave(d); };
$('#gl-vid-open', myPanel).onclick = function () {
  var u = norm($('#gl-vid-url', myPanel).value);
  if (!/^https?:\/\//i.test(u)) return alert('Introduce primero el enlace facilitado por tu consulta.');
  window.open(u, '_blank', 'noopener');
};
}
function renderUsers() {
var list = $('#gl-users-list', myPanel); if (!list) return;
var s = getSession(), a = rLoad(K.auth, { users: [] });
list.innerHTML = a.users.length ? a.users.map(function (u) {
  var r = ROLES[u.role] || ROLES.demo;
  var hasVault = !!real.getItem(vaultKey(u.u));
  return '<div class="gl-item"><div><div class="t">' + r.icon + ' ' + esc(u.name || u.u) +
    (hasVault ? ' 🔒' : ' · <i>sin datos aún</i>') + '</div><div class="s">' + esc(u.u) + ' · ' + r.label + '</div></div>' +
    '<div style="display:flex;gap:6px">' +
    (u.u !== (s && s.u) ? '<button class="gl-btn danger sm" data-del-user="' + esc(u.u) + '">Eliminar</button>' : '') +
    '</div></div>';
}).join('') : '<div class="gl-empty">Sin usuarios registrados.</div>';
}
function bindUsers() {
$('#gl-add-user', myPanel).onclick = function () {
  var name = prompt('Nombre del usuario:'); if (!name) return;
  var user = prompt('Usuario (login):'); if (!user) return;
  var pass = prompt('Contraseña (mín. 6):'); if (!pass || pass.length < 6) return alert('Contraseña demasiado corta.');
  var role = prompt('Rol: paciente / medico / enfermera / administrativo', 'paciente');
  if (!ROLES[role]) role = 'paciente';
  if (!hasCrypto()) return alert('Este navegador no permite cifrado (HTTPS).');
  var salt = randBytes(16);
  deriveKey(pass, salt, ITER).then(function (key) {
    return encJSON(key, {}).then(function (blob) {
      real.setItem(vaultKey(user), JSON.stringify(blob));
      var a = rLoad(K.auth, { users: [] });
      if (a.users.some(function (u) { return u.u.toLowerCase() === user.toLowerCase(); })) return alert('Ese usuario ya existe.');
      a.users.push({ u: user, name: norm(name), role: role, salt: b64(salt), iter: ITER, enc: 'aes-256-gcm', created: Date.now() });
      rSave(K.auth, a); renderUsers();
      alert('Usuario creado con bóveda cifrada propia. Podrá acceder desde la pantalla de bloqueo.');
    });
  });
};
$('#gl-logout2', myPanel).onclick = lockNow;
$('#gl-lock', myPanel).onclick = lockNow;
$('#gl-chpass', myPanel).onclick = function () {
  var s = getSession(); if (!s || s.demo) return alert('Función no disponible en modo demo.');
  var oldp = prompt('Contraseña actual:'); if (!oldp) return;
  var newp = prompt('Contraseña nueva (mín. 6):'); if (!newp || newp.length < 6) return alert('Contraseña demasiado corta.');
  var a = rLoad(K.auth, { users: [] });
  var u = a.users.filter(function (x) { return x.u === s.u; })[0]; if (!u) return;
  var saltOld = unb64(u.salt), saltNew = randBytes(16);
  deriveKey(oldp, saltOld, u.iter || ITER).then(function (keyOld) {
    var blobStr = real.getItem(vaultKey(u.u));
    if (blobStr) return decJSON(keyOld, JSON.parse(blobStr)).then(function () { return true; });
    return true;
  }).then(function () {
    return deriveKey(newp, saltNew, ITER).then(function (keyNew) {
      return encJSON(keyNew, S.mirror || {}).then(function (blob) {
        real.setItem(vaultKey(u.u), JSON.stringify(blob));
        u.salt = b64(saltNew); u.iter = ITER;
        rSave(K.auth, a);
        return exportRaw(keyNew).then(function (kb) { sessionStorage.setItem(K.key, kb); });
      });
    });
  }).then(function () { alert('Contraseña cambiada y bóveda re-cifrada.'); })
    .catch(function () { alert('Contraseña actual incorrecta.'); });
};
}
function bindConsultaEvents() {
bindTeam(); bindMsg(); bindPautas(); bindVideo(); bindUsers();
myPanel.addEventListener('click', function (e) {
  var del = e.target.closest('[data-del-team]');
  if (del) { var d = cData(); d.team = d.team.filter(function (c) { return c.id !== del.getAttribute('data-del-team'); }); cSave(d); renderTeam(); renderMsgTo(); return; }
  var dl = e.target.closest('[data-del-log]');
  if (dl) { var d2 = cData(); d2.log = d2.log.filter(function (x) { return x.id !== dl.getAttribute('data-del-log'); }); cSave(d2); renderLog(); return; }
  var dp = e.target.closest('[data-del-pauta]');
  if (dp) { var d3 = cData(); d3.pautas = d3.pautas.filter(function (x) { return x.id !== dp.getAttribute('data-del-pauta'); }); cSave(d3); renderPautas(); return; }
  var sp = e.target.closest('[data-send-pauta]');
  if (sp) {
    var p = cData().pautas.filter(function (x) { return x.id === sp.getAttribute('data-send-pauta'); })[0];
    if (!p) return;
    $('#gl-m-sub', myPanel).value = 'Pauta: ' + p.title;
    $('#gl-m-txt', myPanel).value = p.text;
    var d4 = cData(); d4.pautas.forEach(function (x) { if (x.id === p.id) x.sent = true; }); cSave(d4);
    renderPautas();
    $('#gl-m-txt', myPanel).scrollIntoView({ behavior: 'smooth', block: 'center' });
    return;
  }
  var du = e.target.closest('[data-del-user]');
  if (du) {
    if (!confirm('¿Eliminar este usuario? Su bóveda cifrada se perderá definitivamente.')) return;
    var a = rLoad(K.auth, { users: [] });
    a.users = a.users.filter(function (x) { return x.u !== du.getAttribute('data-del-user'); });
    rSave(K.auth, a);
    real.removeItem(vaultKey(du.getAttribute('data-del-user')));
    renderUsers();
  }
});
}

/* =========================================================
 8) ESTILOS
 ========================================================= */
function injectCSS() {
if ($('#gl-css')) return;
var css =
'#gl-overlay{position:fixed;inset:0;z-index:9999;background:color-mix(in srgb,var(--bg) 88%,transparent);backdrop-filter:blur(10px);display:grid;place-items:center;padding:20px}' +
'.gl-box{width:100%;max-width:400px;background:var(--card);border:1px solid var(--line);border-radius:22px;padding:26px;box-shadow:var(--shadow);animation:glfade .3s ease}' +
'@keyframes glfade{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}' +
'.gl-logo{width:56px;height:56px;border-radius:18px;display:grid;place-items:center;margin:0 auto 12px;font-size:26px;background:linear-gradient(140deg,#14b8a6,#0f766e);color:#fff;box-shadow:0 8px 20px -8px rgba(13,148,136,.8)}' +
'.gl-box h2{text-align:center;font-size:20px;margin:0}' +
'.gl-box .gl-sub{text-align:center;font-size:12px;color:var(--muted);margin:4px 0 18px}' +
'.gl-field{margin-bottom:12px}.gl-field label{display:block;font-size:12px;font-weight:600;color:var(--muted);margin-bottom:4px}' +
'.gl-in{width:100%;padding:11px 13px;border-radius:12px;border:1px solid var(--line);background:var(--bg);outline:none;color:var(--ink)}' +
'.gl-in:focus{border-color:var(--brand)}textarea.gl-in{min-height:84px;resize:vertical}' +
'.gl-btn{display:inline-flex;align-items:center;justify-content:center;gap:6px;padding:11px 16px;border-radius:13px;font-weight:700;font-size:14px;border:1px solid transparent;transition:.15s;cursor:pointer;background:var(--bg);color:var(--ink)}' +
'.gl-btn:active{transform:scale(.97)}.gl-btn.primary{background:var(--brand);color:#fff}' +
'.gl-btn.ghost{background:var(--bg);border-color:var(--line)}.gl-btn.sm{padding:7px 11px;font-size:12px;border-radius:10px}' +
'.gl-btn.danger{background:transparent;border-color:var(--low);color:var(--low)}' +
'.gl-row{display:flex;gap:8px;flex-wrap:wrap}.gl-row>*{flex:1}' +
'.gl-err{color:var(--low);font-size:12px;min-height:16px;margin:6px 0}' +
'.gl-note{font-size:11px;color:var(--muted);margin-top:10px;line-height:1.45}' +
'.gl-banner{display:flex;gap:10px;align-items:flex-start;padding:12px 14px;border-radius:14px;font-size:12.5px;line-height:1.5;margin-bottom:12px}' +
'.gl-banner.amber{background:color-mix(in srgb,var(--high) 14%,var(--card));border:1px solid var(--high)}' +
'.gl-banner.blue{background:color-mix(in srgb,var(--accent) 12%,var(--card));border:1px solid var(--accent)}' +
'.gl-chip{display:inline-flex;align-items:center;gap:5px;padding:4px 10px;border-radius:999px;font-size:11px;font-weight:700;border:1px solid var(--line);background:var(--card)}' +
'.gl-card{background:var(--card);border:1px solid var(--line);border-radius:var(--r);padding:16px;box-shadow:var(--shadow);margin-bottom:14px}' +
'.gl-card h3{font-size:16px;margin-bottom:2px}' +
'.gl-card .gl-hd{display:flex;align-items:center;justify-content:space-between;gap:8px;margin-bottom:8px}' +
'.gl-item{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:10px 0;border-bottom:1px solid var(--line)}' +
'.gl-item:last-child{border-bottom:0}' +
'.gl-item .t{font-size:13.5px;font-weight:600}.gl-item .s{font-size:11.5px;color:var(--muted)}' +
'.gl-links{display:flex;flex-direction:column;gap:8px}' +
'.gl-link{display:flex;gap:12px;align-items:center;text-decoration:none;padding:11px;border:1px solid var(--line);border-radius:14px;background:var(--bg);transition:.15s;color:var(--ink)}' +
'.gl-link:hover{border-color:var(--brand)}' +
'.gl-link .ic{font-size:22px}.gl-link .nm{font-size:13.5px;font-weight:700}.gl-link .ds{font-size:11.5px;color:var(--muted)}.gl-link .ar{margin-left:auto;color:var(--muted)}' +
'.gl-sec-title{font-size:12px;font-weight:800;letter-spacing:.06em;text-transform:uppercase;color:var(--muted);margin:18px 0 8px}' +
'.gl-empty{font-size:12.5px;color:var(--muted);padding:10px 0}' +
'.gl-user-chip{display:inline-flex;align-items:center;gap:6px;padding:5px 10px;border-radius:999px;font-size:11.5px;font-weight:700;color:#fff}' +
'@media (max-width:480px){.gl-box{padding:20px}}';
var st = document.createElement('style'); st.id = 'gl-css'; st.textContent = css;
document.head.appendChild(st);
}

/* =========================================================
 9) ARRANQUE
 ========================================================= */
function boot() {
injectCSS();
installShim();
var s = getSession();
if (s && !s.demo && hasCrypto()) {
  var m = sessionStorage.getItem(K.mirror), kb = sessionStorage.getItem(K.key);
  if (m && kb) {
    /* sesión viva en esta pestaña: restaurar sin pedir contraseña */
    S.mirror = JSON.parse(m);
    importRawKey(unb64(kb)).then(function (key) {
      S.key = key;
      startAutoLock();
      afterLogin();
    });
  } else {
    renderOverlay(s.u); /* pestaña nueva: pedir contraseña otra vez */
  }
} else if (s && s.demo) {
  S.mirror = rLoad(K.demo, {});
  S.demo = true;
  afterLogin();
} else {
  renderOverlay();
}
tryInjectTabs(0);
window.addEventListener('pagehide', persist);
document.addEventListener('visibilitychange', function () { if (document.hidden) persist(); });
}
if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', boot);
else boot();

/* API mínima para depuración */
window.GlucoLuzConsulta = {
version: VER,
locked: function () { return !S.mirror; },
isDemo: function () { return S.demo; },
lock: lockNow,
vaultKeys: function () { return vkeys(); }
};
})();