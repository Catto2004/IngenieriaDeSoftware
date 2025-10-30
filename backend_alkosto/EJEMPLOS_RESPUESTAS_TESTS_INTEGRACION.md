# 📊 EJEMPLOS DE RESPUESTAS ESPERADAS - PRUEBAS DE INTEGRACIÓN

## Documento de Referencia para Validación de Tests

Este documento contiene ejemplos de las respuestas esperadas para cada caso de prueba de integración. Úsalo como referencia para entender qué debe retornar el backend en cada caso.

---

## IT-001: User Registration Complete Flow

### Request
```http
POST /api/auth/register/
Content-Type: application/json

{
  "username": "testuser1729538472123",
  "email": "test1729538472@alkosto.com",
  "password": "TestPass123!",
  "password2": "TestPass123!",
  "first_name": "Test",
  "last_name": "User"
}
```

### Response Exitosa (201 Created)
```json
{
  "success": true,
  "message": "Usuario registrado exitosamente",
  "user": {
    "id": 42,
    "username": "testuser1729538472123",
    "email": "test1729538472@alkosto.com",
    "first_name": "Test",
    "last_name": "User",
    "is_active": false,
    "is_staff": false,
    "date_joined": "2025-10-21T10:30:45.123456Z"
  },
  "access": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNzI5NTU2NDQ1LCJpYXQiOjE3Mjk1Mzg0NDUsImp0aSI6ImFiYzEyMzQ1NiIsInVzZXJfaWQiOjQyfQ.signature_here",
  "refresh": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTczMDEyNTI0NSwiaWF0IjoxNzI5NTM4NDQ1LCJqdGkiOiJ4eXo3ODkwMTIiLCJ1c2VyX2lkIjo0Mn0.signature_here"
}
```

### Validaciones Automáticas
- ✅ Status Code: **201**
- ✅ `success` = `true`
- ✅ `user.id` es un número positivo
- ✅ `user.username` coincide con el enviado
- ✅ `user.email` coincide con el enviado
- ✅ `user.is_active` = `false` (requiere verificación de email)
- ✅ `access` y `refresh` son strings no vacíos
- ✅ Tiempo de respuesta < 1000ms

---

## IT-002.1: Product Search - Simple

### Request
```http
GET /api/products/?page=1
```

### Response Exitosa (200 OK)
```json
{
  "count": 125,
  "next": "http://127.0.0.1:8000/api/products/?page=2",
  "previous": null,
  "results": [
    {
      "id": 1,
      "name": "iPhone 15 Pro 256GB",
      "description": "Smartphone Apple con chip A17 Pro",
      "price": "5499000.00",
      "category": "celulares",
      "brand": "Apple",
      "stock": 45,
      "image": "http://127.0.0.1:8000/media/products/iphone15pro.jpg",
      "rating": 4.8,
      "is_active": true,
      "created_at": "2025-10-15T08:00:00Z"
    },
    {
      "id": 2,
      "name": "Samsung Galaxy S24 Ultra",
      "description": "Smartphone Samsung con S Pen integrado",
      "price": "3299000.00",
      "category": "celulares",
      "brand": "Samsung",
      "stock": 32,
      "image": "http://127.0.0.1:8000/media/products/galaxy_s24.jpg",
      "rating": 4.7,
      "is_active": true,
      "created_at": "2025-10-14T10:30:00Z"
    }
  ]
}
```

### Validaciones Automáticas
- ✅ Status Code: **200**
- ✅ `count` es un número >= 0
- ✅ `results` es un array
- ✅ Cada producto tiene: id, name, price, category, brand
- ✅ Tiempo de respuesta < 300ms

---

## IT-002.2: Product Search - Con Filtros Múltiples

### Request
```http
GET /api/products/?search=celular&category=celulares&price_min=500000&price_max=2000000&page=1
```

