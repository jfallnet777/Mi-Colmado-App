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

## Novedades de la versión 7
- **Cierre de caja:** abre la caja con un fondo de efectivo. Al cerrar, cuenta los billetes y monedas (o escribe el total) y la app te dice si cuadra, sobra o falta. Anota retiros e ingresos de efectivo, imprime el reporte de cierre y guarda el historial de cierres. Toca "Caja abierta" o "Caja cerrada" debajo del nombre del negocio.
- **Usuarios con nombre** (Ajustes → Usuarios y seguridad): cada persona entra con su propio PIN. Hay dos roles:
  - **Dueño:** acceso completo.
  - **Cajero:** vende, cobra, fía, hace delivery y cierra su caja. Para descuentos, devoluciones, anular ventas, cambiar precios, reportes o ajustes necesita el PIN de un dueño.
  Las ventas, los abonos, los gastos y los cierres quedan con el nombre de quien los hizo.
- **Venta libre:** el botón "+ Venta libre" en Vender sirve para cobrar un monto sin producto registrado (recargas, cosas sueltas).
- **Pago mixto:** parte en efectivo, parte con tarjeta, transferencia o fiado.
- **Descuentos y ofertas:** descuento por porcentaje o monto al cobrar. En la ficha de cada producto puedes poner ofertas por cantidad (ej.: 3 por RD$100), que se aplican solas. El ticket muestra cuánto ahorró el cliente.
- **Devoluciones parciales:** desde el ticket en el historial, eliges qué productos y cuántos se devuelven, el motivo, si vuelven al inventario y cómo se devuelve el dinero. Se imprime una nota de devolución.
- **Conteo físico:** en Inventario → Contar inventario, cuentas lo que hay en los estantes (escribiendo o escaneando cada unidad). La app muestra el faltante y el sobrante en dinero y ajusta la existencia.
- **Delivery:** en Cobrar → "Enviar a domicilio" se crea un pedido con dirección, referencia, costo del envío, repartidor y con qué billete paga el cliente. El pedido pasa por Nuevo → Preparando → En camino → Entregado. Puedes avisar al cliente y mandarle la dirección y el mapa al repartidor por WhatsApp, e imprimir la comanda. Al entregar, se registra la venta.
- **Exportar para el Facturador Gratuito (e-CF):** en Reportes (o Ajustes) se genera el Excel que lee la extensión "e-CF desde Excel": consumo (32), o crédito fiscal (31) si el cliente tiene RNC y marcas la venta así. Pon la tasa de ITBIS en cada producto. No es asesoría fiscal.
- **Impresora térmica Bluetooth** (Ajustes → Impresora Bluetooth): imprime directo, sin la ventana de imprimir, con logo, acentos y código de barras. Puede imprimir sola cada venta. Funciona en Chrome para Android y en computadora; no funciona en iPhone.

## Novedades de la versión 6: ticket profesional
- Formato de punto de venta: logo, nombre, eslogan, RNC, dirección y teléfono; número de ticket, fecha y hora; cada producto con cantidad × precio e importe; cantidad de artículos; total destacado; forma de pago, efectivo recibido y devuelta.
- **Ventas fiadas:** saldo anterior, esta compra, nuevo saldo, fecha de pago (o "pago vencido desde") y línea para la **firma del cliente**.
- **Código de barras del ticket:** escanéalo con el lector o la cámara para abrir esa venta al instante (para reimprimir, reenviar o anular).
- Ajustes → Ticket de venta: ancho del papel (80 o 58 mm), ITBIS incluido (18%) opcional, política de cambios, redes sociales, nota legal al pie y vista previa.
- Se puede imprimir, descargar o compartir en PDF, o enviar por WhatsApp con las columnas alineadas.

## Novedades de la versión 5
- **Estado de cuenta de clientes** (ficha del cliente → Estado de cuenta): en PDF tamaño carta o como **ticket** de 80 o 58 mm para impresoras térmicas. Eliges las fechas y puedes descargarlo, compartirlo por WhatsApp, imprimirlo o enviar un resumen en texto.
- **Estado de cuenta de proveedores** (ficha del proveedor → Estado de cuenta): igual, con compras, pagos y saldo.
- **Reporte financiero en PDF** (Reportes): estado de resultados, formas de pago, movimiento de efectivo, compras, cuentas por cobrar y por pagar, valor del inventario, ventas por día y productos más vendidos. Usa el período que elijas con el botón de la fecha.
- **Productos en Excel** (Inventario → Importar o exportar en Excel): exporta a .xlsx, descarga una plantilla e importa .xlsx, .xls o .csv. Antes de guardar te muestra qué se agrega y qué se actualiza.
- **Lector de código de barras:**
  - **En la computadora**, conecta un lector USB o Bluetooth y escanea: funciona solo en cualquier pantalla. En Vender agrega al carrito, en una compra suma la línea, en Inventario abre el producto, y si el código no existe te ofrece crearlo. Puedes probarlo en Ajustes.
  - **En el celular**, toca el botón de escanear (en Vender, Inventario, Compras o la ficha del producto) y usa la cámara.
- La primera vez que uses PDF, Excel o el escáner con cámara necesitas internet; después funcionan sin conexión.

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
