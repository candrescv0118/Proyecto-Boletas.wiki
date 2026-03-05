# 📋 Sistema de Gestión de Boletería - Backlog de Historias de Usuario

A continuación se presentan las 15 historias de usuario que componen el núcleo del sistema, diseñadas bajo la metodología **INVEST**.

## 📊 Índice de Historias (Backlog)

| Código | Nombre | PU | Prioridad | Responsable |
| :--- | :--- | :--- | :--- | :--- |
| [HU001](#hu001-definición-de-identidad-y-logística) | Definición logística del evento | S | Alta | @Cristhian Corredor |
| [HU002](#hu002-configuración-de-capacidad-de-aforo) | Configuración de aforo total | S | Alta | @Cristhian Corredor |
| [HU003](#hu003-segmentación-de-localidades-y-precios) | Segmentación de localidades | M | Alta | @Cristhian Corredor |
| [HU004](#hu004-validación-de-integridad-de-inventario) | Validación límite 10k boletas | XS | Alta | @Cristhian Corredor |
| [HU005](#hu005-catálogo-maestro-de-eventos-activos) | Catálogo maestro de eventos | M | Media | @Cristhian Corredor |
| [HU006](#hu006-monitor-de-disponibilidad-por-zona) | Monitor de stock por zona | S | Media | @Cristhian Corredor |
| [HU007](#hu007-gestión-de-reserva-multizona) | Reserva multizona | L | Alta | @Cristhian Corredor |
| [HU008](#hu008-captura-de-identidad-del-comprador) | Captura identidad comprador | S | Alta | @Sebastian Idarraga |
| [HU009](#hu009-control-de-políticas-anti-acaparamiento) | Límite 10 boletas por usuario | S | Alta | @Sebastian Idarraga |
| [HU010](#hu010-interfaz-de-pasarela-de-pagos) | Interfaz de medios de pago | M | Alta | @Sebastian Idarraga |
| [HU011](#hu011-sistema-de-cronometría-de-reservas) | Cronometría de reserva (24h) | L | Media | @Sebastian Idarraga |
| [HU012](#hu012-módulo-de-notificación-de-pago) | Módulo de reporte de pago | M | Alta | @Sebastian Idarraga |
| [HU013](#hu013-motor-de-conciliación-financiera) | Motor de conciliación | L | Alta | @Sebastian Idarraga |
| [HU014](#hu014-tablero-de-historial-y-trazabilidad) | Trazabilidad de compras | M | Baja | @Sebastian Idarraga |
| [HU015](#hu015-documentación-del-modelo-conceptual) | Diagrama de clases UML | M | Media | @Sebastian Idarraga |

---

## HU001: Definición de Identidad y Logística
| Identificador | HU001 |
| :--- | :--- |
| **Nombre** | Definición logística del evento |
| **Descripción** | **Como** administrador del sistema, **quiero** registrar los atributos logísticos esenciales (Nombre, Fecha, Hora, Lugar y Patrocinador), **para** que el evento sea correctamente identificado y promocionado. Se requiere una validación estricta de formatos de fecha y campos obligatorios para evitar inconsistencias en el catálogo público. |
| **Criterios de aceptación** | * El sistema debe impedir el guardado si hay campos nulos.<br>* El campo Fecha debe usar el formato (DD/MM/AAAA) y ser superior al día actual.<br>* Se debe confirmar la creación con un ID único generado automáticamente. |
| **Mockups** |  |
| **Autor** | @Cristhian Corredor |

### Revisión
| Criterio | Comentario | Realizado por | Solucionado |
| :--- | :--- | :--- | :--- |
| Completo | << Comentario >> | @Cristhian Corredor | << Si/No >> |
| Consistente | << Comentario >> | @Cristhian Corredor | << Si/No >> |

---

## HU002: Configuración de Capacidad de Aforo
| Identificador | HU002 |
| :--- | :--- |
| **Nombre** | Configuración de aforo total |
| **Descripción** | **Como** administrador, **quiero** establecer la capacidad máxima permitida para el evento, **para** garantizar que la infraestructura del lugar soporte la asistencia y evitar problemas legales por sobrecupo. Este valor será el pivote para la distribución de boletas en las zonas comerciales. |
| **Criterios de aceptación** | * El sistema debe permitir solo valores numéricos positivos.<br>* El aforo configurado no puede ser modificado una vez iniciada la venta de boletas. |
| **Autor** | @Cristhian Corredor |

---

## HU003: Segmentación de Localidades y Precios
| Identificador | HU003 |
| :--- | :--- |
| **Nombre** | Segmentación de localidades y precios |
| **Descripción** | **Como** administrador, **quiero** configurar el aforo específico para las tres zonas obligatorias (A, B y C) vinculando sus precios de $200k, $100k y $50k respectivamente, **para** ofrecer una oferta diversificada a los usuarios según su capacidad adquisitiva. |
| **Criterios de aceptación** | * El sistema debe validar la existencia de las 3 zonas.<br>* Los precios deben cargarse por defecto según la regla de negocio establecida. |
| **Autor** | @Cristhian Corredor |

---

## HU004: Validación de Integridad de Inventario
| Identificador | HU004 |
| :--- | :--- |
| **Nombre** | Validación de límite 10,000 boletas |
| **Descripción** | **Como** servicio de validación de backend, **quiero** sumar las cantidades asignadas a cada zona y contrastarlas contra el límite técnico de 10,000 unidades, **para** asegurar que la carga transaccional del sistema se mantenga dentro de los parámetros de rendimiento diseñados. |
| **Criterios de aceptación** | * El sistema debe bloquear la creación del evento si la suma > 10,000.<br>* Debe disparar una alerta sonora o visual en la interfaz administrativa. |
| **Autor** | @Cristhian Corredor |

---

## HU005: Catálogo Maestro de Eventos Activos
| Identificador | HU005 |
| :--- | :--- |
| **Nombre** | Catálogo maestro de eventos |
| **Descripción** | **Como** usuario final, **quiero** visualizar una galería organizada de eventos disponibles con su información básica, **para** decidir a qué espectáculo deseo asistir. El catálogo debe ser dinámico y mostrar solo eventos que aún tengan stock o estén vigentes por fecha. |
| **Criterios de aceptación** | * Los eventos deben mostrar: Título, Fecha y Ubicación.<br>* Debe incluir un call-to-action de "Reservar Ahora". |
| **Mockups** |  |
| **Autor** | @Cristhian Corredor |

---

## HU006: Monitor de Disponibilidad por Zona
| Identificador | HU006 |
| :--- | :--- |
| **Nombre** | Monitor de stock por zona |
| **Descripción** | **Como** usuario interesado, **quiero** consultar la disponibilidad numérica de entradas en la Zona A, B y C, **para** no perder tiempo intentando comprar en una localidad que ya se encuentra agotada o con sobre-reserva. |
| **Criterios de aceptación** | * Mostrar el conteo exacto de boletas libres.<br>* Refrescar la disponibilidad cada vez que se carga la página del evento. |
| **Autor** | @Cristhian Corredor |

---

## HU007: Gestión de Reserva Multizona
| Identificador | HU007 |
| :--- | :--- |
| **Nombre** | Reserva de boletas multizona |
| **Descripción** | **Como** usuario, **quiero** seleccionar diferentes cantidades de boletas en distintas zonas (Ej: 1 en A y 2 en C) en un único pedido, **para** facilitar la compra grupal cuando los asistentes tienen diferentes preferencias de ubicación dentro del recinto. |
| **Criterios de aceptación** | * Permitir la adición de múltiples zonas al resumen de compra.<br>* Calcular el subtotal por zona y el total de la transacción automáticamente. |
| **Mockups** |  |
| **Autor** | @Cristhian Corredor |

---

## HU008: Captura de Identidad del Comprador
| Identificador | HU008 |
| :--- | :--- |
| **Nombre** | Captura de identidad del comprador |
| **Descripción** | **Como** usuario, **quiero** ingresar mi nombre legal y número de identificación en el checkout, **para** que las entradas queden registradas bajo mi titularidad y evitar fraudes o suplantaciones en el ingreso al evento. |
| **Criterios de aceptación** | * Campos obligatorios: Nombre y Cédula/ID.<br>* El campo ID debe aceptar únicamente caracteres numéricos. |
| **Autor** | @Sebastian Idarraga |

---

## HU009: Control de Políticas Anti-Acaparamiento
| Identificador | HU009 |
| :--- | :--- |
| **Nombre** | Límite de 10 boletas por usuario |
| **Descripción** | **Como** sistema de seguridad, **quiero** validar que la identificación ingresada no supere el tope de 10 boletas totales por evento, **para** mitigar el riesgo de reventa masiva y garantizar una distribución justa de las entradas entre el público. |
| **Criterios de aceptación** | * Sumar reservas previas + intento de compra actual.<br>* Bloquear transacción si el total excede 10. |
| **Autor** | @Sebastian Idarraga |

---

## HU010: Interfaz de Pasarela de Pagos
| Identificador | HU010 |
| :--- | :--- |
| **Nombre** | Interfaz de selección de medios de pago |
| **Descripción** | **Como** usuario, **quiero** elegir entre Tarjeta Crédito, Débito o PSE en el paso final del checkout, **para** utilizar el canal financiero que más se ajuste a mis necesidades y seguridad bancaria personal. |
| **Criterios de aceptación** | * Mostrar iconos legibles de cada medio de pago.<br>* Redirigir a la interfaz de captura de datos financieros según la opción elegida. |
| **Autor** | @Sebastian Idarraga |

---

## HU011: Sistema de Cronometría de Reservas
| Identificador | HU011 |
| :--- | :--- |
| **Nombre** | Cronometría de reserva (24h) |
| **Descripción** | **Como** motor de base de datos, **quiero** asignar un timestamp de expiración de 24 horas a cada reserva generada, **para** garantizar que el stock no pagado regrese al mercado y el flujo de ventas no se vea interrumpido por transacciones abandonadas. |
| **Criterios de aceptación** | * Marcar boletas como "Reservada".<br>* Programar tarea automática (cron) para liberar boletas tras 24h sin pago. |
| **Autor** | @Sebastian Idarraga |

---

## HU012: Módulo de Notificación de Pago
| Identificador | HU012 |
| :--- | :--- |
| **Nombre** | Módulo de reporte de comprobante |
| **Descripción** | **Como** usuario con reserva activa, **quiero** ingresar el número de referencia de mi comprobante y el monto transferido, **para** que el equipo administrativo o el sistema procedan con la verificación manual o automática de mis fondos. |
| **Criterios de aceptación** | * Formulario de carga de número de comprobante.<br>* El sistema debe localizar la reserva mediante la identificación del usuario. |
| **Autor** | @Sebastian Idarraga |

---

## HU013: Motor de Conciliación Financiera
| Identificador | HU013 |
| :--- | :--- |
| **Nombre** | Motor de conciliación de pagos |
| **Descripción** | **Como** sistema contable, **quiero** contrastar el valor reportado por el usuario con el valor liquidado en la reserva, **para** actualizar el estado de las entradas a "PAGADA" de manera segura y definitiva, emitiendo el comprobante digital correspondiente. |
| **Criterios de aceptación** | * Solo se cambia a "PAGADA" si la diferencia es cero.<br>* Notificar al usuario vía pantalla el cambio de estado exitoso. |
| **Autor** | @Sebastian Idarraga |

---

## HU014: Tablero de Historial y Trazabilidad
| Identificador | HU014 |
| :--- | :--- |
| **Nombre** | Trazabilidad de compras de usuario |
| **Descripción** | **Como** usuario, **quiero** consultar un tablero histórico de mis interacciones con el sistema usando mi ID, **para** verificar si mis boletas están confirmadas, descargarlas o ver cuánto tiempo queda para que expire una reserva pendiente de pago. |
| **Criterios de aceptación** | * Mostrar tabla con: Evento, Cantidad, Zonas, Valor y Estado.<br>* Habilitar scroll para usuarios con historial extenso. |
| **Mockups** |  |
| **Autor** | @Sebastian Idarraga |

---

## HU015: Documentación del Modelo Conceptual
| Identificador | HU015 |
| :--- | :--- |
| **Nombre** | Diagrama de clases UML |
| **Descripción** | **Como** arquitecto de software, **quiero** mantener actualizado el diagrama de clases que incluya las entidades Evento, Boleta, Zona, Usuario y Pago, **para** facilitar la escalabilidad del sistema y la inducción de nuevos desarrolladores al equipo técnico. |
| **Criterios de aceptación** | * Incluir relaciones 1:N entre Evento y Zonas.<br>* Incluir estados de la entidad Boleta (Libre, Reservada, Pagada). |
| **Autor** | @Sebastian Idarraga |