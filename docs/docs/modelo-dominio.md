# Modelo de Dominio - NexusMarket

## 1. Descripción

NexusMarket es una plataforma digital centralizada que actúa como intermediario comercial entre compradores y vendedores.

El sistema permite administrar usuarios, vendedores, compradores, productos, bodegas, inventario, carritos de compra, pedidos, facturación, envíos, devoluciones, reembolsos y consultas administrativas.

## 2. Objetivo del modelo de dominio

Representar los principales conceptos del negocio NexusMarket, sus atributos, responsabilidades, relaciones y reglas de negocio.

## 3. Participantes del negocio

- Comprador
- Vendedor
- Operador Logístico
- Administrador
- Supervisor

## 4. Entidades principales

- Usuario
- Comprador
- Vendedor
- Administrador
- Operador Logístico
- Supervisor
- Producto
- Producto Físico
- Producto Digital
- Variante de Producto
- Bodega
- Inventario
- Movimiento de Inventario
- Carrito
- Detalle de Carrito
- Pedido
- Detalle de Pedido
- Factura
- Envío
- Solicitud de Devolución
- Reembolso
- Dirección
- Reporte

## 5. Atributos de las entidades

### Usuario

- Identificador: identifica de manera única al usuario.
- Nombre completo: nombre del usuario.
- Correo electrónico: medio de comunicación y acceso.
- Documento: documento de identidad del usuario.
- Estado: indica si el usuario está activo, bloqueado o inactivo.

### Comprador

- Hereda los atributos de Usuario.
- Direcciones: conjunto de direcciones registradas.
- Pedidos: pedidos realizados por el comprador.
- Carrito: carrito asociado al comprador.

### Vendedor

- Hereda los atributos de Usuario.
- Productos: productos registrados por el vendedor.
- Bodegas: bodegas asociadas al vendedor.

### Administrador

- Hereda los atributos de Usuario.

### Operador Logístico

- Hereda los atributos de Usuario.

### Supervisor

- Hereda los atributos de Usuario.

### Producto

- Identificador: identifica de manera única el producto.
- Nombre: nombre comercial del producto.
- Precio: valor del producto.
- Estado: publicado, suspendido o descontinuado.
- Variantes: características específicas del producto.
- Tipo: físico o digital.

### Producto Físico

- Hereda los atributos de Producto.
- Peso: peso del producto.
- Requiere envío físico.

### Producto Digital

- Hereda los atributos de Producto.
- Formato de archivo: formato del producto digital.
- No requiere envío físico.

### Variante de Producto

- Nombre: característica de la variante.
- Valor: valor de la característica.
- SKU: identificador de la variante.

### Bodega

- Identificador: identifica la bodega.
- Nombre: nombre de la bodega.
- Ubicación: ubicación física.
- Tipo: identifica si corresponde a una bodega del Marketplace o a una bodega del Vendedor.
- Inventarios: inventarios administrados por la bodega.

### Inventario

- Producto: producto almacenado.
- Bodega: bodega donde se encuentra el producto.
- Cantidad: existencias disponibles.
- Estado: disponible o dañado.
- Movimientos: movimientos registrados sobre el inventario.

### Movimiento de Inventario

- Tipo: ingreso, reserva, salida por venta, ajuste o devolución.
- Cantidad: cantidad afectada por el movimiento.

### Carrito

- Comprador: comprador propietario del carrito.
- Detalles: productos seleccionados.
- Estado: activo, convertido o abandonado.

### Detalle de Carrito

- Producto: producto seleccionado.
- Cantidad: unidades seleccionadas.
- Subtotal: valor del producto multiplicado por la cantidad.

### Pedido

- Identificador: identifica el pedido.
- Comprador: comprador que realiza el pedido.
- Detalles: productos incluidos.
- Estado: estado actual del ciclo del pedido.

### Detalle de Pedido

- Producto: producto solicitado.
- Cantidad: unidades solicitadas.
- Subtotal: valor del producto multiplicado por la cantidad.

### Factura

- Número: identificador de la factura.
- Pedido: pedido asociado.
- Total: valor total de la compra.
- Estado: emitida o cancelada.

### Envío

- Pedido: pedido que será transportado.
- Transportadora: responsable del transporte.
- Estado: pendiente, en tránsito o entregado.

### Solicitud de Devolución

- Pedido: pedido relacionado con la devolución.
- Motivo: razón de la devolución.
- Estado: solicitada, aprobada o rechazada.

### Reembolso

- Solicitud de devolución: devolución que origina el reembolso.
- Monto: cantidad de dinero a devolver.
- Estado: pendiente o procesado.

### Dirección

- Ciudad: ciudad de la dirección.
- Dirección: ubicación específica.

### Reporte

- Nombre: nombre del reporte.

