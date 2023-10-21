Índice de contenido
1.Introducción
1.1 Propósito
1.2 Ámbito del Sistema
1.3 Definiciones, Acrónimos y Abreviaturas
1.4 Referencias
1.5 Visión General del Documento
2.Descripción General
2.1 Perspectiva del Producto
2.2 Funciones del Producto
2.3 Características de los Usuarios
2.4 Restricciones
2.5 Suposiciones y Dependencias
2.6 Requisitos Futuros
3.Requisitos Específicos
3.1 Interfaces Externas
3.2 Funciones
3.3 Requisitos de Rendimiento
3.4 Restricciones de Diseño
3.5 Atributos del Sistema
3.6 Otros Requisitos
4.Apéndices
1. Introducción
1.1 Propósito
El propósito de este documento es definir los requerimientos de software para el desarrollo
de la plataforma de comercio electrónico de TechGadgetLandia, que permitirá a los usuarios
buscar, comprar y gestionar productos electrónicos y accesorios tecnológicos.
1.2 Ámbito del Sistema
Este sistema incluye el sitio web y la aplicación móvil de TechGadgetLandia, así como los
componentes de backend necesarios para su funcionamiento.
1.3.Definiciones, acrónimos y abreviaturas
:
Nombre Descripción
Usuario Persona que usará el sistema para gestionar procesos
SIS-I Sistema de Información Web para la Gestión de Procesos
Administrativos y Académicos
ERS Especificación de Requisitos Software
RF Requerimiento Funcional
RNF Requerimiento No Funcional
FTP Protocolo de Transferencia de Archivos
Moodle Aula Virtual
API Interfaz de Programación de Aplicaciones
SKU Unidad de Stock Mantenido
UI Interfaz de Usuario
1.4.Referencias
Este capítulo se ha desarrollado basándose en el Standard IEEE 830. Este documento es
una guía para definir los requerimientos que cumplirá el sistema según las necesidades de
la empresa.
Titulo del Documento Referencia
Standard IEEE 830 - 1998 IEEE
1.5 Visión General del Documento
Este documento contiene los requerimientos funcionales y no funcionales, así como las
restricciones y suposiciones relacionadas con el desarrollo de TechGadgetLandia. También
se describen las interfaces externas y las características de los usuarios.
2. Descripción general
2.1.Perspectiva del producto
El sistema de TechGadgetLandia será un producto diseñado para trabajar en entornos
WEB, lo que permitirá su utilización de forma rápida y eficaz.TechGadgetLandia es una
plataforma de comercio electrónico que permitirá a los usuarios explorar, buscar y comprar
productos electrónicos, gadgets y accesorios tecnológicos de diversas marcas y categorías.
El sistema interactuará con sistemas de pago y gestionará inventario y pedidos.
2.2 Funciones del Producto
El sistema facilitará la gestión de:
• Registro de clientes.
• Registro de proveedores.
• Proceso de ventas.
• Proceso de compras.
2.3.Características de los usuarios
Tipo de usuario Administrador
Formación Manejo de herramientas informáticas
Actividades Control y manejo del sistema en general
Tipo de usuario Visitante
Formación Manejo de entornos web
Actividades Observa e indaga información de productos electrónicos y
tecnológicos
.
2.4.Restricciones
-Interfaz para ser usada con internet solamente
-Presupuesto limitado para el desarrollo.
-Compatibilidad con navegadores web y dispositivos móviles.
2.5.Suposiciones y Dependencias.
Disponibilidad de servicios de terceros para procesamiento de pagos y envíos
2.6 Requisitos Futuros
En futuras versiones, se considerará la implementación de funcionalidades avanzadas como
recomendaciones de productos y sistema de reseñas.
3. Requisitos específicos
3.1 Interfaces Externas
-Interfaz web para usuarios.
-Interfaz de aplicación móvil.
-Integración con pasarelas de pago.
-Integración con servicios de envío.
Interfaz de Usuario:
UI-1: La aplicación móvil debe ser compatible con dispositivos Android e iOS.
UI-2: El sitio web debe ser compatible con los principales navegadores web.
Interfaz de Administrador:
UI-3: Los administradores deben tener una interfaz de administración segura y fácil de usar
para gestionar productos y pedidos.
3.2.Funciones
Requerimientos funcionales
Gestión de Productos:
RF-1: El sistema debe permitir a los administradores agregar nuevos productos con detalles
como nombre, descripción, precio y categoría.
RF-2: Los usuarios deben poder buscar productos por nombre, categoría y marca.
RF-3: Los usuarios deben poder ver detalles de productos, incluyendo imágenes y
especificaciones.
Procesamiento de Pedidos:
RF-4: Los usuarios deben poder agregar productos al carrito de compras.
RF-5: Los usuarios deben poder realizar pedidos y proporcionar información de envío y
pago.
RF-6: Los administradores deben poder ver y gestionar pedidos pendientes y confirmados.
Gestión de Cuentas de Usuario:
RF-7: Los usuarios deben poder registrarse y crear cuentas.
RF-8: Los usuarios registrados deben poder iniciar sesión y mantener sus perfiles.
RF-9: Los administradores deben poder gestionar cuentas de usuario y realizar acciones de
moderación.
Requerimientos No Funcionales
RNF-1: Deben implementarse medidas de seguridad para prevenir ataques cibernéticos.
3.3 Requisitos de Rendimiento
El tiempo de carga de la página debe ser inferior a 10 segundos
El sistema debe ser escalable para manejar un alto volumen de tráfico y transacciones
durante las ventas y promociones especiales.
3.4 Restricciones de Diseño
3.5 Atributos del Sistema
Seguridad: Los datos de los usuarios y las transacciones deben estar protegidos mediante
cifrado SSL.
Usabilidad: La interfaz debe ser intuitiva y fácil de usar.
3.6 Otros Requisitos