### Response Exitosa (200 OK)
```json
{
  "count": 15,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 8,
      "name": "Motorola Edge 40 Pro",
      "description": "Smartphone con cámara de 50MP",
      "price": "1299000.00",
      "category": "celulares",
      "brand": "Motorola",
      "stock": 20,
      "image": "http://127.0.0.1:8000/media/products/moto_edge40.jpg",
      "rating": 4.5,
      "is_active": true,
      "created_at": "2025-10-10T12:00:00Z"
    },
    {
      "id": 12,
      "name": "Xiaomi 13 Pro",
      "description": "Celular con Snapdragon 8 Gen 2",
      "price": "1899000.00",
      "category": "celulares",
      "brand": "Xiaomi",
      "stock": 18,
      "image": "http://127.0.0.1:8000/media/products/xiaomi13.jpg",
      "rating": 4.6,
      "is_active": true,
      "created_at": "2025-10-09T09:15:00Z"
    }
  ]
}
```

### Validaciones Automáticas
- ✅ Status Code: **200**
- ✅ Todos los productos cumplen: `500000 <= price <= 2000000`
- ✅ Todos los productos tienen `category = "celulares"`
- ✅ Resultados contienen la palabra "celular" en name o description
- ✅ Paginación presente (count, next, previous)

---

## IT-003.1: Cart - Agregar Primer Item

### Request
```http
POST /api/cart/add_item/
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "product_id": 1,
  "quantity": 2
}
```

### Response Exitosa (201 Created)
```json
{
  "id": 15,
  "user": 42,
  "product": {
    "id": 1,
    "name": "iPhone 15 Pro 256GB",
    "price": "5499000.00",
    "image": "http://127.0.0.1:8000/media/products/iphone15pro.jpg"
  },
  "quantity": 2,
  "subtotal": "10998000.00",
  "created_at": "2025-10-21T10:35:22Z",
  "updated_at": "2025-10-21T10:35:22Z"
}
```

### Validaciones Automáticas
- ✅ Status Code: **201**
- ✅ `quantity` = 2
- ✅ `subtotal` = `product.price × quantity` (5499000 × 2 = 10998000)

---

## IT-003.4: Cart - Obtener Carrito Completo con Totales

### Request
```http
GET /api/cart/
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### Response Exitosa (200 OK)
```json
{
  "id": 8,
  "user": {
    "id": 42,
    "username": "testuser1729538472123",
    "email": "test1729538472@alkosto.com"
  },
  "items": [
    {
      "id": 15,
      "product": {
        "id": 1,
        "name": "iPhone 15 Pro 256GB",
        "price": "5499000.00",
        "image": "http://127.0.0.1:8000/media/products/iphone15pro.jpg"
      },
      "quantity": 3,
      "subtotal": "16497000.00"
    },
    {
      "id": 16,
      "product": {
        "id": 2,
        "name": "Samsung Galaxy S24 Ultra",
        "price": "3299000.00",
        "image": "http://127.0.0.1:8000/media/products/galaxy_s24.jpg"
      },
      "quantity": 1,
      "subtotal": "3299000.00"
    }
  ],
  "total_items": 4,
  "subtotal": "19796000.00",
  "tax": "3761240.00",
  "total": "23557240.00",
  "created_at": "2025-10-21T10:35:00Z",
  "updated_at": "2025-10-21T10:36:15Z"
}
```

### Cálculos Validados
```javascript
// Item 1: iPhone × 3
item1_subtotal = 5499000 × 3 = 16497000

// Item 2: Galaxy × 1
item2_subtotal = 3299000 × 1 = 3299000

// Totales
subtotal = 16497000 + 3299000 = 19796000
tax = 19796000 × 0.19 = 3761240
total = 19796000 + 3761240 = 23557240

