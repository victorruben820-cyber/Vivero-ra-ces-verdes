Descripción del proyecto original
En su primera etapa, 'Vivero Raíces Verdes' consistía en una página informativa con tres productos fijos en HTML (Rosal Clásico, Margarita Rosa y Girasol Radiante), un buscador básico por texto, selector de tres temas de color, una tabla estática de cuidados, un carrito temporal en memoria sin precios y un formulario de contacto sencillo. Sus principales limitaciones eran que los productos no tenían precios, no existía forma de registrar o eliminar plantas desde la interfaz, los datos se perdían por completo al recargar la página y todo el código JavaScript residía mezclado dentro del archivo index.html.

Tecnologías utilizadas
•	HTML5: Estructuración semántica de secciones, formularios, tablas y elementos interactivos.
•	CSS3: Diseño visual mediante variables CSS personalizadas (--primary, --primary-soft), Flexbox, CSS Grid, animaciones suaves y Media Queries para adaptación multidispositivo.
•	JavaScript (ES6+): Programación de la lógica del negocio, renderizado dinámico del DOM, expresiones regulares para validación y almacenamiento persistente mediante Web Storage API (localStorage).
•	Git y GitHub: Control de versiones mediante commits incrementales y alojamiento del repositorio individual.
•	Vercel: Plataforma cloud para el despliegue continuo vinculado directamente al repositorio de GitHub.

Descripción de las cinco funcionalidades nuevas
•	1. Gestión de información (CRUD de catálogo): Se transformó el catálogo estático en un módulo dinámico que permite registrar nuevas especies (nombre, precio, categoría, imagen y descripción) y eliminar plantas existentes, conservando los cambios en localStorage.
•	2. Validaciones en formularios: Se incorporaron validaciones mediante expresiones regulares y reglas de negocio en los formularios de pedido y registro de plantas, verificando formatos de correo, teléfono a 10 dígitos, longitud mínima de dirección y carrito no vacío.
•	3. Diseño responsive multidispositivo: Se rediseñó la cabecera con un menú desplegable tipo hamburguesa para móviles, rejillas adaptables y contenedores con desplazamiento horizontal para tablas en pantallas pequeñas.
•	4. Carrito con cálculo de costos e Historial/Estadísticas de pedidos: Se asignaron precios unitarios a cada planta, cálculo automático de subtotal, envío gratuito a partir de $500 MXN y generación de folios guardados en un historial con indicadores estadísticos (total de pedidos, ingresos y flor más vendida).
•	5. Filtros avanzados, ordenamiento y sistema de favoritos: Se añadieron filtros por categoría (Sol directo, Sombra, Interior, Favoritos), ordenamiento por precio ascendente/descendente y marcado de plantas favoritas persistente.

https://github.com/victorruben820-cyber/Vivero-ra-ces-verdes
