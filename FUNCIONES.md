# App David Adanero (copia `krea-adanero`) · ficha

- **Qué es y para quién:** app de entrenamiento personal para David Adanero (entrenador) y sus clientes: agenda, sesiones, planes, biblioteca de ejercicios y seguimiento. Titular: el cliente, David Adanero (nombre comercial «David Adanero · Personal Trainer»); la hace KREAVANCE.
- **Ojo: este repo es una copia antigua.** Tiene el código del 13-10-2026 más el cambio de marca a KREAVANCE (18-11-2026). La app que usa David se publica desde otro repo, `kikeotero7/krea-adanero-app` (carpeta «App David Adanero», en OVH: `https://appadanero.kreadigitalstudio.es`). Lo que se arregle aquí no llega a David: hay que hacerlo allí.
- **Dónde vive este repo:** GitHub (público). No tiene GitHub Pages ni otra publicación conocida.
- **Versión de demostración:** `DEMO_OPEN=true`, se entra sin correo ni contraseña.

## Funciones (en esta copia)

| Función | Estado |
|---|---|
| Portada y entrada («Soy David» / «Soy cliente», Recordarme, modo oscuro y claro) | hecha (demo, sin claves) |
| Inicio: agenda, sesiones, mensajes | hecha (datos de ejemplo) |
| Clientes: lista, progreso, readaptación | hecha (datos de ejemplo) |
| Entrenamiento: Biblioteca DA (ejercicios con muñeco animado, mapa muscular y vídeo de referencia de YouTube), planes, método, consejos | hecha |
| Crear sesión y sesión a medida | hecha |
| Análisis en vídeo (Replay DA) | hecha (vídeo del propio móvil, sin subir a ningún sitio) |
| Especialidad fútbol | hecha |
| Cliente: Mi plan, Mi progreso, reservar cita, consejos | hecha |
| Gestión: cobros, informes, tecnología, ajustes | a medias (cobros sin pasarela) |
| Subir vídeos de David a la nube | pendiente (solo en el dispositivo) |

## Usuarios y roles

- **David (coach):** ve y gestiona todo.
- **Cliente:** ve su plan, su progreso, sus citas y los consejos que David marca como visibles.

## Datos que recoge y para qué

- Todo se guarda **solo en el navegador** (`localStorage`) del dispositivo: clientes, sesiones, citas, mensajes, progreso. No hay servidor ni base de datos en esta copia.
- Puede incluir datos de salud (lesiones, readaptación): si esta copia llegara a usarse con personas reales, hace falta la parte legal completa (ver «Pendiente»).

## Servicios de fuera

| Servicio | Para qué | País | Cuándo se conecta |
|---|---|---|---|
| YouTube (`youtube-nocookie.com`, Google) | vídeos de referencia de los ejercicios | EE. UU. | solo al pulsar «Ver vídeo aquí» |
| Enlaces a youtube.com | buscar o abrir un vídeo | EE. UU. | solo al pulsar el enlace (se abre aparte) |

Fuentes (Archivo, Instrument Sans, JetBrains Mono) servidas desde `fonts/` con su licencia OFL. Sin analítica, sin píxeles, sin librerías de CDN.

## Cobros

No cobra. La sección «Cobros» es solo de control; no hay pasarela conectada.

## Estado de alta (skill `krea-alta-proyecto`)

| Paso | Estado |
|---|---|
| 0. Ficha `FUNCIONES.md` | ✅ |
| 1. Nada de fuera desde el navegador (fuentes, librerías, iconos) | ✅ fuentes en `fonts/` desde el 05-12-2026 |
| 1. Sección «Legal» en CLAUDE.md | ❌ esta copia no tiene CLAUDE.md (está en la carpeta de la app real) |
| 2. Entrada y cuentas (recuperar contraseña, salir) | ❌ demo sin cuentas reales |
| 2. Borrar la cuenta y descargar mis datos | ❌ |
| 2. Casillas separadas y registro de aceptación | ❌ |
| 2. IA que habla con personas | no aplica (esta copia no tiene asistente) |
| 2. Correos automáticos | no aplica (no manda correos) |
| 2. Copias de seguridad | no aplica (sin servidor) |
| 3. Aviso legal, privacidad y condiciones enlazados en el pie | ❌ no hay textos legales |
| 3. Cookies | ✅ solo almacenamiento técnico del navegador; nada de analítica |
| 3. Ninguna petición a Google, CDN o analítica antes de un clic | ✅ comprobado el 05-12-2026 (entrada y Biblioteca: cero peticiones fuera) |
| 3. Desistimiento | no aplica (no vende) |
| 3. Imágenes y fuentes con licencia, origen apuntado | ❌ fuentes ✅ (OFL en `fonts/`); fotos de David y de la sala sin `CREDITOS.md` |
| 3. Seguridad (RLS, cabeceras, límites) | no aplica (sin servidor) |
| 3. Chequeo de seguridad `chequeo_web` | no aplica (no está publicada) |
| 3. Revisión de Codex | ver el PR |
| 4. Tiendas | no aplica (web app, no va a tiendas) |
| 5. Entrega al cliente | ❌ se gestiona en la app real (`krea-adanero-app`) |
| 6. Camino del usuario | ❌ sin cuentas reales en esta copia |

## Pendiente de Kike

- **Decidir qué hacer con este repo**: es público y está desfasado frente a `krea-adanero-app`. Propuesta: archivarlo en GitHub (o hacerlo privado) para que nadie trabaje en la copia equivocada. No se ha tocado sin tu OK.
- Si se sigue usando: datos del titular (David: nombre, NIF, dirección, correo) para aviso legal y privacidad, y su permiso por escrito para las fotos.
