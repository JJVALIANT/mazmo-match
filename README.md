# Mazmo Match

Extensión de navegador que muestra el **porcentaje de compatibilidad de checklists** junto a cada usuario de [mazmo.net](https://mazmo.net).

- Badge con el porcentaje al lado de cada nombre, en listas, chats, temas y perfiles.
- Clic en el badge para ir directo al checklist de esa persona.
- En la vista de checklist, una **barra por ítem** con la coincidencia de ese ítem.
- Todo se calcula en tu navegador, sin servidores del autor ni analíticas. Ver [PRIVACY.md](PRIVACY.md) y [SECURITY.md](SECURITY.md).

## Instalación a lo gaucho (Chrome / Edge / Firefox)

1. Bajá el .zip que corresponda a tu navegador y descomprimilo en una carpeta.

2. 👉 En Firefox (amamos Firefox 😍):
andá a about:debugging ➡️ Este Firefox ➡️ Cargar complemento temporario
y buscá los archivos que descomprimiste recién. El que te carga todo es manifest.json.

   👉 En Chrome/Edge:
entrá a chrome://extensions/ (o edge://extensions/) ➡️ Cargar extensión sin empaquetar y abrí la carpeta que tiene el manifest.json.

3. Entrá a mazmo.net con tu sesión iniciada. Solo necesitás tener tu propio checklist completado.

¡Listo! 😃

Para tener el ícono siempre visible, fijalo desde el menú de extensiones (🧩).

## Cómo se calcula

Se compara ítem por ítem tu checklist con el de la otra persona. Cada ítem puntúa según la afinidad entre los dos niveles de interés y pesa según el interés más fuerte de los dos:

| Tu interés \ el suyo | Nada | Poco | Algo | Mucho |
|---|---|---|---|---|
| **Nada** | 100 % | 0 % | 0 % | 0 % |
| **Poco** | 0 % | 100 % | 70 % | 30 % |
| **Algo** | 0 % | 70 % | 100 % | 70 % |
| **Mucho** | 0 % | 30 % | 70 % | 100 % |

- Ítems donde ambos dijeron «nada» no suman ni restan.
- Un interés tuyo que la otra persona dejó en blanco cuenta con su peso completo pero **sin crédito**: no se da por hecho que coincida. El tooltip informa el máximo posible, y el porcentaje se muestra con «~» cuando hay pocos datos o mucha diferencia.
- Lo que la otra persona respondió y vos dejaste en blanco no se usa.

## Colores

| Coincidencia | Color |
|---|---|
| 80 % o más | violeta #8800ff |
| 60 % a 79 % | verde #2f855a |
| 40 % a 59 % | amarillo #d69e2e |
| menos de 40 % | gris #4a5568 |

Las barras de cada ítem usan los mismos colores. Un ítem sin dato comparable (alguien lo dejó en blanco, o ambos dijeron «nada») no lleva barra.

## Opciones

En la ventana del ícono:

- **Cargar mis conversaciones para identificar chats** (apagada por defecto): mejora los badges en el listado de chats. Según la documentación de la API, listar conversaciones las marca como «recibidas».

## Depuración

En la consola de mazmo.net: `localStorage.mazmoMatchDebug = '1'` y recargá. El diagnóstico queda en `document.documentElement.dataset.mazmoMatch`. Se desactiva con `localStorage.removeItem('mazmoMatchDebug')`.

## Limitaciones

- Depende de cómo está armada la página de mazmo.net: si cambia su estructura, los badges o las barras pueden dejar de aparecer hasta actualizar la extensión.
- Es detectable por el sitio. Ver [SECURITY.md](SECURITY.md).

## Seguridad

Para reportar una vulnerabilidad, seguí las instrucciones de [SECURITY.md](SECURITY.md).

## Apoyo

Si te gustó y querés colaborar: [invitame un whiskicito 🥃](https://mpago.la/1JyUhk4).

## Licencia

[MIT](LICENSE) © 2026 JJVALIANT
