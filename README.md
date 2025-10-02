# ci-cd-practice
DESCRIPCION GENERAL
El sistema de Punto de Venta para abarroteras es una aplicación de escritorio que optimiza el
proceso de ventas, gestionando el inventario en tiempo real, registrando transacciones de
manera rápida y generando reportes de ventas y estadísticas. Resuelve problemas como el
control de inventario, la agilidad en el registro de ventas, la gestión de precios y el
seguimiento de ingresos y egresos. Además, permite la actualización automática del
inventario con cada venta, la configuración flexible de precios y proporciona un control
detallado de la caja, mejorando la eficiencia y precisión en la gestión de la tienda.
REQUERIMIENTOS ESPECÍFICOS:
• Funcionales:
o El sistema debe de soportar usuarios (id y password)
o Para el acceso al sistema; este debe pedir las credenciales del usuario
o El sistema debe poder subir productos (objeto definido en la base de datos)
o El sistema debe poder subir inventario (objeto definido en la base de datos)
o El sistema poder generar un ticket (objeto definido en la base de datos)
o El sistema debe soportar el abc de programación con los objetos definidos en
la base de datos
• Interfaz de usuario
o Pantallas claras y sencillas que permitan acceso rápido a ventas, inventario y
gestión de productos.
o Formulario para generar tickets con selección de productos, cantidad y total,
con botones para confirmar o cancelar.
o Controles para añadir y quitar productos del inventario, mostrando el stock
disponible en tiempo real.
o Menús y botones grandes e intuitivos, con mensajes claros para
confirmaciones y errores, facilitando el uso para cualquier usuario.
• Hardware
o El software debe poder correr en un equipo con: procesador con velocidad
mínima de 1GHz, mínimo 1GB de memoria RAM, espacio libre en el disco
duro mínimo 1GB, no necesita tarjeta gráfica dedicada
• Software
o El sistema debe poder correr en sistemas operativos Windows, de Windows 7
hasta la actualidad
• Comunicación
o El sistema se debe poder conectar a una base de datos, ya sea local o remota,
por medio de la api de SQL server para Microsoft.
REQUISITOS DE RENDIMIENTO
• Rendimiento
o El sistema debe ser capaz de manejar hasta 5,000 clientes y 10,000 productos
sin afectar la velocidad de respuesta. La carga de listados y consultas debe
realizarse en máximo 5 segundos en una PC de gama muy baja. La generación
de tickets debe realizarse en menos de 2 segundos para mantener la agilidad
en el punto de venta.
• Desarrollo
o Se utilizará la metodología SCRUM para realizar entregas cada dos semanas,
permitiendo iteraciones rápidas y ajustes basados en la retroalimentación del
cliente.
• Tecnológicos
o El sistema será desarrollado en Java con arquitectura MVC y SQL Server,
estos 2 se tienen que comunicar por la apy de Microsoft para SQLServer. La
base de datos estará optimizada para un hardware básico y se tendrá especial
cuidado en la eficiencia del código para que funcione bien en PCs con recursos
limitados.
SEGURIDAD
• Autenticación:
o El sistema utilizará una autenticación simple con usuario y contraseña.
Además, se creará un usuario administrador con credenciales específicas para
acceder a la información sensible del sistema, como inventarios y ventas. Solo
el administrador podrá acceder a estos datos.
• Protección de Datos:
o Los datos importantes, como inventarios y ventas, estarán protegidos
mediante accesos restringidos. Solo el usuario administrador tendrá permiso
para visualizar y modificar la información crítica del sistema.
• Respaldos:
o Se realizará un respaldo automático cada dos días de los datos, almacenando
la información en MySQL. Los respaldos se revisarán periódicamente para
asegurarse de que se puedan recuperar en caso de emergenci
