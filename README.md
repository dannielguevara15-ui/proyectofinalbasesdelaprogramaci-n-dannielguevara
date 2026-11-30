# proyectofinalbasesdelaprogramacionylainnovación-dannielguevara
# Dulce Control 🧁

Aplicación web para la gestión administrativa, control de pedidos y presupuestación dinámica de ingredientes en emprendimientos de repostería artesanal.

**Institución:** Universidad Tecnológica del Centro (UNITEC)  
**Cátedra:** Bases de la Programación e Innovación  
**Autor:** Daniel Efraín Guevara Betancourt

## Descripción del Proyecto
**Dulce Control** centraliza el registro de encargos en una interfaz web intuitiva que reemplaza los apuntes manuales en libretas. Permite ingresar datos del cliente, seleccionar la fecha de entrega, escoger entre productos de repostería (*Pastel pequeño*, *Pastel mediano*, *Caja de cupcakes* y *Galletas decoradas*) y personalizar sus ingredientes para calcular automáticamente el presupuesto total en tiempo real.

## Funcionalidades Principales
- **Formulario estructurado con validación:** Captura cliente, fecha de entrega y selección múltiple de productos, bloqueando el envío si faltan datos obligatorios o si no se selecciona al menos un producto.
- **Presupuestación dinámica por ingredientes:** Desglose interactivo de insumos con costos unitarios y recálculo inmediato del total al marcar o desmarcar ingredientes.
- **Persistencia local (`localStorage`):** Almacenamiento automático de los pedidos en el navegador bajo formato JSON (`dulceControlPedidos`), conservando los registros tras recargar la página.
- **Tabla dinámica y diseño responsivo:** Visualización ordenada de pedidos registrados con formato de fecha legible (`dd/mm/aaaa`) y adaptación automática para escritorio y dispositivos móviles.

## Arquitectura y Tecnologías
- **Frontend (Presentación):** HTML5 semántico y CSS3 (Variables CSS, Grid, Flexbox y Media Queries).
- **Lógica de Negocio:** JavaScript (ES6+) nativo para manipulación del DOM, validaciones y cálculos dinámicos.
- **Persistencia de Datos:** Web Storage API (`localStorage`) con serialización JSON.
- **Despliegue:** GitHub + Vercel.

## Estructura del Repositorio
```text
dulce-control/
├── index.html      # Estructura, estilos y lógica completa de la aplicación
└── README.md       # Documentación técnica del proyecto
