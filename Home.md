
Aquí tienes el código Markdown completo y listo para copiar y pegar en la Wiki de tu repositorio de GitHub. He consolidado todos los requerimientos bajo el autor @Cristhian Corredor, expandiendo las descripciones técnicas y funcionales para que sean exhaustivas, siguiendo el diseño exacto de tus archivos de referencia.

Markdown
# Especificación de Historias de Usuario - Sistema de Venta de Boletas

## HU001: Creación y Parametrización de Eventos
| Identificador | HU001 |
| :--- | :--- |
| **Nombre** | Crear nuevo evento |
| **Descripción** | **Como** administrador del sistema, **quiero** registrar un nuevo evento capturando toda su información logística (fecha, hora, nombre, lugar, patrocinador) y financiera (aforo por zonas y precios), **para** habilitar la venta al público asegurando que el inventario global no supere las 10,000 unidades y que existan exactamente tres zonas de precios predefinidas. |
| **Criterios de aceptación** | * El sistema debe solicitar obligatoriamente: Nombre del evento, Fecha, Hora, Lugar, Patrocinador y Número total de boletas.<br>* Se deben configurar obligatoriamente 3 ubicaciones con los siguientes precios fijos: Zona A ($200.000), Zona B ($100.000) y Zona C ($50.000).<br>* El campo "Cantidad de boletas por ubicación" debe ser validado para que la sumatoria de las tres zonas sea igual al aforo total.<br>* El sistema debe rechazar la creación si el total de boletas es superior a 10,000.<br>* Tras la creación exitosa, el evento debe aparecer en el listado de eventos disponibles para los usuarios. |
| **Mockups** |  |
| **Autor** | @Cristhian Corredor |

### Revisión (INVEST)
| Criterio | Comentario | Realizado por | Solucionado |
| :--- | :--- | :--- | :--- |
| Completo | << Comentario >> | @usuario | << Si/No >> |
| Consistente | << Comentario >> | @usuario | << Si/No >> |
| Negociable | << Comentario >> | @usuario | << Si/No >> |
| Valiosa | << Comentario >> | @usuario | << Si/No >> |
| Estimable | << Comentario >> | @usuario | << Si/No >> |
| Pequeña | << Comentario >> | @usuario | << Si/No >> |
| Comprobable | << Comentario >> | @usuario | << Si/No >> |

---

## HU002: Reserva de Boletas y Selección de Pago
| Identificador | HU002 |
| :--- | :--- |
| **Nombre** | Comprar y reservar boletas |
| **Descripción** | **Como** usuario final, **quiero** navegar por el catálogo de eventos, seleccionar el de mi interés, elegir la zona y cantidad de boletas e ingresar mis datos de identificación, **para** generar una reserva temporal y elegir el método de pago (Tarjeta de Crédito, Débito o PSE) que utilizaré para finalizar la transacción. |
| **Criterios de aceptación** | * El usuario debe poder seleccionar el evento, la zona y el número de boletas de forma intuitiva.<br>* Se permite la selección de boletas de diferentes zonas en una misma transacción.<br>* El sistema debe validar que el número de boletas por usuario (identificación única) no exceda el límite máximo de 10.<br>* El registro de la compra debe capturar obligatoriamente: Nombre completo y Número de identificación.<br>* Al procesar la reserva, el sistema debe ofrecer las opciones de pago: Tarjeta de Crédito, Tarjeta Débito y PSE. |
| **Mockups** |  |
| **Autor** | @Cristhian Corredor |

### Revisión (INVEST)
| Criterio | Comentario | Realizado por | Solucionado |
| :--- | :--- | :--- | :--- |
| Completo | << Comentario >> | @usuario | << Si/No >> |
| Consistente | << Comentario >> | @usuario | << Si/No >> |
| Negociable | << Comentario >> | @usuario | << Si/No >> |
| Valiosa | << Comentario >> | @usuario | << Si/No >> |
| Estimable | << Comentario >> | @usuario | << Si/No >> |
| Pequeña | << Comentario >> | @usuario | << Si/No >> |
| Comprobable | << Comentario >> | @usuario | << Si/No >> |

---

## HU003: Reporte de Pago y Confirmación de Venta
| Identificador | HU003 |
| :--- | :--- |
| **Nombre** | Reportar pago de boletas reservadas |
| **Descripción** | **Como** comprador con una reserva vigente, **quiero** ingresar mi número de identificación y el comprobante de pago con el valor respectivo, **para** que el sistema concilie la información y asigne permanentemente las boletas a mi nombre, cambiando su estado de "Reservada" a "Pagada". |
| **Criterios de aceptación** | * El sistema debe solicitar el Número de Identificación para validar si existe una reserva asociada.<br>* Si existe la reserva, el usuario podrá registrar el Número de Comprobante y el Valor Pagado.<br>* Si el valor reportado coincide exactamente con el valor total de las boletas reservadas, el estado debe cambiar a "Pagada" y las boletas se asignan al comprador.<br>* En caso de error en el valor o comprobante, se debe notificar al usuario y mantener el estado de "Reservada". |
| **Mockups** |  |
| **Autor** | @Cristhian Corredor |

