# Sistema de Gestión de Boletería - Especificación Detallada (15 HUs)

## Índice de Historias (Backlog)
| Código | Nombre | PU | Prioridad | Responsable |
| :--- | :--- | :--- | :--- | :--- |
| [HU001](#hu001-registro-de-información-logística-del-evento) | Registro logístico de evento | S | Alta | @Cristhian Corredor |
| [HU002](#hu002-gestión-de-aforo-y-capacidad-máxima) | Gestión de aforo máximo | S | Alta | @Cristhian Corredor |
| [HU003](#hu003-configuración-de-localidades-y-precios) | Configuración de precios | M | Alta | @Cristhian Corredor |
| [HU004](#hu004-control-de-restricción-técnica-de-inventario) | Restricción de 10k boletas | XS | Alta | @Cristhian Corredor |
| [HU005](#hu005-catálogo-público-de-eventos-activos) | Catálogo de eventos | M | Media | @Cristhian Corredor |
| [HU006](#hu006-disponibilidad-dinámica-por-ubicación) | Disponibilidad por zona | S | Media | @Cristhian Corredor |
| [HU007](#hu007-selección-multizona-en-la-reserva) | Reserva multizona | L | Alta | @Cristhian Corredor |
| [HU008](#hu008-captura-de-datos-personales-del-cliente) | Captura de datos cliente | S | Alta | @Sebastian Idarraga |
| [HU009](#hu009-límite-de-compra-por-identificación) | Límite de 10 boletas/user | S | Alta | @Sebastian Idarraga |
| [HU010](#hu010-pasarela-de-selección-de-métodos-de-pago) | Métodos de pago | M | Alta | @Sebastian Idarraga |
| [HU011](#hu011-temporizador-de-reserva-y-bloqueo-de-stock) | Temporizador 24h | L | Media | @Sebastian Idarraga |
| [HU012](#hu012-módulo-de-reporte-de-comprobante-de-pago) | Reporte de comprobante | M | Alta | @Sebastian Idarraga |
| [HU013](#hu013-validación-y-conciliación-de-pagos-exitosos) | Conciliación de pago | L | Alta | @Sebastian Idarraga |
| [HU014](#hu014-historial-de-transacciones-y-estados) | Historial de usuario | M | Baja | @Sebastian Idarraga |
| [HU015](#hu015-documentación-técnica-del-modelo-de-clases) | Diagrama de clases | M | Media | @Sebastian Idarraga |

---

## HU001: Registro de información logística del evento
| Identificador | HU001 |
| :--- | :--- |
| **Nombre** | Registro logístico del evento |
| **Descripción** | **Como** administrador del sistema, **quiero** registrar los datos básicos de un evento (Nombre, Fecha, Hora, Lugar y Patrocinador), **para** que el evento tenga una identidad clara y los usuarios puedan identificarlo fácilmente en el portal de ventas. El sistema debe asegurar que no existan campos vacíos para garantizar la integridad de la información. |
| **Criterios de aceptación** | * El sistema debe validar que el nombre del evento sea único.<br>* La fecha del evento no puede ser anterior a la fecha actual del servidor.<br>* Se debe confirmar el guardado mediante un mensaje de éxito. |
| **Mockups** |  |
| **Autor** | @Cristhian Corredor |

---

## HU002: Gestión de aforo y capacidad máxima
| Identificador | HU002 |
| :--- | :--- |
| **Nombre** | Gestión de aforo máximo |
| **Descripción** | **Como** administrador, **quiero** definir la capacidad total de asistentes permitidos en el evento, **para** garantizar la seguridad del lugar y evitar la sobreventa de entradas. Este valor servirá como el límite superior para la distribución posterior de boletas por cada zona. |
| **Criterios de aceptación** | * El sistema debe permitir solo valores numéricos enteros.<br>* El valor ingresado debe guardarse como el atributo `capacidad_maxima` en la entidad Evento. |
| **Mockups** |  |
| **Autor** | @Cristhian Corredor |

---

## HU003: Configuración de localidades y precios
| Identificador | HU003 |
| :--- | :--- |
| **Nombre** | Configuración de precios por zona |
| **Descripción** | **Como** administrador, **quiero** configurar obligatoriamente las tres zonas del evento (A, B y C) con sus precios fijos de $200.000, $100.000 y $50.000 respectivamente, **para** que el sistema pueda calcular automáticamente los totales durante el proceso de compra de los clientes. |
| **Criterios de aceptación** | * No se debe permitir la creación del evento si no se definen las tres zonas.<br>* Los precios deben ser inmodificables por el usuario para cumplir con el requerimiento de negocio. |
| **Mockups** |  |
| **Autor** | @Cristhian Corredor |

---

## HU004: Control de restricción técnica de inventario
| Identificador | HU004 |
| :--- | :--- |
| **Nombre** | Restricción de 10,000 boletas |
| **Descripción** | **Como** sistema de control, **quiero** validar que la suma de las boletas asignadas a la Zona A, Zona B y Zona C no exceda las 10,000 unidades, **para** asegurar la estabilidad del sistema y cumplir con las limitaciones de capacidad técnica definidas para este proyecto. |
| **Criterios de aceptación** | * El sistema debe mostrar un error en tiempo real si la suma > 10,000.<br>* Se debe bloquear el botón "Guardar Evento" hasta que la validación sea exitosa. |
| **Mockups** |  |
| **Autor** | @Cristhian Corredor |

---

## HU005: Catálogo público de eventos activos
| Identificador | HU005 |
| :--- | :--- |
| **Nombre** | Catálogo de eventos disponibles |
| **Descripción** | **Como** usuario final, **quiero** visualizar una lista de todos los eventos que tienen boletas disponibles, **para** poder navegar entre las diferentes opciones culturales o deportivas y seleccionar la que más me interese para asistir. |
| **Criterios de aceptación** | * La lista debe mostrar: Nombre, Fecha, Lugar y un botón de "Ver Disponibilidad".<br>* Los eventos cuya fecha ya pasó deben ocultarse automáticamente del catálogo. |
| **Mockups** |  |
| **Autor** | @Cristhian Corredor |

---

## HU006: Disponibilidad dinámica por ubicación
| Identificador | HU006 |
| :--- | :--- |
| **Nombre** | Disponibilidad por zona en tiempo real |
| **Descripción** | **Como** usuario, **quiero** ver cuántas boletas quedan disponibles específicamente en la Zona A, B y C de un evento seleccionado, **para** tomar una decisión de compra basada en mi presupuesto y en el stock real antes de iniciar el proceso de registro. |
| **Criterios de aceptación** | * El stock mostrado debe descontar las boletas en estado "Reservada" y "Pagada".<br>* Si una zona llega a 0, debe mostrarse la etiqueta "Agotado". |
| **Mockups** |  |
| **Autor** | @Cristhian Corredor |

---

## HU007: Selección multizona en la reserva
| Identificador | HU007 |
| :--- | :--- |
| **Nombre** | Selección de boletas en múltiples zonas |
| **Descripción** | **Como** usuario, **quiero** tener la posibilidad de agregar a mi carrito de compra boletas de diferentes zonas (ej. 2 de Zona A y 1 de Zona B), **para** gestionar un solo proceso de pago aunque mis acompañantes se ubiquen en diferentes localidades. |
| **Criterios de aceptación** | * El sistema debe permitir agregar múltiples ítems al carrito antes de proceder al checkout.<br>* Se debe mostrar un subtotal desglosado por zona y un total general. |
| **Mockups** |  |
| **Autor** | @Cristhian Corredor |

---

## HU008: Captura de datos personales del cliente
| Identificador | HU008 |
| :--- | :--- |
| **Nombre** | Registro de datos del comprador |
| **Descripción** | **Como** usuario, **quiero** ingresar mi nombre completo y mi número de identificación único en el formulario de compra, **para** que la reserva quede vinculada legalmente a mi identidad y pueda realizar reclamos o consultas posteriores con mis datos. |
| **Criterios de aceptación** | * El campo identificación debe validar que solo contenga números.<br>* El nombre no debe permitir caracteres especiales. |
| **Mockups** |  |
| **Autor** | @Sebastian Idarraga |

---

## HU009: Límite de compra por identificación
| Identificador | HU009 |
| :--- | :--- |
| **Nombre** | Límite de 10 boletas por usuario |
| **Descripción** | **Como** sistema de seguridad, **quiero** verificar que el número de identificación ingresado no posea más de 10 boletas asociadas (sumando reservas actuales y compras previas), **para** prevenir prácticas de acaparamiento o reventa ilegal de entradas. |
| **Criterios de aceptación** | * Al intentar agregar más de 10 boletas, el sistema debe arrojar una alerta de "Límite excedido".<br>* Se debe validar contra la base de datos antes de permitir el paso a la pasarela de pago. |
| **Mockups** |  |
| **Autor** | @Sebastian Idarraga |

---

## HU010: Pasarela de selección de métodos de pago
| Identificador | HU010 |
| :--- | :--- |
| **Nombre** | Selección de métodos de pago |
| **Descripción** | **Como** usuario, **quiero** elegir entre Tarjeta de Crédito, Tarjeta de Débito o PSE como mi medio de pago preferido, **para** contar con diferentes alternativas financieras según mi disponibilidad de fondos y comodidad. |
| **Criterios de aceptación** | * El sistema debe mostrar los logos de los métodos de pago disponibles.<br>* Una vez seleccionado, se deben habilitar los campos correspondientes a cada entidad bancaria. |
| **Mockups** |  |
| **Autor** | @Sebastian Idarraga |

---

## HU011: Temporizador de reserva y bloqueo de stock
| Identificador | HU011 |
| :--- | :--- |
| **Nombre** | Temporizador de reserva 24 horas |
| **Descripción** | **Como** sistema de inventario, **quiero** que al momento de generar la reserva se inicie un temporizador de 24 horas, **para** asegurar que las boletas no queden bloqueadas indefinidamente. Si el pago no se reporta en este tiempo, el stock debe liberarse automáticamente para otros compradores. |
| **Criterios de aceptación** | * La boleta debe nacer con estado "Reservada".<br>* Se debe registrar la `fecha_expiracion` (Fecha actual + 24h) en la tabla de Reservas. |
| **Mockups** |  |
| **Autor** | @Sebastian Idarraga |

---

## HU012: Módulo de reporte de comprobante de pago
| Identificador | HU012 |
| :--- | :--- |
| **Nombre** | Registro de comprobante de pago |
| **Descripción** | **Como** usuario que ya realizó el pago fuera de línea o por transferencia, **quiero** ingresar el número de comprobante y el valor pagado en el sistema, **para** notificar a la administración que mi reserva debe ser validada y convertida en una compra final. |
| **Criterios de aceptación** | * El usuario debe ingresar su identificación para cargar sus reservas pendientes.<br>* El número de comprobante es un campo de texto obligatorio. |
| **Mockups** |  |
| **Autor** | @Sebastian Idarraga |

---

## HU013: Validación y conciliación de pagos exitosos
| Identificador | HU013 |
| :--- | :--- |
| **Nombre** | Conciliación de valores y asignación |
| **Descripción** | **Como** sistema, **quiero** comparar el valor reportado por el usuario contra el valor total de la reserva generada, **para** asegurar que el pago sea completo. Si la conciliación es exitosa, el estado de las boletas debe cambiar automáticamente a "Pagada" y vincularse definitivamente al usuario. |
| **Criterios de aceptación** | * Si el valor reportado < valor reserva, se debe mantener el estado "Reservada".<br>* Se debe generar un log de la transacción exitosa. |
| **Mockups** |  |
| **Autor** | @Sebastian Idarraga |

---

## HU014: Historial de transacciones y estados
| Identificador | HU014 |
| :--- | :--- |
| **Nombre** | Consulta de historial de compras |
| **Descripción** | **Como** usuario, **quiero** ingresar mi número de identificación en una sección de "Mis Compras" para ver un listado de mis eventos, boletas adquiridas, zonas, valores pagados y el estado actual (Reservada/Pagada), **para** tener un comprobante digital de mis movimientos. |
| **Criterios de aceptación** | * Se debe mostrar el listado en una tabla organizada por fecha.<br>* Si existen muchos registros, se debe habilitar una barra de desplazamiento (scroll). |
| **Mockups** |  |
| **Autor** | @Sebastian Idarraga |

---

## HU015: Documentación técnica del modelo de clases
| Identificador | HU015 |
| :--- | :--- |
| **Nombre** | Actualización del diagrama de clases |
| **Descripción** | **Como** responsable técnico del proyecto, **quiero** asegurar que el diagrama de clases de la aplicación se actualice según los requerimientos finales de venta y reserva, **para** garantizar que el código y la documentación arquitectónica sean consistentes y faciliten el mantenimiento futuro. |
| **Criterios de aceptación** | * El diagrama debe incluir las clases: Evento, Boleta, Zona, Usuario y Pago.<br>* Se deben representar correctamente las relaciones (ej. Un Evento tiene muchas Zonas). |
| **Mockups** |  |
| **Autor** | @Sebastian Idarraga |

### Revisión General (INVEST)
| Criterio | Comentario | Realizado por | Solucionado |
| :--- | :--- | :--- | :--- |
| Independiente | Cada historia puede desarrollarse por separado. | @equipo | Si |
| Negociable | Los detalles técnicos pueden ajustarse en el sprint. | @equipo | Si |
| Valiosa | Todas aportan al flujo de negocio de boletería. | @equipo | Si |
| Estimable | Tienen un alcance claro para ser puntuadas. | @equipo | Si |
| Sized (Small) | Divididas en 15 para no ser épicas. | @equipo | Si |
| Testeable | Cuentan con criterios de aceptación claros. | @equipo | Si |