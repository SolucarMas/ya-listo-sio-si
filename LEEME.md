# RAMCE'S V2 — prototipo de tienda digital

Proyecto independiente (HTML, CSS y JavaScript nativo), sin servidor, instalación de paquetes ni servicios externos para la demostración. **No es la tienda oficial.** No ofrece pagos reales ni solicita datos personales/bancarios.

## Abrir en Windows
1. Extrae el ZIP completo en una carpeta.
2. Abre `index.html` con Chrome o Edge. Mantén `assets/` junto a `index.html`.
3. Explora categorías, busca, abre una pieza y prueba Explorar 360°. Si el navegador impide WebGL, aparece la secuencia de 16 perspectivas prerenderizadas (arrastre horizontal, flechas y zoom).
4. Para la compra demo, elige talla cuando corresponda, añade al carrito y confirma el pedido. Desde el pie de página, entra a Administración demo para ver pedidos, cambiar estados y editar stock/precios de ejemplo. Puedes restablecer los datos.

## GitHub Pages (solo tras autorización de la joyería para publicar su marca)
1. Crea un repositorio nuevo para conservar V1. Usa GitHub Desktop: File > New repository; selecciona la carpeta raíz. Copia todos los archivos del ZIP extraído al repositorio si es necesario.
2. Commit to main > Publish repository. En GitHub, Settings > Pages > Deploy from a branch > main / (root) > Save. GitHub Pages no permite repositorios privados en todos los planes. No publiques la demo con la marca si no cuentas con autorización.
3. Ninguna clave, base de datos ni pago es necesario para este prototipo.

## Archivos
- `index.html`: estructura y contenidos; `assets/style.css`: diseño adaptable.
- `assets/catalog.js`: 8 productos conceptuales (identificador, categoría, precio y stock ficticios).
- `assets/app.js`: catálogo, filtros, búsqueda, favoritos, bolsa, checkout simulado, panel local.
- `assets/jewels.js`: geometrías paramétricas originales y render WebGL; los WebP son vistas prerenderizadas originales, no fotografías reales.

## Para convertirlo en tienda comercial
- Solicitar exportación CSV del catálogo actual y autorización para usar nombre, logotipo, imágenes y fichas. No se descargó ni se copió su catálogo real. Integrar fotos reales y verificar material, peso, medidas y stock. Modelos 3D conceptuales no representan productos reales con precisión.
- Configurar un backend seguro y autenticación, roles, stock transaccional, pedidos, correos, WhatsApp oficial, gestión de envíos y reglas de privacidad. El panel local es público e ilustrativo, no debe desplegarse como panel real. Eliminarlo o protegerlo antes de producción.
- Integrar una pasarela de pago real mediante backend y cuenta comercial autorizada. No almacenar datos de tarjeta. Revisar condiciones comerciales y legales aplicables con la empresa.
- Verificar identidad visual oficial con la propietaria y validar las fichas y los precios.

Inspiración funcional: https://cl.pandora.net/ . Sitio actual: https://joyeriaramces.cl/ . No se copiaron su diseño, código ni imágenes.
