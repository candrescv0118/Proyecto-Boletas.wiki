# Requerimientos Funcionales

| Código | Descripción | Rol | Usuario Funcional |
| :--- | :--- | :--- | :--- |
| **RQ-01** | Como usuario deseo crear un evento, con fecha, hora, nombre del evento, lugar, patrocinador del evento, numero de boletas, cantidad de boletas por cada ubicación, 3 ubicaciones, precios: zona A 200000, zona B 100000, zona C 50000, 10000 boletas máximo. | @Vinni | Administrador |
| **RQ-02** | Como usuario quiero comprar boletas para un evento, seleccionar el evento, la zona, y el número de boletas, debe permitirme seleccionar, el método del pago con el cual haría el pago, tarjeta de crédito o debito, o PSE. | @Vinni | Comprador |
| **RQ-03** | Puedo comprar boletas de diferentes zonas, pero máximo puedo comprar 10, dentro del registro de la compra debe insertar nombre, numero de identificación. | @Vinni | Comprador |
| **RQ-04** | Como usuario quiero reportar el pago de las boletas reservadas, para lo cual debe solicitarme mi número de identificación, y si existe en el sistema, permitirme registrar el número de comprobante con el valor pagado, si el valor concuerda con el valor de las boletas, las boletas deben asignarse al comprador. | @Vinni | Comprador |
| **RQ-05** | Las boletas deben mantenerse reservadas para el usuario 24 horas, si en ese tiempo no se registra el pago deben quedar otra vez disponibles. | @Vinni | Sistema |
| **RQ-06** | Como usuario quisiera ver el listado de la compra de las boletas de los eventos que he realizado, y verificar el estado, ver nombre del evento, boletas compradas, ubicaciones, el valor pagado o que se debe pagar y el estado "RESERVADA / PAGADA". | @Vinni | Comprador |
| **RQ-07** | Como usuario quisiera ver la lista de los eventos disponibles, la fecha del evento nombre del evento y boletas disponibles por localidad y desde allí poder redirigir a la reserva de la boleta. | @Vinni | Comprador |
| **RQ-08** | El diagrama de clases debe coincidir con la aplicación, y se debería actualizar. | @Vinni | Desarrollador |