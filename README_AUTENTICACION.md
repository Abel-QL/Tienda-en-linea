# Área 1: Autenticación y usuarios (Ashley)

## Backend
| Archivo | Qué hace |
|---|---|
| `models/Usuario.js` | nombre, email (único), password, rol (`cliente` o `admin`), fechaRegistro |
| `controllers/authController.js` | `registro` y `login` |
| `routes/authRoutes.js` | `POST /auth/registro` y `POST /auth/login` |
| `middlewares/verificarToken.js` | 401 si no hay token o está vencido |
| `middlewares/verificarRol.js` | 403 si el rol no corresponde |
| `app.js` | base del servidor (cada quien agrega sus rutas) |

- La contraseña se encripta con bcryptjs y **nunca** se devuelve en las respuestas.
- El registro siempre crea rol `cliente`. El admin se crea con el seed.
- El login devuelve `{ mensaje, token, usuario: { id, nombre, email, rol } }`.
- Errores: 400 datos mal, 401 credenciales o token malos, 403 sin permiso, 409 correo repetido.

### Cómo usan los middlewares los demás
```js
const verificarToken = require('../middlewares/verificarToken');
const verificarRol = require('../middlewares/verificarRol');

router.get('/', listarProductos);                                           // público
router.post('/', verificarToken, verificarRol('admin'), crearProducto);     // solo admin
router.post('/', verificarToken, verificarRol('cliente'), crearPedido);     // solo cliente
```
Después de `verificarToken`, el controller puede leer `req.usuario.id`, `req.usuario.rol` y `req.usuario.nombre`.

### Para correrlo
1. Dentro de `backend`: `npm install`
2. Copiar `.env.example` a `.env` y llenar `MONGODB_URI`, `PORT` y `JWT_SECRET`
3. `npm run dev`

## Frontend
| Archivo | Qué hace |
|---|---|
| `login.html`, `registro.html` | formularios |
| `js/auth.js` | validación y llamadas a `/auth/login` y `/auth/registro` |
| `js/sesion.js` | guardar el token, `pedir()` (manda el token en cada petición), `protegerPagina()` |
| `js/nav.js` | menú diferente según el rol |
| `css/estilos.css` | estilos de la barra, formularios y avisos |

Para proteger una pantalla, al inicio de su JS:
```js
protegerPagina();         // cualquiera con sesión
protegerPagina('admin');  // solo admin
```
Todas las páginas deben cargar los scripts en este orden: `sesion.js`, `nav.js` y luego el de la página.
Cada página debe tener `<nav id="navbar"></nav>` dentro del header.
Para llamar al backend usen `pedir('/ruta', { method, body })` y no `fetch` directo.

## Probar con Postman (o Thunder Client)
- `POST /auth/registro` con `{ "nombre": "Ana", "email": "ana@mail.com", "password": "123456" }` debe dar 201
- Repetir la misma petición debe dar 409
- `POST /auth/login` con ese correo y contraseña debe dar 200 con el token

## Área 2: Productos y catálogo

### Backend
- `GET /productos?buscar=texto&categoria=Consolas&subcategoria=PlayStation` lista productos y permite filtrar por nombre, categoría y subcategoría.
- `GET /productos/:id` devuelve el detalle de un producto.
- `POST /productos`, `PUT /productos/:id` y `DELETE /productos/:id` requieren token de admin.
- Para crear/actualizar, enviar `multipart/form-data`; los campos son `nombre`, `marca`, `descripcion`, `categoria`, `subcategoria`, `precio`, `stock` y `imagen`.
- La imagen es obligatoria al crear y opcional al actualizar. Se aceptan JPG, PNG, WEBP y GIF de hasta 5 MB.
- Las imágenes se sirven desde `/uploads/<archivo>`.
- `npm run seed:productos` agrega los 65 productos iniciales a la base indicada por `MONGODB_URI`. Es idempotente: omite los productos que ya existen y no reinicia su stock.
- Para el equipo, configuren `MONGODB_URI` en el `.env` local de cada integrante con la base de desarrollo compartida de Atlas. No compartan ni suban el `.env`.
- Los registros iniciales usan `/uploads/producto-placeholder.svg` hasta que se agreguen fotografías reales.
- Para actualizar muchas fotos, colóquenlas en `backend/uploads` o en sus subcarpetas con el nombre del producto convertido a minúsculas y guiones (por ejemplo, `uploads/consolas/playstation-5-slim.jpg`). Ejecuten `npm run images:productos`; el script busca también en subcarpetas y prioriza JPG sobre SVG. Los productos sin foto coincidente conservan su imagen actual.
- El frontend intenta mostrar primero la foto del producto y cambia a su SVG de respaldo si el archivo principal no carga.

### Frontend
- `index.html` muestra el catálogo con búsqueda, filtros por categoría/subcategoría y acceso al detalle.
- `detalle.html?id=<id>` muestra la foto, marca, descripción, precio en RD$, categoría, subcategoría y disponibilidad.
- Los botones de agregar usan la clave compartida `carrito` en `localStorage`, que también lee la navegación para actualizar el contador; cada artículo contiene `productoId`, `nombre`, `precio`, `imagen` y `cantidad`. La vista completa `carrito.html` no está incluida en esta carpeta y debe integrarse cuando el equipo la agregue.
