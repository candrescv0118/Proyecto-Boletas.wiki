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
| **Descripción** | **Como** usuario final, **quiero** seleccionar un evento, elegir la zona y la cantidad de boletas e ingresar mis datos personales