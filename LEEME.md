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

## Novedades de la versión 4
- **Alarma de productos perecederos:** en la ficha del producto, activa **Producto perecedero**, elige con cuántos días de anticipación avisar y anota los lotes (cantidad y fecha de vencimiento). Las compras de productos perecederos piden la fecha y crean el lote solas. Al vender, se descuenta primero el lote que vence antes.
  - Al abrir la app (una vez al día) suena una **alarma** con lo vencido y lo que está por vencer. También puede salir como notificación del teléfono (Ajustes → Vencimientos).
  - **Inventario → Vencimientos** muestra cuánto dinero está en riesgo. Desde cada lote puedes **darlo de baja**: se resta de la existencia y se anota como pérdida.
- **Rotación de productos (KPI):** en Inventario o Reportes. Muestra qué productos tienen alta o baja rotación, cuáles no se venden, cuáles se agotan pronto, el dinero parado, los días de inventario, la rotación promedio y la clasificación ABC (los productos A dejan el 80% de tus ventas). Se puede ver por 7, 30 o 90 días.

## Novedades de la versión 3
- **Órdenes de compra** (Inventario → Proveedores → Órdenes de compra, o desde la ficha del proveedor con **Hacer orden**): arma el pedido, envíalo por WhatsApp o imprímelo y sigue su estado (Por enviar, Enviada, Recibida o Cancelada). Cuando llegue la mercancía, toca **Recibir mercancía**, ajusta lo que vino de verdad y se convierte en compra (sube la existencia y actualiza los costos).
- **Gastos** (Reportes → Gastos): anota luz, agua, alquiler, sueldos, transporte y más, o crea tus propias categorías. Muestra en qué se va el dinero. Los gastos se restan de la **ganancia neta**, y los pagados en efectivo, del **efectivo en caja**.
- **Fecha específica en Reportes:** toca el botón de la fecha y elige un día exacto o un rango entre dos fechas. Se compara con el período anterior.

## Novedades de la versión 2
- **Proveedores** (Inventario → Proveedores): registra compras (pagadas o a crédito), lo que les debes, tus pagos, y haz pedidos por WhatsApp con la lista de lo que falta.
- **Precio por % del costo:** en cada producto escribe el costo y el % de ganancia, y el precio se calcula solo, redondeado. Cuando una compra sube el costo, el precio se ajusta solo.
- **Foto con la cámara:** en la ficha del producto, toca **Tomar foto**.
- **Historial de ventas** (Reportes → ícono del reloj): busca por ticket, cliente o producto. Desde ahí puedes reimprimir, reenviar o **anular** una venta; los productos vuelven al inventario.
- **Colores de tu marca:** en Ajustes elige principal, secundario y acento, o sácalos del logo, y la app arma tu tema.
- **Logo en el ticket:** se activa o desactiva en Ajustes.
- **PIN de 4 números:** en Ajustes → Seguridad. También puede proteger Ajustes, Reportes y Proveedores para que un empleado solo venda. Si olvidas el PIN, la única salida es borrar los datos y restaurar una copia.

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