// Items totales
total_items = 3 + 1 = 4
```

### Validaciones Automáticas
- ✅ Status Code: **200**
- ✅ `items` es un array con 2 elementos
- ✅ `total_items` = 4
- ✅ `subtotal` = suma de todos los item.subtotal
- ✅ `tax` ≈ `subtotal × 0.19` (±1% margen)
- ✅ `total` = `subtotal + tax`

---

## IT-004.1: Order - Crear Orden desde Carrito

### Request
```http
POST /api/orders/create/
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "shipping_address": "Calle 123 #45-67, Bogotá, Colombia",
  "shipping_city": "Bogotá",
  "shipping_postal_code": "110111",
  "payment_method": "credit_card"
}
```

### Response Exitosa (201 Created)
```json
{
  "id": 99,
  "order_number": "ORD-2025102110-99",
  "user": {
    "id": 42,
    "username": "testuser1729538472123",
    "email": "test1729538472@alkosto.com"
  },
  "status": "pending",
  "items": [
    {
      "id": 150,
      "product": {
        "id": 1,
        "name": "iPhone 15 Pro 256GB",
        "image": "http://127.0.0.1:8000/media/products/iphone15pro.jpg"
      },
      "quantity": 3,
      "price": "5499000.00",
      "subtotal": "16497000.00"
    },
    {
      "id": 151,
      "product": {
        "id": 2,
        "name": "Samsung Galaxy S24 Ultra",
        "image": "http://127.0.0.1:8000/media/products/galaxy_s24.jpg"
      },
      "quantity": 1,
      "price": "3299000.00",
      "subtotal": "3299000.00"
    }
  ],
  "subtotal": "19796000.00",
  "tax": "3761240.00",
  "total": "23557240.00",
  "shipping_address": "Calle 123 #45-67, Bogotá, Colombia",
  "shipping_city": "Bogotá",
  "shipping_postal_code": "110111",
  "payment_method": "credit_card",
  "payment_status": "pending",
  "created_at": "2025-10-21T10:40:30Z",
  "updated_at": "2025-10-21T10:40:30Z"
}
```

### Validaciones Automáticas
- ✅ Status Code: **201**
- ✅ `id` es un número único
- ✅ `order_number` generado automáticamente
- ✅ `status` = "pending"
- ✅ `items` contiene los productos del carrito
- ✅ Precios en `items[].price` son del momento de compra
- ✅ `total` coincide con total previo del carrito
- ✅ `shipping_address` guardada correctamente
- ✅ Tiempo de procesamiento < 500ms

---

## IT-004.2: Cart - Verificar Carrito Vacío Post-Orden

### Request
```http
GET /api/cart/
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### Response Exitosa (200 OK)
```json
{
  "id": 8,
  "user": {
    "id": 42,
    "username": "testuser1729538472123",
    "email": "test1729538472@alkosto.com"
  },
  "items": [],
  "total_items": 0,
  "subtotal": "0.00",
  "tax": "0.00",
  "total": "0.00",
  "created_at": "2025-10-21T10:35:00Z",
  "updated_at": "2025-10-21T10:40:30Z"
}
```

### Validaciones Automáticas
- ✅ Status Code: **200**
- ✅ `items` = array vacío `[]`
- ✅ `total_items` = 0
- ✅ `total` = "0.00"

---

## IT-005.1: Authentication - Login JWT

### Request
```http
POST /api/auth/login/
Content-Type: application/json

{
  "username": "testuser1729538472123",
  "password": "TestPass123!"
}
```

### Response Exitosa (200 OK)
```json
{
  "access": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNzI5NTU2NDQ1LCJpYXQiOjE3Mjk1Mzg0NDUsImp0aSI6ImFiYzEyMzQ1NiIsInVzZXJfaWQiOjQyfQ.signature",
  "refresh": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTczMDEyNTI0NSwiaWF0IjoxNzI5NTM4NDQ1LCJqdGkiOiJ4eXo3ODkwMTIiLCJ1c2VyX2lkIjo0Mn0.signature",
  "user": {
    "id": 42,
    "username": "testuser1729538472123",
    "email": "test1729538472@alkosto.com",
    "first_name": "Test",
    "last_name": "User",
    "is_active": true,
    "is_staff": false
  }
}
```

### Validaciones Automáticas
- ✅ Status Code: **200**
- ✅ `access` y `refresh` son JWT válidos (formato: xxx.yyy.zzz)
- ✅ `user.username` coincide con credenciales
- ✅ `user` contiene información completa

---

## IT-005.3: Authentication - Refresh Token

### Request
```http
POST /api/auth/token/refresh/
Content-Type: application/json

{
  "refresh": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTczMDEyNTI0NSwiaWF0IjoxNzI5NTM4NDQ1LCJqdGkiOiJ4eXo3ODkwMTIiLCJ1c2VyX2lkIjo0Mn0.signature"
}
```

### Response Exitosa (200 OK)
```json
{
  "access": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNzI5NTU4ODg4LCJpYXQiOjE3Mjk1NDA4ODgsImp0aSI6Im5ld3Rva2VuMTIzIiwidXNlcl9pZCI6NDJ9.new_signature"
}
```