## 6. Relaciones entre las entidades

### Usuarios

- Usuario es una abstracción general para los diferentes roles del sistema.
- Comprador, Vendedor, Administrador, Operador Logístico y Supervisor heredan de Usuario.
- Un Comprador puede tener varias Direcciones.
- Un Comprador puede realizar varios Pedidos.
- Un Comprador tiene asociado un Carrito.
- Un Vendedor administra varios Productos.
- Un Vendedor puede administrar varias Bodegas.
- Un Administrador registra Vendedores.

### Productos

- Un Producto puede tener varias Variantes de Producto.
- Producto Físico y Producto Digital son especializaciones de Producto.
- Un Producto puede estar asociado a uno o varios Inventarios.
- Un Inventario pertenece a una Bodega.
- Un Inventario está asociado a un Producto.

### Inventario

- Una Bodega administra uno o varios Inventarios.
- Un Inventario registra varios Movimientos de Inventario.
- Cada Movimiento de Inventario pertenece a un Inventario.

### Carrito

- Un Comprador posee un Carrito.
- Un Carrito contiene uno o varios Detalles de Carrito.
- Cada Detalle de Carrito referencia un Producto.

### Pedido

- Un Comprador puede realizar varios Pedidos.
- Un Pedido contiene uno o varios Detalles de Pedido.
- Cada Detalle de Pedido referencia un Producto.
- Un Pedido puede generar una Factura.
- Un Pedido puede generar un Envío cuando corresponda.
- Un Pedido puede generar una Solicitud de Devolución.

### Posventa

- Una Solicitud de Devolución pertenece a un Pedido.
- Una Solicitud de Devolución puede generar un Reembolso.
- El Reembolso está asociado a una Solicitud de Devolución.

## 7. Comportamientos y responsabilidades

### Usuario

- Consultar su información.
- Mantener su estado operativo.

### Comprador

- Registrar direcciones.
- Agregar productos al carrito.
- Realizar pedidos.
- Consultar sus pedidos.

### Vendedor

- Registrar productos.
- Administrar productos.
- Administrar bodegas asociadas.

### Administrador

- Registrar vendedores.
- Consultar información administrativa.
- Generar reportes.

### Operador Logístico

- Preparar pedidos pagados.
- Gestionar el proceso de despacho.

### Supervisor

- Consultar información operativa.

### Producto

- Mostrar información del producto.
- Registrar variantes.
- Determinar si requiere envío.

### Bodega

- Administrar inventarios.

### Inventario

- Registrar movimientos.
- Reservar existencias.
- Validar disponibilidad.
- Impedir reservas sobre inventario dañado.
- Impedir cantidades negativas.

### Carrito

- Agregar productos.
- Calcular el total.
- Convertirse en pedido.

### Pedido

- Agregar detalles.
- Calcular el total.
- Confirmar el pedido.
- Registrar el pago.
- Despachar el pedido.
- Registrar la entrega.
- Completar el pedido.

### Factura

- Registrar el valor total del pedido.
- Mostrar la información de facturación.

### Envío

- Registrar el despacho.
- Cambiar su estado a tránsito.
- Registrar la entrega.

### Solicitud de Devolución

- Registrar el motivo.
- Solicitar devolución.
- Aprobar o rechazar la devolución.

### Reembolso

- Procesar el reembolso cuando la devolución haya sido aprobada.

### Reporte

- Generar información administrativa.

## 8. Reglas de negocio

### RG-01. Identificación de usuarios

Todo usuario debe tener un identificador único.

### RG-02. Rol único

Cada usuario debe tener un único rol dentro del sistema.

### RG-03. Registro de vendedores

Los vendedores no pueden registrarse por sí mismos. Su incorporación debe ser realizada por un Administrador.

### RG-04. Inventario no negativo

La cantidad disponible de inventario nunca puede ser negativa.

### RG-05. Inventario dañado

El inventario marcado como dañado no puede ser reservado.

### RG-06. Reserva de inventario

No se puede reservar una cantidad superior a las existencias disponibles.

### RG-07. Cantidades válidas

Las cantidades de productos, inventario y movimientos deben ser mayores que cero cuando corresponda.

### RG-08. Confirmación de pedido

Un pedido solamente puede pasar a estado pendiente de pago cuando contiene productos.

### RG-09. Pago del pedido

Un pedido solamente puede pasar a estado pagado después de encontrarse pendiente de pago.

### RG-10. Preparación

Un pedido solamente puede ser preparado cuando ha sido pagado.

### RG-11. Despacho

Un pedido solamente puede ser despachado después del pago.

### RG-12. Entrega

Un pedido solamente puede ser entregado después de haber sido despachado.

### RG-13. Finalización

Un pedido solamente puede ser finalizado después de haber sido entregado.

