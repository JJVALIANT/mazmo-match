# Privacidad — Mazmo Match

Mazmo Match funciona por completo en tu navegador. No tiene servidores propios, cuentas, analíticas ni publicidad, y el autor no recibe ningún dato tuyo.

## Qué lee la extensión

- **Tu sesión de mazmo.net.** Para consultar la API como lo haría la propia página. Se usa en el momento, solo para pedidos a `api.mazmo.net`, y **nunca se guarda ni se registra**.
- **Tu checklist y el de las personas que ves en pantalla.** Se piden a `api.mazmo.net` para calcular el porcentaje de compatibilidad. Solo se piden los de usuarios que aparecen en la página que estás mirando.
- **Respuestas de la API que la propia página ya recibe** (en Chrome/Edge), para reconocer qué usuarios hay en pantalla. No se guardan ni se envían a ningún lado.

## Qué guarda en tu navegador (`storage.local`)

- Por cada usuario consultado: su nombre de usuario, el porcentaje de compatibilidad y unos conteos para el tooltip (prácticas en común, cuántos de tus intereses respondió, máximo posible). Cada entrada **vence sola** (6 horas si hubo resultado, 1 hora si no tenía checklist accesible).
- Tu nombre de usuario y una huella numérica de tus respuestas, para saber cuándo hay que recalcular. No permite reconstruir tu checklist.
- El interruptor «Cargar mis conversaciones» (apagado por defecto).

**No se guarda:** contraseñas, tokens o cookies, checklists completos de otras personas, mensajes, ni lista de contactos.

## Qué queda solo en memoria

- Al abrir `/@usuario/checklist`, el checklist de esa persona se mantiene en memoria hasta 10 minutos para dibujar las barras por ítem, y se descarta al salir o al cerrar la pestaña.

## A dónde se conecta

- Únicamente a `api.mazmo.net`, con pedidos `GET`. Nada se envía a terceros.
- Con «Cargar mis conversaciones» activado, se pide la lista de conversaciones; según la documentación de la API, eso marca sus últimos mensajes como «recibidos».

## Qué ve Mazmo

Mazmo puede notar que usás la extensión por los pedidos que hace a su API y por los badges y barras que agrega a la página. La extensión no oculta eso.

## Cómo borrar tus datos

Desinstalá la extensión o borrá sus datos desde la página de extensiones de tu navegador. También se descartan solos cuando vencen o cuando cambia tu cuenta o tu checklist.

## Cambios

Si esta política cambia, se actualizará este archivo y la versión de la extensión.