### Validaciones Automáticas
- ✅ Status Code: **200**
- ✅ Nuevo `access` token generado
- ✅ Token diferente al anterior

---

## IT-006.1: Product CRUD - Crear Producto (Admin)

### Request
```http
POST /api/products/
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9... (admin token)
Content-Type: application/json

{
  "name": "Producto Test Admin",
  "description": "Producto creado en prueba de integración IT-006",
  "price": "999000",
  "category": "celulares",
  "brand": "Test Brand",
  "stock": 100,
  "is_active": true
}
```

### Response Exitosa (201 Created)
```json
{
  "id": 200,
  "name": "Producto Test Admin",
  "description": "Producto creado en prueba de integración IT-006",
  "price": "999000.00",
  "category": "celulares",
  "brand": "Test Brand",
  "stock": 100,
  "image": null,
  "rating": 0.0,
  "is_active": true,
  "created_at": "2025-10-21T10:45:00Z",
  "updated_at": "2025-10-21T10:45:00Z"
}
```

### Validaciones Automáticas
- ✅ Status Code: **201**
- ✅ `id` generado automáticamente
- ✅ Todos los campos guardados correctamente
- ✅ Solo usuarios con `is_staff=True` pueden crear

---

## IT-010.1: Error Handling - Orden con Datos Inválidos

### Request
```http
POST /api/orders/create/
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "shipping_address": "",
  "payment_method": "invalid_method"
}
```

### Response de Error (400 Bad Request)
```json
{
  "shipping_address": [
    "Este campo no puede estar en blanco."
  ],
  "payment_method": [
    "\"invalid_method\" no es una opción válida."
  ]
}
```

### Validaciones Automáticas
- ✅ Status Code: **400**
- ✅ Objeto JSON con errores estructurados
- ✅ No expone tracebacks o información sensible
- ✅ Mensajes claros y accionables

---

## IT-010.2: Error Handling - Recurso No Existente

### Request
```http
GET /api/products/999999/
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### Response de Error (404 Not Found)
```json
{
  "detail": "No encontrado."
}
```

### Validaciones Automáticas
- ✅ Status Code: **404**
- ✅ Mensaje de error apropiado
- ✅ No expone estructura interna de BD

---

## IT-010.3: Error Handling - Login Inválido

### Request
```http
POST /api/auth/login/
Content-Type: application/json

{
  "username": "usuario_inexistente_12345",
  "password": "contraseña_incorrecta"
}
```

### Response de Error (401 Unauthorized)
```json
{
  "detail": "No se encontraron credenciales de autenticación activas."
}
```

### Validaciones Automáticas
- ✅ Status Code: **401**
- ✅ Mensaje genérico (no revela si es usuario o contraseña)
- ✅ Seguro contra enumeración de usuarios

---

## 📊 Resumen de Status Codes Esperados

| Caso de Prueba | Status Code | Descripción |
|----------------|-------------|-------------|
| IT-001 | **201** | Usuario creado exitosamente |
| IT-002.1 | **200** | Listado de productos retornado |
| IT-002.2 | **200** | Búsqueda con filtros exitosa |
| IT-003.1 | **201** | Item agregado al carrito |
| IT-003.2 | **201** | Segundo item agregado |
| IT-003.3 | **200** | Cantidad actualizada |
| IT-003.4 | **200** | Carrito completo retornado |
| IT-004.1 | **201** | Orden creada |
| IT-004.2 | **200** | Carrito vacío confirmado |
| IT-004.3 | **200** | Orden consultada |
| IT-005.1 | **200** | Login exitoso |
| IT-005.2 | **200** | Acceso autorizado |
| IT-005.3 | **200** | Token renovado |
| IT-005.4 | **401** | Acceso denegado sin token |
| IT-006.1 | **201** | Producto creado |
| IT-006.2 | **200** | Producto actualizado |
| IT-006.3 | **204** | Producto eliminado |
| IT-007.1 | **200** | Stock consultado |
| IT-007.2 | **200/400** | Actualización según stock |
| IT-008.1 | **201** | Usuario registrado (inactivo) |
| IT-008.2 | **200** | Email verificado |
| IT-008.3 | **200** | Login post-verificación |
| IT-008.4 | **400** | Token inválido rechazado |
| IT-009.1 | **200** | Stock inicial consultado |
| IT-009.2 | **201** | Orden creada (stock reducido) |
| IT-009.3 | **200** | Stock reducido verificado |
| IT-009.4 | **201** | Item agregado al carrito |
| IT-009.5 | **200** | Orden cancelada |
| IT-009.6 | **200** | Stock restaurado verificado |
| IT-009.7 | **200** | Ajuste manual aplicado |
| IT-009.8 | **200** | Historial consultado |
| IT-010.1 | **400** | Datos inválidos rechazados |
| IT-010.2 | **404** | Recurso no encontrado |
| IT-010.3 | **401** | Credenciales inválidas |

---

## IT-008: Email Verification Complete Workflow

**Objetivo**: Verificar flujo completo de verificación de email desde registro hasta activación de cuenta

### IT-008.1 - Registrar Usuario para Verificación

**Request**:
```http
POST /api/auth/register/
Content-Type: application/json

