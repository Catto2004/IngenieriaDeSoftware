# 📊 EJEMPLOS DE RESPUESTAS - PRUEBAS UNITARIAS

## Documento de Referencia para Validación de Tests Unitarios

Este documento contiene ejemplos de las respuestas esperadas para cada caso de prueba unitaria. Úsalo como referencia para validar el comportamiento de componentes individuales.

### 📋 Índice de Pruebas
- **UT-001**: CustomUser String Representation
- **UT-002**: Email Unique Validation
- **UT-003**: Required Fields Validation
- **UT-004**: Product Discount Percentage Calculation
- **UT-005**: Product No Original Price
- **UT-006**: Product Is In Stock (True)
- **UT-007**: Product Is In Stock (False)
- **UT-008**: Product SKU Unique Validation
- **UT-009**: Product Price Positive Validation
- **UT-010**: Cart Get Total Items Multiple

---

## UT-001: CustomUser String Representation

### 🎯 Objetivo
Verificar que el método `__str__()` del modelo CustomUser retorne el formato correcto: `"username (email)"`

### 📝 Request
```http
POST /api/auth/register/
Content-Type: application/json

{
  "username": "testuser_ut001_1729538472",
  "email": "test_ut001_1729538472@alkosto.com",
  "password": "TestPass123!",
  "password2": "TestPass123!"
}
```

### ✅ Response (201 Created)
```json
{
  "success": true,
  "user": {
    "id": 50,
    "username": "testuser_ut001_1729538472",
    "email": "test_ut001_1729538472@alkosto.com"
  },
  "access": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### 🔍 Validación del método `__str__()`
```python
# En el modelo CustomUser (api/models.py)
def __str__(self):
    return f"{self.username} ({self.email})"

# Resultado esperado:
"testuser_ut001_1729538472 (test_ut001_1729538472@alkosto.com)"
```

### ✔️ Criterios de Éxito
- ✅ Status code: 201 Created
- ✅ Campo `username` coincide con el enviado
- ✅ Campo `email` coincide con el enviado
- ✅ Formato de representación: `username (email)`

---

## UT-002: Email Unique Validation

### 🎯 Objetivo
Verificar que el email sea único en la base de datos mediante IntegrityError

### 📝 Primera Request (Usuario 1)
```http
POST /api/auth/register/
Content-Type: application/json

