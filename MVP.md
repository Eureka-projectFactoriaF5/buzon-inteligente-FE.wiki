# MVP - Negociación  
## Proyecto Buzón Inteligente

### 1. Objetivo del Proyecto
El buzón inteligente está diseñado para optimizar la recepción de paquetes y la gestión de entregas mediante un sistema automatizado. Gracias a su integración con la nube y el uso de credenciales permanentes de acceso, permite un flujo eficiente y seguro tanto para repartidores como para destinatarios, reduciendo errores y mejorando la experiencia del usuario.

---

### 2. Características Principales

#### Roles de Usuario
- **Usuario** (destinatario de paquetes)
- **Repartidor** (persona que realiza la entrega)

#### Registro de Usuarios
- Registro exclusivo desde la **app móvil** (sin validación).
- Datos requeridos: **nombre, apellidos, DNI, mail y contraseña**.

#### Login
- Autenticación por **mail y contraseña**.
- Opción de **“¿Ha olvidado su contraseña?”** para recuperación.

#### Credenciales
- Solo se utilizarán **credenciales permanentes** generadas por la web.
- La acción de recogida se valida mediante la introducción de la credencial.

#### Notificaciones
- Solo a través de la **app móvil (Android)**.

#### Compatibilidad de la App
- Solo para **dispositivos Android**.

#### Generación de Códigos de Acceso
- Generados automáticamente por la **web**.
- Asociados a paquetes específicos (misma compra = mismo código).
- Formulario para añadir un **nombre personalizado** al paquete o a cada uno dentro del mismo pedido.

#### Mis Pedidos
- Visualización de paquetes generados con información como:
  - Nombre del paquete
  - Código del pedido
  - Estado

#### Detalles del Pedido
- Al seleccionar un paquete se mostrarán:
  - Nombre del paquete
  - Código del pedido
  - Fecha del pedido
  - Estado (con nº del locker si fue entregado)

---

### Entrega por el Repartidor (Locker)

- El repartidor accede mediante la **pantalla táctil** del locker.
- Introduce el **código de acceso** proporcionado por el usuario.
- Si **no hay compartimentos disponibles**, se notifica en pantalla.
- Se selecciona el **tamaño del compartimento**. Si no hay espacio, se ofrecen alternativas.
- El sistema abre el compartimento automáticamente.
- Al cerrar la puerta, aparece un menú con opciones:
  - **Depositar otro paquete**
  - **Finalizar entrega**
  - **Cancelar entrega** (en caso de cierre accidental)

---

### Notificación al Destinatario
- Notificación **push en la app móvil**.
- Se muestran:
  - Fecha de entrega
  - Estado
  - Nombre asignado por el destinatario
  - Código de acceso
- El estado del paquete se actualiza a:
  - **Entregado**
  - **Entregado Parcialmente** (si solo se entrega parte de la compra)

---

### Identificación y Recogida de Paquetes (Locker)
- El usuario se identifica mediante su **código de entrega**.
- La app muestra los paquetes disponibles.
- El usuario selecciona mediante **checkbox** qué recoger.
- Se abren los compartimentos correspondientes.
- Al cierre, se ofrecen opciones:
  - **Confirmar recogida**
  - **Posponer recogida** (por peso o tamaño)
  - **Reabrir compartimento** (en caso de cierre accidental)

---

### 3. Infraestructura Técnica

#### Hardware
- Taquilla metálica modular con compartimentos de 4 tamaños:
  - **S:** 105 mm alto, 345 mm ancho, 475 mm fondo
  - **M:** 213 mm alto, 345 mm ancho, 475 mm fondo
  - **L:** 428 mm alto, 345 mm ancho, 475 mm fondo
  - **XL:** 643 mm alto, 345 mm ancho, 475 mm fondo
- Pantalla táctil ELO de **10,1" (1280 x 800 píxeles, 16:10)**
- Cerraduras electromecánicas
- **Apertura manual** con llave en caso de fallo
- **Cámara de seguridad opcional**
- Nomenclatura de lockers: numeración de **izquierda a derecha** y **de arriba a abajo**  
  Ejemplo:
1 | 2 | 3
4 | 5 | 6
7 | 8 | 9