{
  "username": "verifyuser1729620000",
  "email": "verify1729620000@alkosto.com",
  "password": "VerifyPass123!",
  "password2": "VerifyPass123!"
}
```

**Response (201 Created)**:
```json
{
  "success": true,
  "message": "Usuario registrado exitosamente. Por favor verifica tu correo electrónico.",
  "user": {
    "id": 75,
    "username": "verifyuser1729620000",
    "email": "verify1729620000@alkosto.com",
    "is_active": false,
    "first_name": "",
    "last_name": ""
  },
  "verification_token": "eyJhbGci...",
  "access": null,
  "refresh": null
}
```

**Validaciones**:
- ✅ Status: 201
- ✅ `is_active` = false (usuario inactivo hasta verificación)
- ✅ Token de verificación generado
- ✅ Email de verificación enviado (visible en logs del servidor)

---

### IT-008.2 - Verificar Token de Email

**Request**:
```http
POST /api/auth/verify-email/
Content-Type: application/json

{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Response (200 OK)**:
```json
{
  "success": true,
  "message": "Email verificado exitosamente. Tu cuenta ha sido activada.",
  "user": {
    "id": 75,
    "username": "verifyuser1729620000",
    "email": "verify1729620000@alkosto.com",
    "is_active": true
  }
}
```

**Validaciones**:
- ✅ Status: 200
- ✅ `is_active` cambia a true
- ✅ Token queda invalidado (no reutilizable)
- ✅ Mensaje de confirmación claro

---

### IT-008.3 - Login Post-Verificación

**Request**:
```http
POST /api/auth/login/
Content-Type: application/json

{
  "username": "verifyuser1729620000",
  "password": "VerifyPass123!"
}
```

**Response (200 OK)**:
```json
{
  "success": true,
  "user": {
    "id": 75,
    "username": "verifyuser1729620000",
    "email": "verify1729620000@alkosto.com",
    "is_active": true
  },
  "access": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Validaciones**:
- ✅ Status: 200
- ✅ Login exitoso después de verificación
- ✅ Tokens JWT generados
- ✅ Usuario activo confirmado

---

### IT-008.4 - Rechazar Token Expirado/Inválido

**Request**:
```http
POST /api/auth/verify-email/
Content-Type: application/json

{
  "token": "invalid_token_123456789"
}
```

**Response (400 Bad Request)**:
```json
{
  "error": "Token de verificación inválido o expirado",
  "detail": "El enlace de verificación no es válido. Por favor solicita un nuevo enlace."
}
```

**Validaciones**:
- ✅ Status: 400
- ✅ Mensaje de error informativo
- ✅ No activa cuenta con token inválido
- ✅ Sugiere acción de recuperación

---

## IT-009: Product Inventory Update Across Operations

**Objetivo**: Verificar actualización correcta de inventario a través de múltiples operaciones del sistema

### IT-009.1 - Verificar Stock Inicial del Producto

**Request**:
```http
GET /api/products/5/
```

**Response (200 OK)**:
```json
{
  "id": 5,
  "name": "Samsung Galaxy S24 Ultra",
  "description": "Smartphone flagship con S Pen",
  "price": "4599000.00",
  "category": "celulares",
  "brand": "Samsung",
  "stock": 45,
  "is_active": true,
  "rating": 4.7
}
```

**Validaciones**:
- ✅ Stock inicial: 45 unidades
- ✅ Producto activo
- ✅ Todos los campos presentes

---

### IT-009.2 - Crear Orden (Reduce Stock)

**Request**:
```http
POST /api/orders/create/
Authorization: Bearer {token}
Content-Type: application/json

{
  "shipping_address": "Test Inventory Address 123",
  "shipping_city": "Bogotá",
  "shipping_postal_code": "110111",
  "payment_method": "credit_card"
}
```

**Nota**: Usuario debe tener el producto en carrito con quantity=8

**Response (201 Created)**:
```json
{
  "id": 250,
  "order_number": "ORD-2025102216-250",
  "user": {
    "id": 50,
    "username": "testuser"
  },
  "status": "pending",
  "items": [
    {
      "id": 400,
      "product": {
        "id": 5,
        "name": "Samsung Galaxy S24 Ultra"
      },
      "quantity": 8,
      "price": "4599000.00",
      "subtotal": "36792000.00"
    }
  ],
  "subtotal": "36792000.00",
  "tax": "6990480.00",
  "total": "43782480.00",
  "created_at": "2025-10-22T16:45:00Z"
}
```

**Validaciones**:
- ✅ Orden creada exitosamente
- ✅ Cantidad: 8 unidades
- ✅ Stock esperado después: 45 - 8 = **37 unidades**

---

### IT-009.3 - Verificar Reducción de Stock

**Request**:
```http
GET /api/products/5/
```

**Response (200 OK)**:
```json
{
  "id": 5,
  "name": "Samsung Galaxy S24 Ultra",
  "stock": 37,
  "is_active": true
}
```

**Validaciones**:
- ✅ Stock reducido correctamente: 45 → 37
- ✅ Cálculo exacto: inicial - ordenado
- ✅ Stock nunca negativo

---

### IT-009.4 - Agregar Producto al Carrito (Reserva Stock)

**Request**:
```http
POST /api/cart/add_item/
Authorization: Bearer {token}
Content-Type: application/json

{
  "product_id": 5,
  "quantity": 5
}
```

**Response (201 Created)**:
```json
{
  "id": 150,
  "user": 50,
  "product": {
    "id": 5,
    "name": "Samsung Galaxy S24 Ultra",
    "price": "4599000.00",
    "stock": 37
  },
  "quantity": 5,
  "subtotal": "22995000.00",
  "created_at": "2025-10-22T16:50:00Z"
}
```

**Validaciones**:
- ✅ Producto agregado al carrito
- ✅ Cantidad reservada: 5 unidades
- ✅ Stock disponible para orden: 37 - 5 = **32 unidades**

---

### IT-009.5 - Cancelar Orden (Devolver Stock)

**Request**:
```http
POST /api/orders/250/cancel/
Authorization: Bearer {token}
Content-Type: application/json

{
  "reason": "Test cancellation for inventory workflow"
}
```

**Response (200 OK)**:
```json
{
  "id": 250,
  "order_number": "ORD-2025102216-250",
  "status": "cancelled",
  "cancelled_at": "2025-10-22T16:55:00Z",
  "cancellation_reason": "Test cancellation for inventory workflow",
  "stock_restored": true,
  "items": [
    {
      "product_id": 5,
      "quantity_restored": 8
    }
  ]
}
```

**Validaciones**:
- ✅ Estado cambiado a "cancelled"
- ✅ Stock restaurado: +8 unidades
- ✅ Stock esperado: 37 + 8 = **45 unidades**

---

### IT-009.6 - Verificar Devolución de Stock

**Request**:
```http
GET /api/products/5/
```

**Response (200 OK)**:
```json
{
  "id": 5,
  "name": "Samsung Galaxy S24 Ultra",
  "stock": 45,
  "is_active": true
}
```

**Validaciones**:
- ✅ Stock restaurado completamente: 37 → 45
- ✅ Regresa al stock inicial
- ✅ Integridad de inventario mantenida

---

### IT-009.7 - Actualización Manual de Inventario (Admin)

**Request**:
```http
PATCH /api/products/5/adjust-stock/
Authorization: Bearer {admin_token}
Content-Type: application/json

{
  "stock_adjustment": 10,
  "reason": "Manual inventory adjustment for testing"
}
```

**Response (200 OK)**:
```json
{
  "id": 5,
  "name": "Samsung Galaxy S24 Ultra",
  "stock": 55,
  "previous_stock": 45,
  "adjustment": 10,
  "reason": "Manual inventory adjustment for testing",
  "adjusted_by": {
    "id": 1,
    "username": "admin"
  },
  "adjusted_at": "2025-10-22T17:00:00Z",
  "audit_log": [
    {
      "id": 100,
      "type": "manual_adjustment",
      "quantity": 10,
      "previous_stock": 45,
      "new_stock": 55,
      "user": "admin",
      "timestamp": "2025-10-22T17:00:00Z",
      "reason": "Manual inventory adjustment for testing"
    }
  ]
}
```

**Validaciones**:
- ✅ Stock actualizado: 45 + 10 = **55 unidades**
- ✅ Audit trail registrado
- ✅ Usuario administrador identificado
- ✅ Razón del ajuste guardada

---

### IT-009.8 - Verificar Historial de Movimientos

**Request**:
```http
GET /api/products/5/inventory-history/
Authorization: Bearer {token}
```

**Response (200 OK)**:
```json
[
  {
    "id": 100,
    "type": "manual_adjustment",
    "quantity": 10,
    "previous_stock": 45,
    "new_stock": 55,
    "user": "admin",
    "timestamp": "2025-10-22T17:00:00Z",
    "reason": "Manual inventory adjustment for testing"
  },
  {
    "id": 99,
    "type": "order_cancelled",
    "quantity": 8,
    "previous_stock": 37,
    "new_stock": 45,
    "order_number": "ORD-2025102216-250",
    "timestamp": "2025-10-22T16:55:00Z",
    "reason": "Order cancelled by customer"
  },
  {
    "id": 98,
    "type": "order_created",
    "quantity": -8,
    "previous_stock": 45,
    "new_stock": 37,
    "order_number": "ORD-2025102216-250",
    "timestamp": "2025-10-22T16:45:00Z"
  },
  {
    "id": 97,
    "type": "stock_initialized",
    "quantity": 45,
    "previous_stock": 0,
    "new_stock": 45,
    "timestamp": "2025-10-20T10:00:00Z",
    "reason": "Initial stock setup"
  }
]
```

**Validaciones**:
- ✅ Historial completo de movimientos
- ✅ Cada movimiento con timestamp
- ✅ Tipos de operación identificados
- ✅ Trazabilidad completa del inventario

---

### Resumen del Flujo de Inventario IT-009

| Paso | Operación | Stock Antes | Cambio | Stock Después |
|------|-----------|-------------|---------|---------------|
| 1 | Stock Inicial | 0 | +45 | **45** |
| 2 | Orden Creada (qty=8) | 45 | -8 | **37** |
| 3 | Carrito (qty=5 reservado) | 37 | 0* | **37** (32 disponibles) |
| 4 | Orden Cancelada | 37 | +8 | **45** |
| 5 | Ajuste Manual (+10) | 45 | +10 | **55** |

*_El stock en carrito se reserva pero no se descuenta hasta crear la orden_

**Cálculos de Totales**:
- Orden IT-009.2: 8 × $4,599,000 = $36,792,000
- IVA (19%): $36,792,000 × 0.19 = $6,990,480
- **Total Orden**: $36,792,000 + $6,990,480 = **$43,782,480**

---

## 🔍 Notas Importantes

### Formato de Precios
- Siempre como string con 2 decimales: `"5499000.00"`
- Usar punto decimal (`.`) no coma (`,`)

### Formato de Fechas
- ISO 8601 con timezone UTC: `"2025-10-21T10:30:45.123456Z"`

### Tokens JWT
- Formato: `header.payload.signature`
- Access token válido por 5 horas
- Refresh token válido por 7 días

### IDs Autoincrementales
- Todos los IDs son números enteros positivos
- Generados automáticamente por la base de datos

---

**Última actualización**: 22 de Octubre de 2025  
**Versión**: 2.0.0
**Total de pruebas de integración documentadas**: 10 casos (IT-001 a IT-010)