{
  "username": "user_unique_1729538472",
  "email": "duplicate_1729538472@alkosto.com",
  "password": "TestPass123!",
  "password2": "TestPass123!"
}
```

### ✅ Primera Response (201 Created)
```json
{
  "success": true,
  "user": {
    "id": 51,
    "username": "user_unique_1729538472",
    "email": "duplicate_1729538472@alkosto.com"
  },
  "access": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### 📝 Segunda Request (Mismo Email)
```http
POST /api/auth/register/
Content-Type: application/json

{
  "username": "user_duplicate_1729538473",
  "email": "duplicate_1729538472@alkosto.com",
  "password": "TestPass123!",
  "password2": "TestPass123!"
}
```

### ❌ Segunda Response (400 Bad Request)
```json
{
  "email": [
    "Este correo electrónico ya está registrado."
  ]
}
```

### 🔍 Validación en el Modelo
```python
# En el modelo CustomUser (api/models.py)
email = models.EmailField(unique=True, verbose_name='Correo electrónico')

# Al intentar crear usuario con email duplicado:
# raise IntegrityError: UNIQUE constraint failed: api_customuser.email
```

### ✔️ Criterios de Éxito
- ✅ Primera creación: Status 201
- ✅ Segunda creación: Status 400
- ✅ Mensaje de error menciona "email" o "correo"
- ✅ Error indica duplicación o existencia previa

---

## UT-003: Required Fields Validation

### 🎯 Objetivo
Verificar validación de campos obligatorios (username, email, password, password2)

### 📝 Request (Sin username y sin password2)
```http
POST /api/auth/register/
Content-Type: application/json

{
  "email": "test@alkosto.com",
  "password": "TestPass123!"
}
```

### ❌ Response (400 Bad Request)
```json
{
  "username": [
    "Este campo es requerido."
  ],
  "password2": [
    "Este campo es requerido."
  ]
}
```

### 🔍 Validación en el Serializer
```python
# En UserRegistrationSerializer (api/serializers.py)
class UserRegistrationSerializer(serializers.ModelSerializer):
    password2 = serializers.CharField(write_only=True, required=True)
    
    class Meta:
        model = CustomUser
        fields = ['username', 'email', 'password', 'password2']
        extra_kwargs = {
            'password': {'write_only': True, 'required': True},
            'username': {'required': True},
            'email': {'required': True}
        }
```

### ✔️ Criterios de Éxito
- ✅ Status code: 400 Bad Request
- ✅ Error de validación para `username`
- ✅ Error de validación para `password2`
- ✅ Mensaje indica "requerido" o "required"

---

## UT-004: Product Discount Percentage Calculation

### 🎯 Objetivo
Verificar cálculo correcto del porcentaje de descuento cuando existe precio original

### 📝 Request
```http
GET /api/products/?has_discount=true&page_size=10
```

### ✅ Response (200 OK)
```json
{
  "count": 15,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 1,
      "name": "iPhone 15 Pro 256GB",
      "sku": "IPHONE15PRO256",
      "price": "5499000.00",
      "original_price": "6500000.00",
      "discount_percentage": 15,
      "stock": 45,
      "rating": "4.8",
      "category": {
        "id": 1,
        "name": "Celulares"
      }
    },
    {
      "id": 5,
      "name": "Samsung Galaxy S24",
      "sku": "GALAXYS24",
      "price": "3299000.00",
      "original_price": "4500000.00",
      "discount_percentage": 27,
      "stock": 32,
      "rating": "4.7",
      "category": {
        "id": 1,
        "name": "Celulares"
      }
    }
  ]
}
```

### 🔍 Cálculo del Método
```python
# En el modelo Product (api/models.py)
def save(self, *args, **kwargs):
    # Calcular descuento automáticamente si hay precio original
    if self.original_price and self.original_price > self.price:
        discount = ((self.original_price - self.price) / self.original_price) * 100
        self.discount_percentage = int(discount)
    super().save(*args, **kwargs)

# Ejemplo 1:
# original_price = 6500000
# price = 5499000
# discount = ((6500000 - 5499000) / 6500000) * 100 = 15.40%
# discount_percentage = int(15.40) = 15

# Ejemplo 2:
# original_price = 4500000
# price = 3299000
# discount = ((4500000 - 3299000) / 4500000) * 100 = 26.69%
# discount_percentage = int(26.69) = 26 (o 27 con round)
```

### ✔️ Criterios de Éxito
- ✅ Status code: 200 OK
- ✅ Productos tienen `original_price` y `price`
- ✅ `discount_percentage` = round(((original_price - price) / original_price) * 100)
- ✅ `original_price` > `price` para todos los productos

---

## UT-005: Discount Percentage - No Original Price

### 🎯 Objetivo
Verificar comportamiento cuando no hay precio original (discount_percentage = 0)

### 📝 Request
```http
GET /api/products/?has_discount=false&page_size=10
```

### ✅ Response (200 OK)
```json
{
  "count": 120,
  "results": [
    {
      "id": 10,
      "name": "Mouse Inalámbrico Logitech M185",
      "sku": "LOGIM185",
      "price": "45000.00",
      "original_price": null,
      "discount_percentage": 0,
      "stock": 150,
      "rating": "4.3"
    },
    {
      "id": 23,
      "name": "Teclado Mecánico RGB",
      "sku": "TECRGB001",
      "price": "180000.00",
      "original_price": null,
      "discount_percentage": 0,
      "stock": 45,
      "rating": "4.5"
    }
  ]
}
```

### 🔍 Validación en el Modelo
```python
# En el modelo Product (api/models.py)
def save(self, *args, **kwargs):
    if self.original_price and self.original_price > self.price:
        discount = ((self.original_price - self.price) / self.original_price) * 100
        self.discount_percentage = int(discount)
    # Si no hay original_price, discount_percentage queda en su valor default (0)
    super().save(*args, **kwargs)
```

### ✔️ Criterios de Éxito
- ✅ Status code: 200 OK
- ✅ Productos sin `original_price` (null)
- ✅ `discount_percentage` = 0
- ✅ Filtro `has_discount=false` funciona correctamente

---

## UT-006: Product In Stock (True)

### 🎯 Objetivo
Verificar detección de productos con stock disponible (stock > 0)

### 📝 Request
```http
GET /api/products/?in_stock=true&page_size=10
```

### ✅ Response (200 OK)
```json
{
  "count": 234,
  "results": [
    {
      "id": 1,
      "name": "iPhone 15 Pro 256GB",
      "sku": "IPHONE15PRO256",
      "price": "5499000.00",
      "stock": 45,
      "rating": "4.8",
      "category": {
        "id": 1,
        "name": "Celulares"
      }
    },
    {
      "id": 2,
      "name": "Samsung Galaxy S24",
      "sku": "GALAXYS24",
      "price": "3299000.00",
      "stock": 32,
      "rating": "4.7",
      "category": {
        "id": 1,
        "name": "Celulares"
      }
    },
    {
      "id": 3,
      "name": "MacBook Pro M3",
      "sku": "MBPROM3",
      "price": "8999000.00",
      "stock": 15,
      "rating": "4.9",
      "category": {
        "id": 2,
        "name": "Computadores"
      }
    }
  ]
}
```

### 🔍 Método del Modelo (Si existe)
```python
# En el modelo Product (api/models.py)
def is_in_stock(self):
    """Retorna True si hay stock disponible"""
    return self.stock > 0

# O en el filtro del ViewSet:
if in_stock_param == 'true':
    queryset = queryset.filter(stock__gt=0)
```

### ✔️ Criterios de Éxito
- ✅ Status code: 200 OK
- ✅ Todos los productos tienen `stock > 0`
- ✅ Campo `stock` es numérico y positivo
- ✅ Si existe campo `is_in_stock`, debe ser `true`

---

## UT-007: Product In Stock (False)

### 🎯 Objetivo
Verificar detección de productos sin stock disponible (stock = 0)

### 📝 Request
```http
GET /api/products/?in_stock=false&page_size=10
```

### ✅ Response (200 OK)
```json
{
  "count": 23,
  "results": [
    {
      "id": 50,
      "name": "PlayStation 5 Digital Edition",
      "sku": "PS5DIGITAL",
      "price": "2299000.00",
      "stock": 0,
      "rating": "4.9",
      "category": {
        "id": 5,
        "name": "Gaming"
      }
    },
    {
      "id": 87,
      "name": "Nintendo Switch OLED Edición Zelda",
      "sku": "SWITCHOLEDZELDA",
      "price": "1799000.00",
      "stock": 0,
      "rating": "4.8",
      "category": {
        "id": 5,
        "name": "Gaming"
      }
    }
  ]
}
```

### 🔍 Método del Modelo (Si existe)
```python
# En el modelo Product (api/models.py)
def is_in_stock(self):
    """Retorna False si no hay stock disponible"""
    return self.stock > 0

# Retorna False cuando stock = 0

# O en el filtro del ViewSet:
if in_stock_param == 'false':
    queryset = queryset.filter(stock=0)
```

### ✔️ Criterios de Éxito
- ✅ Status code: 200 OK
- ✅ Todos los productos tienen `stock = 0`
- ✅ Si existe campo `is_in_stock`, debe ser `false`
- ✅ Filtro `in_stock=false` funciona correctamente

---

## UT-008: Product SKU Unique Validation

### 🎯 Objetivo
Verificar que el SKU sea único en la base de datos

### 📝 Primera Request (Producto 1)
```http
POST /api/products/
Authorization: Bearer {admin_token}
Content-Type: application/json

{
  "name": "Test Product 1729538472",
  "sku": "TEST-SKU-1729538472",
  "description": "Test product for SKU validation",
  "price": 100000,
  "stock": 10,
  "category": 1,
  "brand": 1
}
```

### ✅ Primera Response (201 Created)
```json
{
  "id": 500,
  "name": "Test Product 1729538472",
  "sku": "TEST-SKU-1729538472",
  "slug": "test-product-1729538472",
  "price": "100000.00",
  "original_price": null,
  "discount_percentage": 0,
  "stock": 10,
  "rating": "0.0",
  "category": {
    "id": 1,
    "name": "Celulares"
  },
  "brand": {
    "id": 1,
    "name": "Apple"
  }
}
```

### 📝 Segunda Request (Mismo SKU)
```http
POST /api/products/
Authorization: Bearer {admin_token}
Content-Type: application/json

{
  "name": "Another Product",
  "sku": "TEST-SKU-1729538472",
  "description": "Attempting duplicate SKU",
  "price": 200000,
  "stock": 5,
  "category": 1,
  "brand": 1
}
```

### ❌ Segunda Response (400 Bad Request)
```json
{
  "sku": [
    "product con este sku ya existe."
  ]
}
```

### 🔍 Validación en el Modelo
```python
# En el modelo Product (api/models.py)
sku = models.CharField(max_length=100, unique=True, verbose_name='SKU')

# Al intentar crear producto con SKU duplicado:
# raise IntegrityError: UNIQUE constraint failed: api_product.sku
```

### ✔️ Criterios de Éxito
- ✅ Primera creación: Status 201
- ✅ Segunda creación: Status 400
- ✅ Error de validación para campo `sku`
- ✅ Mensaje indica "unique", "existe" o "duplicado"

---

## UT-009: Product Price Positive Validation

### 🎯 Objetivo
Verificar que el precio debe ser positivo (no negativo ni cero)

### 📝 Request (Precio Negativo)
```http
POST /api/products/
Authorization: Bearer {admin_token}
Content-Type: application/json

{
  "name": "Test Negative Price",
  "sku": "NEGATIVE-1729538472",
  "description": "Testing price validation",
  "price": -1000,
  "stock": 10,
  "category": 1,
  "brand": 1
}
```

### ❌ Response (400 Bad Request)
```json
{
  "price": [
    "Ensure this value is greater than or equal to 0.00."
  ]
}
```

### 🔍 Validador en el Modelo
```python
# En el modelo Product (api/models.py)
from django.core.validators import MinValueValidator
from decimal import Decimal

class Product(models.Model):
    price = models.DecimalField(
        max_digits=10,
        decimal_places=0,
        validators=[MinValueValidator(Decimal('0.00'))],
        verbose_name='Precio'
    )
```

### ✔️ Criterios de Éxito
- ✅ Status code: 400 Bad Request
- ✅ Error de validación para campo `price`
- ✅ Mensaje indica valor mínimo o valor positivo
- ✅ ValidationError es capturado correctamente

---

## UT-010: Cart Get Total Items Multiple

### 🎯 Objetivo
Verificar suma correcta de items en carrito (suma de cantidades)

### 📝 Precondición: Agregar Items al Carrito
```http
POST /api/cart/items/
Authorization: Bearer {user_token}
Content-Type: application/json

{"product_id": 1, "quantity": 2}
```
```http
POST /api/cart/items/
{"product_id": 2, "quantity": 3}
```
```http
POST /api/cart/items/
{"product_id": 3, "quantity": 1}
```

### 📝 Request
```http
GET /api/cart/
Authorization: Bearer {user_token}
```

### ✅ Response (200 OK)
```json
{
  "id": 10,
  "user": {
    "id": 5,
    "username": "testuser"
  },
  "items": [
    {
      "id": 20,
      "product": {
        "id": 1,
        "name": "iPhone 15 Pro 256GB",
        "price": "5499000.00",
        "image": "https://..."
      },
      "quantity": 2,
      "subtotal": "10998000.00"
    },
    {
      "id": 21,
      "product": {
        "id": 2,
        "name": "Samsung Galaxy S24",
        "price": "3299000.00",
        "image": "https://..."
      },
      "quantity": 3,
      "subtotal": "9897000.00"
    },
    {
      "id": 22,
      "product": {
        "id": 3,
        "name": "AirPods Pro 2",
        "price": "899000.00",
        "image": "https://..."
      },
      "quantity": 1,
      "subtotal": "899000.00"
    }
  ],
  "total_items": 6,
  "total_price": "21794000.00",
  "created_at": "2024-10-22T10:30:00Z",
  "updated_at": "2024-10-22T11:15:00Z"
}
```

### 🔍 Método del Modelo
```python
# En el modelo Cart (api/models.py)
@property
def total_items(self):
    """Retorna la suma de cantidades de todos los items"""
    return sum(item.quantity for item in self.items.all())

# Cálculo:
# Item 1: quantity = 2
# Item 2: quantity = 3
# Item 3: quantity = 1
# total_items = 2 + 3 + 1 = 6

@property
def total_price(self):
    """Retorna la suma de subtotales de todos los items"""
    return sum(item.subtotal for item in self.items.all())

# Cada CartItem tiene:
@property
def subtotal(self):
    return self.product.price * self.quantity
```

### ✔️ Criterios de Éxito
- ✅ Status code: 200 OK
- ✅ Campo `total_items` existe y es numérico
- ✅ `total_items` = suma de todas las cantidades
- ✅ `total_price` = suma de todos los subtotales
- ✅ Cada item tiene `subtotal` = `price * quantity`

---

## 📝 Notas de Implementación

### Autenticación Requerida
Las siguientes pruebas requieren autenticación:
- **UT-008**: Requiere token de admin para crear productos
- **UT-009**: Requiere token de admin para crear productos
- **UT-010**: Requiere token de usuario para acceder al carrito

### Variables de Entorno Sugeridas
```javascript
// En Alkosto_Testing_Environment.postman_environment.json
{
  "base_url": "http://localhost:8000",
  "access_token": "",  // Se obtiene después del login
  "admin_token": "",   // Token de usuario admin
  "user_token": ""     // Token de usuario regular
}
```

### Orden de Ejecución Recomendado
1. UT-001 a UT-003: Tests de CustomUser (no requieren auth)
2. Login como admin (para obtener admin_token)
3. UT-004 a UT-009: Tests de Product
4. Login como usuario regular (para obtener user_token)
5. UT-010: Tests de Cart

---

## 🎯 Resumen de Cobertura

| Componente | Casos de Prueba | Prioridad |
|------------|----------------|-----------|
| **CustomUser Model** | UT-001, UT-002, UT-003 | Alta |
| **Product Model** | UT-004, UT-005, UT-006, UT-007, UT-008, UT-009 | Alta |
| **Cart Model** | UT-010 | Alta |

**Total**: 10 casos de prueba unitaria

---

## 📚 Referencias

- **Modelos**: `backend_alkosto/api/models.py`
- **Serializers**: `backend_alkosto/api/serializers.py`
- **Views**: `backend_alkosto/api/views.py`
- **Colección Postman**: `Alkosto_Unit_Tests.postman_collection.json`

---

**Última actualización**: 22 de Octubre de 2025  
**Versión**: 2.0.0  
**Total de pruebas unitarias documentadas**: 10 casos basados en plan de pruebas