#### Software de Usuario
- App Android con:
- Registro de usuario
- Generación de credenciales
- Consulta de estado de paquetes

- Estados posibles del paquete:
- **Pendiente**
- **Entrega fallida**
- **Entregado**
- **Entrega parcial**
- **Recogido**
- **Recogida parcial**
- **Pospuesto**
- **No recogido**

---

### Resumen Negociación con Eureka  
**[Viernes - 04/04/2025]**

#### Inicio con preguntas de los Product Owners

- **Interlocutor:** ¿Cómo vinculo el código de acceso a mi compra online, quién es el usuario?  
**Gonzalo:** Cualquier persona que compre online. La dirección del buzón se introduce en Amazon (u otra tienda) y se añade el código de entrega.

- **Interlocutor:** ¿Qué pasa si en un pedido con varios paquetes se entrega solo uno o la mitad?  
**Gonzalo:** Se usa el mismo código. Se puede indicar estado como **entregado parcial** o **recogido parcial**.

- **Interlocutor:** ¿Quién es el administrador?  
**Gonzalo:** Figura como el **presidente de la comunidad**, mantiene la taquilla, revisa alertas y configura tiempos máximos de recogida desde la app.

- **Interlocutor:** ¿Múltiples paquetes pueden ir en una sola taquilla si cabe todo?  
**Gonzalo:** No, **cada paquete va en su propio compartimento.**

- **Interlocutor:** ¿El hardware permite llamadas telefónicas (como se indica en el briefing)?  
**Gonzalo:** No. Si el código es erróneo, el repartidor puede contactar con el usuario por los medios disponibles. Se puede agregar **feedback visual en pantalla**.

---

### Sugerencias del Cliente tras mostrarle el diseño de Figma

- Añadir más información al código del paquete: el usuario debe poder **nombrar el paquete**.
- En el listado de paquetes debe aparecer: **código, estado y nombre del paquete**.
- Cuando el repartidor entrega varios paquetes del mismo pedido, al depositar uno debe **volver directamente a la selección del tamaño del siguiente paquete**, sin volver a la pantalla inicial.


#### Software de Usuario
- App Android con:
- Registro de usuario
- Generación de credenciales
- Consulta de estado de paquetes

- Estados posibles del paquete:
- **Pendiente**
- **Entrega fallida**
- **Entregado**
- **Entrega parcial**
- **Recogido**
- **Recogida parcial**
- **Pospuesto**
- **No recogido**

---

### Resumen Negociación con Eureka  
**[Viernes - 04/04/2025]**

#### Inicio con preguntas de los Product Owners

- **Interlocutor:** ¿Cómo vinculo el código de acceso a mi compra online, quién es el usuario?  
**Gonzalo:** Cualquier persona que compre online. La dirección del buzón se introduce en Amazon (u otra tienda) y se añade el código de entrega.

- **Interlocutor:** ¿Qué pasa si en un pedido con varios paquetes se entrega solo uno o la mitad?  
**Gonzalo:** Se usa el mismo código. Se puede indicar estado como **entregado parcial** o **recogido parcial**.

- **Interlocutor:** ¿Quién es el administrador?  
**Gonzalo:** Figura como el **presidente de la comunidad**, mantiene la taquilla, revisa alertas y configura tiempos máximos de recogida desde la app.

- **Interlocutor:** ¿Múltiples paquetes pueden ir en una sola taquilla si cabe todo?  
**Gonzalo:** No, **cada paquete va en su propio compartimento.**

- **Interlocutor:** ¿El hardware permite llamadas telefónicas (como se indica en el briefing)?  
**Gonzalo:** No. Si el código es erróneo, el repartidor puede contactar con el usuario por los medios disponibles. Se puede agregar **feedback visual en pantalla**.

---

### Sugerencias del Cliente tras mostrarle el diseño de Figma

- Añadir más información al código del paquete: el usuario debe poder **nombrar el paquete**.
- En el listado de paquetes debe aparecer: **código, estado y nombre del paquete**.
- Cuando el repartidor entrega varios paquetes del mismo pedido, al depositar uno debe **volver directamente a la selección del tamaño del siguiente paquete**, sin volver a la pantalla inicial.

