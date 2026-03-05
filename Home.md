# Historias de Usuario - Sistema de Venta de Boletas

## Índice de Historias (Backlog)
| Código | Nombre | PU | Prioridad | Responsable |
| :--- | :--- | :--- | :--- | :--- |
| [HU001](#hu001-crear-nuevo-evento) | Crear nuevo evento | L | Alta | @Cristhian Corredor |
| [HU002](#hu002-comprar-y-reservar-boletas) | Comprar y reservar boletas | L | Alta | @Cristhian Corredor |
| [HU003](#hu003-reportar-pago-de-reserva) | Reportar pago de reserva | M | Media | @Cristhian Corredor |
| [HU004](#hu004-liberación-automática-de-reservas-expiradas) | Liberación automática | S | Media | @Cristhian Corredor |
| [HU005](#hu005-listar-historial-y-estado-de-compras) | Listar historial de compras | M | Baja | @Cristhian Corredor |
| [HU006](#hu006-listado-de-eventos-disponibles) | Listado de eventos | S | Media | @Cristhian Corredor |

---

## HU001: Crear nuevo evento
| Identificador | HU001 |
| :--- | :--- |
| **Nombre** | Crear nuevo evento |
| **Descripción** | **Como** administrador del sistema, **quiero** registrar un nuevo evento capturando toda su información logística (fecha, hora, nombre, lugar, patrocinador) y operativa (aforo por zonas y precios), **para** habilitar la venta al público asegurando que el inventario global no supere las 10,000 unidades y que existan exactamente tres zonas de precios predefinidas: Zona A ($200.000), Zona B ($100.000) y Zona C ($50.000). |
| **Criterios de aceptación** | * El campo Nombre del evento, Fecha, Hora, Lugar y Patrocinador no deben estar vacíos.<br>* Se debe validar que la cantidad total de boletas no exceda las 10,000 unidades.<br>* Se deben definir obligatoriamente 3 ubicaciones con sus respectivos precios.<br>* La sumatoria de boletas por ubicación debe coincidir con el número total de boletas del evento.<br>* El nuevo evento debe aparecer en la lista de eventos disponibles tras su creación. |
| **Mockups** | ![Formulario Creación](URL_DE_TU_IMAGEN_MOCKUP) |
| **Autor** | @Cristhian Corredor |

### Revisión
| Criterio | Comentario | Realizado por | Solucionado |
| :--- | :--- | :--- | :--- |
| Completo | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Consistente | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Negociable | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Valiosa | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Estimable | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Pequeña | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Comprobable | << Comentario >> | @Cristhian Corredor | << Si/No >> |

---

## HU002: Comprar y reservar boletas
| Identificador | HU002 |
| :--- | :--- |
| **Nombre** | Comprar y reservar boletas |
| **Descripción** | **Como** usuario final, **quiero** seleccionar un evento, elegir la zona y la cantidad de boletas e ingresar mis datos personales, **para** generar una reserva temporal y elegir un método de pago (Tarjeta de Crédito, Débito o PSE) para concretar la compra. |
| **Criterios de aceptación** | * El sistema debe permitir seleccionar el evento, la zona y el número de boletas.<br>* Se debe validar que un mismo número de identificación no compre más de 10 boletas en total.<br>* Los campos Nombre y Número de identificación son obligatorios para el registro.<br>* El sistema debe permitir seleccionar el método de pago entre las opciones: Tarjeta Crédito, Débito o PSE.<br>* Al finalizar, el sistema debe informar que la boleta queda en estado "RESERVADA". |
| **Mockups** | ![Interfaz Reserva](URL_DE_TU_IMAGEN_MOCKUP) |
| **Autor** | @Cristhian Corredor |

### Revisión
| Criterio | Comentario | Realizado por | Solucionado |
| :--- | :--- | :--- | :--- |
| Completo | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Consistente | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Negociable | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Valiosa | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Estimable | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Pequeña | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Comprobable | << Comentario >> | @Cristhian Corredor | << Si/No >> |

---

## HU003: Reportar pago de reserva
| Identificador | HU003 |
| :--- | :--- |
| **Nombre** | Reportar pago de reserva |
| **Descripción** | **Como** comprador con boletas reservadas, **quiero** registrar mi número de identificación y el comprobante del pago realizado, **para** que el sistema valide el monto y asigne definitivamente las boletas a mi nombre. |
| **Criterios de aceptación** | * El sistema debe solicitar el número de identificación para buscar la reserva.<br>* Se debe permitir registrar el número de comprobante y el valor pagado.<br>* Si el valor pagado coincide con el valor total de las boletas, el estado debe cambiar a "PAGADA".<br>* Si el valor no coincide, se debe notificar al usuario y no realizar la asignación.<br>* Solo las boletas con pago confirmado deben asignarse formalmente al comprador. |
| **Mockups** | ![Reporte Pago](URL_DE_TU_IMAGEN_MOCKUP) |
| **Autor** | @Cristhian Corredor |

### Revisión
| Criterio | Comentario | Realizado por | Solucionado |
| :--- | :--- | :--- | :--- |
| Completo | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Consistente | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Negociable | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Valiosa | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Estimable | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Pequeña | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Comprobable | << Comentario >> | @Cristhian Corredor | << Si/No >> |

---

## HU004: Liberación automática de reservas expiradas
| Identificador | HU004 |
| :--- | :--- |
| **Nombre** | Liberación automática |
| **Descripción** | **Como** sistema de gestión, **quiero** monitorear las reservas que no han sido pagadas en un periodo de 24 horas, **para** liberar ese inventario y permitir que otros usuarios puedan adquirir las boletas. |
| **Criterios de aceptación** | * El sistema debe controlar el tiempo de vida de cada reserva (máximo 24 horas).<br>* Si no se registra el pago en ese lapso, las boletas deben quedar disponibles nuevamente.<br>* El proceso de liberación debe actualizar el stock disponible por localidad automáticamente.<br>* No se requiere intervención manual para la liberación de inventario expirado. |
| **Mockups** | N/A (Proceso de Background) |
| **Autor** | @Cristhian Corredor |

### Revisión
| Criterio | Comentario | Realizado por | Solucionado |
| :--- | :--- | :--- | :--- |
| Completo | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Consistente | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Negociable | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Valiosa | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Estimable | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Pequeña | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Comprobable | << Comentario >> | @Cristhian Corredor | << Si/No >> |

---

## HU005: Listar historial y estado de compras
| Identificador | HU005 |
| :--- | :--- |
| **Nombre** | Listar historial de compras |
| **Descripción** | **Como** usuario, **quiero** consultar el listado de mis compras realizadas y verificar su estado actual, **para** tener claridad sobre qué boletas tengo reservadas o pagadas y los detalles de los eventos. |
| **Criterios de aceptación** | * La consulta debe realizarse mediante el número de identificación del usuario.<br>* El listado debe mostrar: Nombre del evento, cantidad de boletas, ubicaciones y valor total (pagado o por pagar).<br>* Se debe visualizar claramente el estado: "RESERVADA" o "PAGADA".<br>* Si existen muchos registros, el sistema debe incluir un scroll para la visualización. |
| **Mockups** | ![Listado Compras](URL_DE_TU_IMAGEN_MOCKUP) |
| **Autor** | @Cristhian Corredor |

### Revisión
| Criterio | Comentario | Realizado por | Solucionado |
| :--- | :--- | :--- | :--- |
| Completo | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Consistente | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Negociable | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Valiosa | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Estimable | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Pequeña | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Comprobable | << Comentario >> | @Cristhian Corredor | << Si/No >> |

---

## HU006: Listado de eventos disponibles
| Identificador | HU006 |
| :--- | :--- |
| **Nombre** | Listado de eventos disponibles |
| **Descripción** | **Como** usuario interesado, **quiero** ver la lista de todos los eventos programados con su disponibilidad actual, **para** poder elegir uno y ser redirigido al proceso de reserva de boletas. |
| **Criterios de aceptación** | * Se debe visualizar el Nombre del evento y la Fecha.<br>* Se debe mostrar la cantidad de boletas disponibles desglosada por localidad (Zona A, B, C).<br>* Debe existir un enlace o botón para redirigir directamente a la pantalla de reserva de boletas.<br>* La lista debe actualizarse en tiempo real conforme se realicen o expiren reservas. |
| **Mockups** | ![Lista Eventos](URL_DE_TU_IMAGEN_MOCKUP) |
| **Autor** | @Cristhian Corredor |

### Revisión
| Criterio | Comentario | Realizado por | Solucionado |
| :--- | :--- | :--- | :--- |
| Completo | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Consistente | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Negociable | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Valiosa | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Estimable | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Pequeña | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Comprobable | << Comentario >> | @Cristhian Corredor | << Si/No >> |