### Revisión (INVEST)
| Criterio | Comentario | Realizado por | Solucionado |
| :--- | :--- | :--- | :--- |
| Completo | << Comentario >> | @usuario | << Si/No >> |
| Consistente | << Comentario >> | @usuario | << Si/No >> |
| Negociable | << Comentario >> | @usuario | << Si/No >> |
| Valiosa | << Comentario >> | @usuario | << Si/No >> |
| Estimable | << Comentario >> | @usuario | << Si/No >> |
| Pequeña | << Comentario >> | @usuario | << Si/No >> |
| Comprobable | << Comentario >> | @usuario | << Si/No >> |

---

## HU004: Gestión de Tiempo y Liberación de Reservas
| Identificador | HU004 |
| :--- | :--- |
| **Nombre** | Liberación automática de reservas expiradas |
| **Descripción** | **Como** sistema de gestión, **quiero** monitorear las reservas que no han sido pagadas en un lapso de 24 horas, **para** que las boletas vuelvan a estar disponibles en el inventario general y otros usuarios puedan adquirirlas. |
| **Criterios de aceptación** | * El sistema debe marcar el tiempo exacto (timestamp) de creación de cada reserva.<br>* Si transcurren 24 horas sin que se registre un pago exitoso (HU003), la reserva debe anularse automáticamente.<br>* Las boletas asociadas a la reserva anulada deben volver a estar disponibles en el catálogo de eventos para su venta.<br>* El sistema debe actualizar el contador de boletas disponibles por localidad de forma inmediata tras la liberación. |
| **Mockups** | N/A (Proceso de Backend) |
| **Autor** | @Cristhian Corredor |

### Revisión (INVEST)
| Criterio | Comentario | Realizado por | Solucionado |
| :--- | :--- | :--- | :--- |
| Completo | << Comentario >> | @usuario | << Si/No >> |
| Consistente | << Comentario >> | @usuario | << Si/No >> |
| Negociable | << Comentario >> | @usuario | << Si/No >> |
| Valiosa | << Comentario >> | @usuario | << Si/No >> |
| Estimable | << Comentario >> | @usuario | << Si/No >> |
| Pequeña | << Comentario >> | @usuario | << Si/No >> |
| Comprobable | << Comentario >> | @usuario | << Si/No >> |

---

## HU005: Visualización de Compras y Estados
| Identificador | HU005 |
| :--- | :--- |
| **Nombre** | Listar historial y estado de compras |
| **Descripción** | **Como** cliente registrado, **quiero** consultar un listado detallado de todas mis compras y reservas, **para** verificar el estado actual de cada una ("Reservada" o "Pagada"), ver los detalles del evento, las ubicaciones adquiridas y el valor total de la transacción. |
| **Criterios de aceptación** | * El sistema debe permitir la consulta filtrando por el número de identificación del usuario.<br>* La lista debe mostrar: Nombre del evento, Cantidad de boletas, Ubicaciones (Zonas), Valor total (pagado o pendiente) y Estado.<br>* Los estados permitidos para visualizar son exclusivamente "RESERVADA" y "PAGADA".<br>* Si el listado tiene muchos registros, el sistema debe implementar un scroll o paginación para facilitar la lectura. |
| **Mockups** |  |
| **Autor** | @Cristhian Corredor |

### Revisión (INVEST)
| Criterio | Comentario | Realizado por | Solucionado |
| :--- | :--- | :--- | :--- |
| Completo | << Comentario >> | @usuario | << Si/No >> |
| Consistente | << Comentario >> | @usuario | << Si/No >> |
| Negociable | << Comentario >> | @usuario | << Si/No >> |
| Valiosa | << Comentario >> | @usuario | << Si/No >> |
| Estimable | << Comentario >> | @usuario | << Si/No >> |
| Pequeña | << Comentario >> | @usuario | << Si/No >> |
| Comprobable | << Comentario >> | @usuario | << Si/No >> |

---

## HU006: Catálogo de Disponibilidad de Eventos
| Identificador | HU006 |
| :--- | :--- |
| **Nombre** | Listado de eventos disponibles |
| **Descripción** | **Como** usuario interesado, **quiero** visualizar la lista completa de eventos activos en el sistema con su información básica, **para** conocer la fecha, nombre del evento y disponibilidad de boletas por zona antes de proceder a realizar una reserva. |
| **Criterios de aceptación** | * El sistema debe mostrar el listado de todos los eventos vigentes.<br>* Por cada evento se debe visualizar: Fecha del evento, Nombre del evento y Boletas disponibles desglosadas por localidad (Zona A, B, C).<br>* Cada evento en la lista debe incluir un botón o enlace que redirija directamente al módulo de reserva de boletas (HU002).<br>* Si un evento no tiene boletas disponibles, el sistema debe indicarlo visualmente pero mantener la información informativa. |
| **Mockups** |  |
| **Autor** | @Cristhian Corredor |

### Revisión (INVEST)
| Criterio | Comentario | Realizado por | Solucionado |
| :--- | :--- | :--- | :--- |
| Completo | << Comentario >> | @usuario | << Si/No >> |
| Consistente | << Comentario >> | @usuario | << Si/No >> |
| Negociable | << Comentario >> | @usuario | << Si/No >> |
| Valiosa | << Comentario >> | @usuario | << Si/No >> |
| Estimable | << Comentario >> | @usuario | << Si/No >> |
| Pequeña | << Comentario >> | @usuario | << Si/No >> |
| Comprobable | << Comentario >> | @usuario | << Si/No >> |