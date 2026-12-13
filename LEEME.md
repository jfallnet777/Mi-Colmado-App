# Mi Colmado: app de ventas para colmados

Es una app instalable en el teléfono (PWA). Funciona sin internet y guarda los datos en el mismo teléfono.

## Cómo publicarla gratis con GitHub Pages
1. Crea un repositorio nuevo en github.com, por ejemplo `mi-colmado`.
2. Pulsa **Add file → Upload files** y sube **todos los archivos sueltos** de este zip, sin carpetas.
3. Entra en **Settings → Pages**, elige **Branch: main / (root)** y pulsa **Save**.
4. En 1 o 2 minutos la app estará en `https://TU-USUARIO.github.io/mi-colmado/`.

## Cómo instalarla en el teléfono
- **Android (Chrome):** abre el enlace, toca el menú ⋮ y elige **Instalar app**.
- **iPhone (Safari):** abre el enlace, toca **Compartir** y elige **Agregar a inicio**.

## Cómo comprobar que quedó bien
- El ícono de la tienda verde aparece en la pantalla de inicio.
- La app abre a pantalla completa, sin la barra del navegador.
- Activa el modo avión y ábrela: debe abrir igual.

## Importante sobre los datos
- Los datos viven **solo en ese teléfono**. Descarga una copia a menudo en **Ajustes → Mis datos → Descargar copia completa**.
- En iPhone y iPad, cada ícono guarda sus datos por separado. **Antes de borrar o reinstalar la app, descarga una copia completa** y luego usa **Restaurar una copia**.

## Personalización (en Ajustes)
- Logo, nombre comercial, eslogan, teléfono, RNC y dirección (estos salen en el ticket).
- Color de la marca: puedes elegir uno de los temas, uno propio o tomarlo del logo.
- Modo claro, oscuro o automático.
- Moneda, días de crédito del fiado, mensaje del ticket y categorías.

## Para quien mantenga el código
Todo está en `index.html`, separado en secciones numeradas: utilidades, íconos, catálogos, almacenamiento, estado y acciones, consultas, tema, navegación, vistas, pantallas, hojas y eventos.
- **Agregar una pantalla:** crea una función en `SCREENS` y ábrela con `Nav.push('nombre')`.
- **Cambiar datos:** hazlo siempre desde el objeto `A` (acciones), que también guarda los cambios.
- **Agregar un dato nuevo:** añádelo en `Store.blank()`.
- **Antes de cada entrega:** sube `VERSION` en `sw.js`, así los teléfonos reciben la versión nueva.
