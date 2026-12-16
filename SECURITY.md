# Seguridad — Mazmo Match

## Cómo reportar una vulnerabilidad

Usá la pestaña **Security → Report a vulnerability** del repositorio (reporte privado de GitHub). Si no está disponible, abrí una consulta en <https://github.com/JJVALIANT/mazmo-match/issues> **sin incluir detalles explotables** y pedí un canal privado.

## Qué protege y cómo

- **Un solo destino de red:** la extensión solo contacta a `api.mazmo.net`. No hay analíticas, anuncios ni servidores del autor.
- **Sesión (cookie):** el sitio guarda la sesión en una cookie. Si es legible desde la página, se lee y se envía únicamente a `api.mazmo.net` en la cabecera de peticiones `GET`, validando antes su formato. Si es `HttpOnly`, la extensión no la lee: el navegador la adjunta solo a los pedidos a `api.mazmo.net`. En ambos casos, nunca se guarda, se registra ni se expone a la página.
- **Un único punto de red:** todos los pedidos pasan por una función que solo hace `GET` a `https://api.mazmo.net` (nunca a otro host), así las cookies no pueden salir hacia otro destino.
- **Sin código dinámico:** no usa `eval`, `new Function` ni `innerHTML`; el texto de la página se inserta siempre como texto. No carga código remoto y no tiene dependencias de terceros.
- **Permisos acotados** a `mazmo.net` y `api.mazmo.net`; CSP estricta para las páginas de la extensión.
- **Clic en el badge:** solo navega a `https://mazmo.net/@<usuario>/checklist`, con el nombre validado y codificado, y únicamente ante clics reales del usuario (se ignoran los generados por scripts de la página).
- **Barras en la vista de checklist:** al abrir `/@usuario/checklist` se pide una vez ese checklist a `api.mazmo.net`; queda solo en memoria (10 minutos como máximo) y nunca se guarda en el almacenamiento del navegador. Las barras se crean con `createElement` y el texto se asigna como texto.
- **Datos locales mínimos:** solo el resultado por usuario (nombre de usuario, porcentajes y conteos) con vencimiento, tu nombre de usuario y una huella numérica de tus respuestas para saber cuándo recalcular. Nunca se guardan checklists, mensajes ni credenciales (ver [PRIVACY.md](PRIVACY.md)).
- **Entrada no confiable:** los nombres de usuario se validan y se codifican antes de armar una URL (incluye rechazar `.` y `..`), y la memoria usada por los datos que llegan de la página tiene topes.
- **Sin inyección de scripts en Firefox:** no se inyecta ningún `<script>` con la URL interna de la extensión, que permitiría identificar a la persona.

## Riesgos conocidos y aceptados

- **Los scripts de la página ya tienen tu sesión.** Si la cookie de sesión no es `HttpOnly`, cualquier script del sitio puede leerla (y, aun siendo `HttpOnly`, puede hacer pedidos con ella), así que el propio sitio y los scripts de terceros que cargue pueden hacer lo mismo que la extensión. La extensión no amplía ese acceso, pero sus badges (y, en Chrome, los mensajes del interceptor) son visibles para esos scripts, que además pueden falsificar mensajes: eso solo puede alterar qué badges se muestran o provocar consultas adicionales a la API.
- **La extensión toca elementos de la página.** En la vista de checklist agrega una barra dentro del valor de «Interés» y, si hace falta, le pone `position: relative`. Si la página rehace ese elemento, la barra se vuelve a poner en el siguiente escaneo; no se modifica ningún otro estilo ni atributo de la página.
- **Es detectable.** El sitio puede notar que la extensión está instalada por los badges que agrega.
- **Datos sin cifrar en el perfil del navegador.** Quien tenga acceso a tu perfil puede leer los porcentajes guardados.
- **Firefox lee todas las respuestas de `api.mazmo.net`** (incluidas las que contienen mensajes) para extraer usuarios. No las guarda ni las envía a ningún lado, pero es la parte más sensible de la extensión.
- **Opciones de depuración:** con `mazmoMatchDebug` activado se escribe un diagnóstico en un atributo de `<html>`, legible por la página. Está desactivado por defecto.
- **La opción «Cargar mis conversaciones»** (apagada por defecto) hace una consulta que, según la documentación de la API, marca mensajes como «recibidos».

## Alcance de las revisiones

Esta extensión fue revisada por su autor y con pruebas en un navegador simulado. No ha tenido una auditoría de seguridad independiente.
