# 📊 TABLA DETALLADA DE CASOS DE PRUEBA UNITARIA - PROYECTO ALKOSTO

| ID | Nombre de la Prueba | Objetivo | Precondiciones | Pasos | Resultado Esperado | Prioridad | Componente |
|----|-------------------|----------|----------------|-------|-------------------|-----------|------------|
| **UT-001** | `test_customuser_str_representation` | Verificar que el método `__str__()` retorne el formato correcto | Usuario creado con username="testuser" y email="test@alkosto.com" | 1. Crear usuario con datos válidos<br>2. Llamar método `str(user)` | Retorna "testuser (test@alkosto.com)" | Alta | CustomUser Model |
| **UT-002** | `test_customuser_email_unique_validation` | Verificar que el email sea único en la base de datos | Base de datos limpia | 1. Crear primer usuario con email="test@alkosto.com"<br>2. Intentar crear segundo usuario con mismo email<br>3. Capturar excepción | Debe lanzar `IntegrityError` por violación de unicidad | Alta | CustomUser Model |
| **UT-003** | `test_customuser_required_fields` | Verificar validación de campos obligatorios | Base de datos limpia | 1. Intentar crear usuario sin username<br>2. Intentar crear usuario sin email<br>3. Validar errores | Debe lanzar `ValidationError` para campos faltantes | Media | CustomUser Model |
| **UT-004** | `test_product_discount_percentage_calculation` | Verificar cálculo correcto del porcentaje de descuento | Producto con price=100000 y original_price=150000 | 1. Crear producto con precios definidos<br>2. Llamar `get_discount_percentage()`<br>3. Verificar cálculo | Retorna 33 (33% de descuento) | Alta | Product Model |
| **UT-005** | `test_product_discount_percentage_no_original` | Verificar comportamiento cuando no hay precio original | Producto con price=100000 y original_price=None | 1. Crear producto sin precio original<br>2. Llamar `get_discount_percentage()` | Retorna 0 (sin descuento) | Media | Product Model |
| **UT-006** | `test_product_is_in_stock_true` | Verificar detección de stock disponible | Producto con stock=10 | 1. Crear producto con stock > 0<br>2. Llamar `is_in_stock()` | Retorna True | Alta | Product Model |
| **UT-007** | `test_product_is_in_stock_false` | Verificar detección de stock agotado | Producto con stock=0 | 1. Crear producto con stock = 0<br>2. Llamar `is_in_stock()` | Retorna False | Alta | Product Model |
| **UT-008** | `test_product_sku_unique_validation` | Verificar que SKU sea único | Base de datos con producto SKU="TEST001" | 1. Crear producto con SKU="TEST001"<br>2. Intentar crear segundo producto con mismo SKU | Debe lanzar `IntegrityError` | Media | Product Model |
| **UT-009** | `test_product_price_positive_validation` | Verificar que el precio sea positivo | Datos de producto con precio negativo | 1. Intentar crear producto con price=-1000<br>2. Validar datos | Debe lanzar `ValidationError` | Media | Product Model |
| **UT-010** | `test_cart_get_total_items_multiple` | Verificar suma correcta de items en carrito | Carrito con 3 productos: cantidades 2, 3, 1 | 1. Crear carrito<br>2. Agregar 3 CartItems con cantidades diferentes<br>3. Llamar `get_total_items()` | Retorna 6 (suma total de cantidades) | Alta | Cart Model |
| **UT-011** | `test_cart_get_subtotal_calculation` | Verificar cálculo correcto de subtotal | Carrito con items: P1(precio=50000, qty=2), P2(precio=30000, qty=1) | 1. Crear carrito con items definidos<br>2. Llamar `get_subtotal()` | Retorna 130000 (50000*2 + 30000*1) | Alta | Cart Model |
| **UT-012** | `test_cart_get_total_with_tax` | Verificar cálculo de total con IVA incluido | Carrito con subtotal=100000 | 1. Crear carrito con subtotal conocido<br>2. Llamar `get_total()`<br>3. Verificar aplicación IVA 19% | Retorna 119000 (100000 + 19% IVA) | Alta | Cart Model |
| **UT-013** | `test_cart_empty_totals` | Verificar comportamiento con carrito vacío | Carrito sin items | 1. Crear carrito vacío<br>2. Llamar métodos de cálculo | `get_total_items()=0`, `get_subtotal()=0`, `get_total()=0` | Media | Cart Model |
| **UT-014** | `test_cartitem_get_total_price` | Verificar cálculo de precio total por item | CartItem con producto precio=25000, cantidad=3 | 1. Crear CartItem con datos conocidos<br>2. Llamar `get_total_price()` | Retorna 75000 (25000 * 3) | Alta | CartItem Model |
| **UT-015** | `test_cartitem_quantity_positive_validation` | Verificar que cantidad sea positiva | Datos con quantity=-1 | 1. Intentar crear CartItem con cantidad negativa<br>2. Validar datos | Debe lanzar `ValidationError` | Media | CartItem Model |
| **UT-016** | `test_category_str_representation` | Verificar formato de `__str__()` en categoría | Categoría con name="Celulares" | 1. Crear categoría<br>2. Llamar `str(category)` | Retorna "Celulares" | Baja | Category Model |
| **UT-017** | `test_category_slug_unique_validation` | Verificar unicidad de slug en categorías | Categoría existente con slug="celulares" | 1. Crear categoría con slug específico<br>2. Intentar crear otra con mismo slug | Debe lanzar `IntegrityError` | Media | Category Model |
| **UT-018** | `test_brand_str_representation` | Verificar formato de `__str__()` en marca | Brand con name="Apple" | 1. Crear marca<br>2. Llamar `str(brand)` | Retorna "Apple" | Baja | Brand Model |
| **UT-019** | `test_brand_slug_unique_validation` | Verificar unicidad de slug en marcas | Brand existente con slug="apple" | 1. Crear marca con slug específico<br>2. Intentar crear otra con mismo slug | Debe lanzar `IntegrityError` | Media | Brand Model |
| **UT-020** | `test_order_calculate_total` | Verificar cálculo total de orden | Orden con items de diferentes precios | 1. Crear orden con OrderItems<br>2. Llamar `calculate_total()` | Retorna suma correcta de todos los items | Alta | Order Model |
| **UT-021** | `test_user_registration_serializer_valid` | Verificar validación exitosa con datos correctos | Datos válidos de registro | 1. Crear serializer con datos válidos<br>2. Llamar `is_valid()` | Retorna True y serializer.errors está vacío | Alta | UserRegistrationSerializer |
| **UT-022** | `test_user_registration_password_mismatch` | Verificar error cuando contraseñas no coinciden | Datos con password="Pass123" y password2="Pass456" | 1. Crear serializer con contraseñas diferentes<br>2. Llamar `is_valid()` | Retorna False con error específico de contraseñas | Alta | UserRegistrationSerializer |
| **UT-023** | `test_user_registration_invalid_email` | Verificar validación de formato de email | Datos con email="invalid-email" | 1. Crear serializer con email inválido<br>2. Llamar `is_valid()` | Retorna False con error de formato de email | Media | UserRegistrationSerializer |
| **UT-024** | `test_user_registration_required_fields` | Verificar validación de campos requeridos | Datos con campos faltantes | 1. Crear serializer sin username<br>2. Llamar `is_valid()` | Retorna False con errores de campos requeridos | Media | UserRegistrationSerializer |
| **UT-025** | `test_product_list_serializer_fields` | Verificar serialización correcta de campos | Producto con todos los campos poblados | 1. Crear ProductListSerializer<br>2. Serializar producto<br>3. Verificar campos | Incluye: id, name, price, image, rating, stock | Media | ProductListSerializer |
| **UT-026** | `test_product_detail_serializer_relations` | Verificar serialización de relaciones | Producto con categoría y marca asociadas | 1. Crear ProductDetailSerializer<br>2. Serializar producto<br>3. Verificar relaciones | Incluye datos anidados de category y brand | Media | ProductDetailSerializer |
| **UT-027** | `test_cart_serializer_totals` | Verificar cálculos en serialización de carrito | Carrito con múltiples items | 1. Crear CartSerializer<br>2. Serializar carrito<br>3. Verificar campos calculados | Incluye: total_items, subtotal, total con cálculos correctos | Alta | CartSerializer |
| **UT-028** | `test_order_create_serializer_validation` | Verificar validación en creación de orden | Datos de orden válidos | 1. Crear OrderCreateSerializer<br>2. Validar datos<br>3. Llamar `save()` | Crea orden exitosamente con todos los campos | Alta | OrderCreateSerializer |
| **UT-029** | `test_register_user_view_success` | Verificar registro exitoso de usuario | Request POST con datos válidos | 1. Simular POST a `/api/register/`<br>2. Procesar request<br>3. Verificar response | Retorna status 201 con `success: true` y datos del usuario | Alta | register_user View |
| **UT-030** | `test_register_user_view_invalid_data` | Verificar respuesta con datos inválidos | Request POST con email inválido | 1. Simular POST con datos incorrectos<br>2. Procesar request<br>3. Verificar response | Retorna status 400 con `success: false` y errores | Media | register_user View |
| **UT-031** | `test_register_user_view_duplicate_email` | Verificar error con email duplicado | Usuario existente con email específico | 1. Crear usuario existente<br>2. Intentar registrar con mismo email<br>3. Verificar response | Retorna status 400 con error de email duplicado | Media | register_user View |
| **UT-032** | `test_product_viewset_list` | Verificar listado de productos | Base de datos con 5 productos activos | 1. Simular GET a `/api/products/`<br>2. Procesar request<br>3. Verificar response | Retorna lista de productos con paginación | Media | ProductViewSet |
| **UT-033** | `test_product_viewset_search` | Verificar búsqueda de productos | Productos con nombres variados | 1. Simular GET con query "iphone"<br>2. Procesar búsqueda<br>3. Verificar filtrado | Retorna solo productos que coinciden con búsqueda | Media | ProductViewSet |
| **UT-034** | `test_cart_viewset_add_item` | Verificar adición de item al carrito | Usuario autenticado y producto válido | 1. Simular POST para agregar item<br>2. Procesar request<br>3. Verificar creación | Crea CartItem y actualiza totales del carrito | Alta | CartViewSet |
| **UT-035** | `test_cart_viewset_update_quantity` | Verificar actualización de cantidad | CartItem existente con cantidad=1 | 1. Simular PUT con quantity=3<br>2. Procesar request<br>3. Verificar actualización | Actualiza cantidad y recalcula totales | Alta | CartViewSet |
| **UT-036** | `test_order_viewset_create` | Verificar creación de orden | Carrito con items válidos | 1. Simular POST para crear orden<br>2. Procesar request<br>3. Verificar creación | Crea orden y transfiere items del carrito | Alta | OrderViewSet |
| **UT-037** | `test_order_viewset_list_user_orders` | Verificar listado de órdenes por usuario | Usuario con 3 órdenes históricas | 1. Simular GET a `/api/orders/`<br>2. Verificar filtrado por usuario<br>3. Verificar response | Retorna solo órdenes del usuario autenticado | Media | OrderViewSet |
| **UT-038** | `test_custom_validators_sku_format` | Verificar validación de formato SKU | SKU con formato inválido | 1. Aplicar validador de SKU<br>2. Pasar valor inválido<br>3. Capturar excepción | Lanza ValidationError con mensaje específico | Baja | Custom Validators |
| **UT-039** | `test_price_calculation_utils` | Verificar funciones de cálculo de precios | Precio base y porcentaje de descuento | 1. Llamar función de cálculo<br>2. Pasar parámetros conocidos<br>3. Verificar resultado | Retorna precio con descuento aplicado correctamente | Media | Utils Functions |
| **UT-040** | `test_tax_calculation_utils` | Verificar cálculo de impuestos (IVA) | Subtotal=100000 | 1. Llamar función de cálculo de IVA<br>2. Pasar subtotal conocido<br>3. Verificar resultado | Retorna 19000 (19% de IVA colombiano) | Media | Utils Functions |
| **UT-041** | `test_product_search_sql_injection` | Verificar protección contra inyección SQL en búsquedas | Base de datos con productos de prueba | 1. Enviar query malicioso "'; DROP TABLE products; --"<br>2. Procesar búsqueda<br>3. Verificar que tablas siguen intactas | No ejecuta código SQL malicioso, retorna resultados vacíos | Alta | ProductViewSet |
| **UT-042** | `test_user_input_xss_sanitization` | Verificar sanitización de XSS en campos de texto | Datos con script malicioso | 1. Crear usuario con first_name="&lt;script&gt;alert('xss')&lt;/script&gt;"<br>2. Guardar y recuperar<br>3. Verificar sanitización | Campo contiene texto plano sin tags HTML | Alta | CustomUser Model |
| **UT-043** | `test_cart_concurrent_modification` | Verificar manejo de modificaciones concurrentes del carrito | Carrito con item quantity=5 | 1. Simular 2 requests simultáneos actualizando quantity<br>2. Verificar consistencia final<br>3. Verificar no hay condiciones de carrera | Solo una modificación prevalece, no hay corrupción de datos | Media | CartViewSet |
| **UT-044** | `test_product_price_boundary_values` | Verificar comportamiento en valores límite de precios | Productos con precios extremos | 1. Crear producto con price=0.01<br>2. Crear producto con price=999999999<br>3. Verificar validaciones | Acepta valores dentro de rango válido, rechaza fuera de límites | Media | Product Model |
| **UT-045** | `test_cart_maximum_items_limit` | Verificar límite máximo de items en carrito | Carrito con 99 items diferentes | 1. Intentar agregar item #100<br>2. Verificar respuesta<br>3. Verificar estado del carrito | Retorna error "Límite máximo de items alcanzado" | Media | Cart Model |
| **UT-046** | `test_order_creation_insufficient_stock` | Verificar creación de orden con stock insuficiente | Producto con stock=1, carrito con quantity=2 | 1. Intentar crear orden<br>2. Verificar validación de stock<br>3. Verificar estado de orden | Orden no se crea, retorna error de stock insuficiente | Alta | OrderViewSet |
| **UT-047** | `test_user_password_complexity_validation` | Verificar validación de complejidad de contraseñas | Contraseñas con diferentes niveles de complejidad | 1. Probar "123456"<br>2. Probar "password"<br>3. Probar "MyP@ssw0rd123" | Rechaza débiles, acepta contraseñas complejas según policy | Alta | UserRegistrationSerializer |
| **UT-048** | `test_product_discount_edge_cases` | Verificar cálculo de descuentos en casos extremos | Productos con descuentos 0%, 100%, >100% | 1. Probar descuento 0%<br>2. Probar descuento 100%<br>3. Probar original_price < price | Maneja correctamente todos los casos edge sin errores | Media | Product Model |

## 📊 **RESUMEN DE DISTRIBUCIÓN ACTUALIZADO**

### **Por Prioridad:**
- **Alta**: 24 casos (50%)
- **Media**: 21 casos (43.75%)  
- **Baja**: 3 casos (6.25%)

### **Por Componente:**
- **Models**: 24 casos (50%)
- **Serializers**: 9 casos (18.75%)
- **Views/ViewSets**: 12 casos (25%)
- **Utils/Validators**: 3 casos (6.25%)

## 📊 **RESUMEN DE DISTRIBUCIÓN ORIGINAL**

### **Por Prioridad:**
- **Alta**: 20 casos (50%)
- **Media**: 17 casos (42.5%)  
- **Baja**: 3 casos (7.5%)

### **Por Componente:**
- **Models**: 20 casos (50%)
- **Serializers**: 8 casos (20%)
- **Views/ViewSets**: 9 casos (22.5%)
- **Utils/Validators**: 3 casos (7.5%)

### **Cobertura Funcional:**
- ✅ Autenticación y usuarios
- ✅ Gestión de productos  
- ✅ Carrito de compras
- ✅ Sistema de órdenes
- ✅ Validaciones y cálculos
- ✅ APIs REST principales