### RG-14. Pedido finalizado

Un pedido finalizado no debe modificarse.

### RG-15. Productos físicos

Los productos físicos requieren procesos de inventario y envío.

### RG-16. Productos digitales

Los productos digitales no requieren envío físico.

### RG-17. Reembolso

Un reembolso solamente puede procesarse cuando la solicitud de devolución ha sido aprobada.

### RG-18. Facturación

La factura debe estar asociada a un pedido y reflejar el total calculado del mismo.

## 9. Estados del negocio

### Estado de Usuario

- Activo
- Bloqueado
- Inactivo

### Estado de Producto

- Publicado
- Suspendido
- Descontinuado

### Estado de Inventario

- Disponible
- Dañado

### Estado de Carrito

- Activo
- Convertido
- Abandonado

### Estado de Pedido

- Carrito
- Pendiente de Pago
- Pagado
- Despachado
- Entregado
- Finalizado

### Estado de Factura

- Emitida
- Cancelada

### Estado de Envío

- Pendiente
- En tránsito
- Entregado

### Estado de Devolución

- Solicitada
- Aprobada
- Rechazada

### Estado de Reembolso

- Pendiente
- Procesado

- ## 10. Modelo conceptual del dominio

```text
                           ┌───────────────┐
                           │    Usuario    │
                           └───────┬───────┘
                                   │
             ┌─────────────────────┼─────────────────────┐
             │          │          │          │           │
             ▼          ▼          ▼          ▼           ▼
        Comprador    Vendedor  Administrador Operador  Supervisor
             │          │
             │          ├───────────────┐
             │          │               │
             │          ▼               ▼
             │       Producto         Bodega
             │          │               │
             │          ▼               ▼
             │       Variante       Inventario
             │                          │
             │                          ▼
             │                  Movimiento Inventario
             │
             ├──────────► Carrito
             │                │
             │                ▼
             │          Detalle Carrito
             │
             └──────────► Pedido
                            │
             ┌──────────────┼───────────────┐
             │              │               │
             ▼              ▼               ▼
        Detalle Pedido    Factura         Envío
             │
             ▼
          Producto
                            │
                            ▼
                    Solicitud Devolución
                            │
                            ▼
                         Reembolso

                 Producto
                    │
             ┌──────┴──────┐
             ▼             ▼
      Producto Físico   Producto Digital
             │
             ▼
        Requiere envío

                    Usuario
                       │
       ┌───────────────┼────────────────┐
       │       │       │        │       │
       ▼       ▼       ▼        ▼       ▼
  Comprador Vendedor Admin. Operador Supervisor

# PASO 12 — AGREGAR EL CICLO DEL PEDIDO

Después agrega:

```markdown
## 11. Ciclo de vida del pedido

El pedido sigue una secuencia controlada de estados:

```text
Carrito
   │
   ▼
Pendiente de Pago
   │
   ▼
Pagado
   │
   ▼
Despachado
   │
   ▼
Entregado
   │
   ▼
Finalizado

---

# PASO 13 — AGREGAR LA TRAZABILIDAD

Finalmente, agrega:

```markdown
## 12. Coherencia con la especificación funcional

El modelo de dominio representa los principales procesos definidos en la especificación funcional de NexusMarket:

| Proceso | Elementos del modelo |
|---|---|
| Administración de usuarios | Usuario y sus especializaciones |
| Gestión de compradores | Comprador, Dirección y Pedido |
| Gestión de vendedores | Vendedor y Producto |
| Gestión de bodegas | Bodega e Inventario |
| Gestión del catálogo | Producto, Producto Físico, Producto Digital y Variante |
| Gestión del inventario | Inventario y Movimiento de Inventario |
| Gestión del carrito | Carrito y Detalle de Carrito |
| Gestión de pedidos | Pedido y Detalle de Pedido |
| Facturación | Factura |
| Logística | Envío y Operador Logístico |
| Devoluciones | Solicitud de Devolución |
| Reembolsos | Reembolso |
| Consultas administrativas | Reporte, Administrador y Supervisor |

## 13. Abstracciones utilizadas

El modelo utiliza abstracciones para representar conceptos generales del negocio:

- Usuario representa los elementos comunes de los diferentes roles.
- Producto representa las características comunes de productos físicos y digitales.
- Bodega representa las características comunes de los diferentes tipos de bodegas.

Estas abstracciones permiten evitar duplicidad y representar de manera coherente las especializaciones del dominio.

## 14. Conclusión

El modelo de dominio de NexusMarket representa los conceptos principales del negocio, sus atributos, responsabilidades, relaciones, estados y reglas de negocio.

El modelo mantiene correspondencia con la especificación funcional y permite representar el ciclo comercial desde la administración de usuarios y productos hasta la compra, logística, facturación y procesos de posventa.

