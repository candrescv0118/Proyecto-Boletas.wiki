# Especificación de Requerimientos Funcionales

| Código | Descripción | Rol | Usuario Funcional |
| :--- | :--- | :--- | :--- |
| **RQ-01** | Como usuario quiero crear un evento con hora, nombre evento, fecha, lugar y patrocinador del evento, número de boletas y número de boletas por cada una de las 3 ubicaciones: Zona A: 200.000, Zona B: 100.000, Zona C: 50.000. El límite máximo total es de 10.000 boletas. | @Vinni | Giovanni |
| **RQ-02** | Como usuario quiero comprar boletas para un evento. Los datos requeridos son: nombre del evento, identificación de la zona y número de boletas, y también deberá permitirme seleccionar el método de pago (tarjeta de crédito, débito o PSE). | @Vinni | Giovanni |
| **RQ-03** | Como usuario puedo comprar boletas de diferentes zonas, pero máximo puedo comprar 10. Dentro del registro de la compra debe digitar nombre e identificación del comprador (cédula). | @Vinni | Giovanni |
| **RQ-04** | Como usuario quiero reportar el pago de las boletas reservadas, para lo cual debe solicitarme mi número de identificación y, si existe en el sistema, permitirme registrar el número de comprobante. Si el valor pagado concuerda con el valor de las boletas, las boletas se le registrarán al comprador. | @Vinni | Giovanni |
| **RQ-05** | Las boletas deben mantenerse reservadas para el usuario hasta 24 horas; si pasa ese tiempo deben quedar libres (para eso se usará un archivo de propiedades). | @Vinni | Giovanni |
| **RQ-06** | Como usuario quisiera ver listado de las compras de las boletas de los eventos que yo he realizado y ver su estado: nombre del evento, número de boletas compradas, ubicaciones (ejemplo: K11), valor que se debe pagar, el estado (reservada, pagada o cancelada por no pago) y fecha del evento. Ordenadas por fecha, la más reciente primero. | @Vinni | Giovanni |
| **RQ-07** | Como usuario quisiera ver la lista de los eventos disponibles, con la fecha del evento, nombre del evento y boletas disponibles por zona (localidad), y desde ahí poder redirigir a la reserva de las boletas. | @Vinni | Giovanni |
| **RQ-08** | Como usuario quiero iniciar sesión en el sistema. Los datos requeridos son: nombre, número de identificación (cédula) y correo electrónico, para poder realizar la compra, reserva, reporte de pago y consulta de mis boletas. | @Vinni | Giovanni |

---

## Modelo de Datos y Lógica
El sistema debe garantizar que el diagrama de clases coincida con la aplicación y se actualice según estos requerimientos funcionales.