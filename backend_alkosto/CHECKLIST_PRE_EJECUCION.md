# ✅ CHECKLIST DE VALIDACIÓN PRE-EJECUCIÓN
## Pruebas de Integración - Proyecto Alkosto

Usa este checklist antes de ejecutar la suite completa de pruebas de integración para asegurar que todo esté configurado correctamente.

---

## 📋 Requisitos Previos

### 1. Software y Herramientas

- [ ] **Postman Desktop** instalado (v10.0+)
- [ ] **Node.js** instalado (para Newman CLI)
- [ ] **Newman** instalado globalmente
  ```powershell
  npm install -g newman
  npm install -g newman-reporter-html
  ```
- [ ] **Python 3.8+** instalado
- [ ] **Git** instalado (para control de versiones)

### 2. Backend Django

- [ ] Entorno virtual activado
  ```powershell
  cd backend_alkosto
  .\venv\Scripts\Activate.ps1
  ```

- [ ] Dependencias instaladas
  ```powershell
  pip install -r requirements.txt
  ```

- [ ] Migraciones aplicadas
  ```powershell
  python manage.py migrate
  ```

- [ ] Servidor corriendo en puerto 8000
  ```powershell
  python manage.py runserver
  ```
  Verificar accediendo a: http://127.0.0.1:8000/api/

### 3. Base de Datos

- [ ] Base de datos creada (SQLite/PostgreSQL)
- [ ] Migraciones aplicadas sin errores
- [ ] Datos de prueba cargados:
  - [ ] Al menos 10 productos en diferentes categorías
  - [ ] Categorías: celulares, gaming, tv, audio, accesorios
  - [ ] Productos con stock > 10 unidades
  - [ ] Usuario administrador creado (`is_staff=True`)

**Verificar productos**:
```powershell
python manage.py shell
>>> from api.models import Product
>>> Product.objects.count()  # Debe retornar >= 10
>>> Product.objects.filter(category='celulares').count()  # Debe retornar >= 3
```

**Crear usuario admin** (si no existe):
```powershell
python manage.py createsuperuser
```

### 4. Configuración de Django

- [ ] `settings.py` configurado correctamente:
  - [ ] `DEBUG = True` (para ambiente de testing)
  - [ ] `ALLOWED_HOSTS` incluye `127.0.0.1`, `localhost`
  - [ ] `CORS_ALLOWED_ORIGINS` configurado si usas frontend separado
  - [ ] JWT settings configurados:
    ```python
    SIMPLE_JWT = {
        'ACCESS_TOKEN_LIFETIME': timedelta(hours=5),
        'REFRESH_TOKEN_LIFETIME': timedelta(days=7),
        ...
    }
    ```

- [ ] URLs configuradas en `urls.py`:
  - [ ] `/api/auth/register/`
  - [ ] `/api/auth/login/`
  - [ ] `/api/auth/profile/`
  - [ ] `/api/auth/token/refresh/`
  - [ ] `/api/products/`
  - [ ] `/api/cart/`
  - [ ] `/api/orders/`

- [ ] Servicio de Email configurado:
  ```python
  # Para testing, usar backend de consola:
  EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'
  ```

---

## 📁 Archivos de Postman

### 5. Archivos Importados

- [ ] `Alkosto_Integration_Tests.postman_collection.json` importado en Postman
- [ ] `Alkosto_Testing_Environment.postman_environment.json` importado en Postman
- [ ] Ambiente seleccionado en Postman (esquina superior derecha)

### 6. Variables de Ambiente

Verificar que las siguientes variables estén configuradas en el ambiente:

- [ ] `base_url` = `http://127.0.0.1:8000`
- [ ] `test_password` = `TestPass123!`
- [ ] Las siguientes variables pueden estar vacías (se generan automáticamente):
  - `access_token`
  - `refresh_token`
  - `test_username`
  - `test_email`
  - `test_user_id`
  - `test_product_id`
  - `cart_item_1_id`
  - `cart_item_2_id`
  - `test_order_id`

---

## 🧪 Validación de Endpoints

### 7. Verificar Conectividad

Ejecuta estos comandos en PowerShell o en Postman para verificar que los endpoints responden:

#### Health Check General
```powershell
Invoke-WebRequest -Uri "http://127.0.0.1:8000/api/" -Method GET
# Debe retornar 200 OK
```

#### Endpoint de Productos
```powershell
Invoke-WebRequest -Uri "http://127.0.0.1:8000/api/products/" -Method GET
# Debe retornar 200 OK con lista de productos
```

#### Endpoint de Registro (POST)
En Postman, crear un request manual:
```
POST http://127.0.0.1:8000/api/auth/register/
Content-Type: application/json

{
  "username": "test_validation",
  "email": "test@validation.com",
  "password": "TestPass123!",
  "password2": "TestPass123!"
}
```
- [ ] Debe retornar 201 Created

---

## 🔐 Permisos y Autenticación

### 8. Usuario Administrador

- [ ] Usuario admin existe en la base de datos
- [ ] Puede hacer login exitosamente
- [ ] Tiene permisos `is_staff = True`
- [ ] Puede crear/editar/eliminar productos

**Verificar**:
```powershell
python manage.py shell
>>> from api.models import CustomUser  # o User según tu modelo
>>> admin = CustomUser.objects.filter(is_staff=True).first()
>>> print(admin.username if admin else "No admin user found")
```

### 9. JWT Configuration

- [ ] Tokens JWT se generan correctamente en login
- [ ] Access token expira en 5 horas
- [ ] Refresh token expira en 7 días
- [ ] Renovación de tokens funciona

---

## 📊 Preparación de Datos de Prueba

### 10. Productos

Verificar que existen productos en estas categorías:

- [ ] **Celulares**: >= 3 productos
- [ ] **Gaming**: >= 2 productos
- [ ] **TV**: >= 2 productos
- [ ] **Audio**: >= 2 productos
- [ ] **Accesorios**: >= 1 producto

**Script de verificación**:
```python
from api.models import Product

categories = ['celulares', 'gaming', 'tv', 'audio', 'accesorios']
for cat in categories:
    count = Product.objects.filter(category=cat).count()
    print(f"{cat}: {count} productos")
```

### 11. Stock de Productos

- [ ] Todos los productos activos tienen `stock >= 10`
- [ ] Al menos 2 productos con `stock >= 20` (para pruebas de carrito)

**Verificar y actualizar**:
```python
from api.models import Product

# Ver productos con stock bajo
low_stock = Product.objects.filter(stock__lt=10)
print(f"Productos con stock < 10: {low_stock.count()}")

# Actualizar stock si es necesario
Product.objects.filter(stock__lt=10).update(stock=20)
```

---

## 🔧 Configuración Avanzada

### 12. Logs y Debugging

- [ ] Logs de Django configurados para ver requests
- [ ] Consola de Django muestra actividad de requests
- [ ] Errores se muestran en consola si `DEBUG=True`

### 13. Caché y Sesiones

- [ ] Caché limpiado (si aplica)
  ```powershell
  python manage.py clear_cache
  ```
- [ ] Sesiones antiguas eliminadas
  ```powershell
  python manage.py clearsessions
  ```

### 14. CORS (si aplica)

Si el frontend está en un dominio diferente:

- [ ] `django-cors-headers` instalado
- [ ] `CORS_ALLOWED_ORIGINS` configurado en `settings.py`
- [ ] Middleware de CORS agregado a `MIDDLEWARE`

---

## 🚀 Ejecución Final

### 15. Pre-Test Validation

Antes de ejecutar la suite completa:

- [ ] Backend está corriendo sin errores
- [ ] No hay migraciones pendientes
  ```powershell
  python manage.py showmigrations
  # Verificar que todos tienen [X]
  ```
- [ ] Postman puede conectarse a `http://127.0.0.1:8000`
- [ ] Variables de ambiente están configuradas

### 16. Ejecución de Prueba Individual

Ejecutar **IT-002.1** (Product Search Simple) manualmente:

- [ ] Enviar request desde Postman
- [ ] Recibir status 200 OK
- [ ] Respuesta contiene lista de productos
- [ ] Todos los tests pasan (✅)

Si esta prueba pasa, estás listo para la suite completa.

---

## ✅ CHECKLIST COMPLETO

Si marcaste **TODAS** las casillas anteriores, estás listo para ejecutar la suite completa:

### Opción 1: Postman GUI
```
1. Clic derecho en "Alkosto - Pruebas de Integración Completas"
2. Seleccionar "Run collection"
3. Click en "Run Alkosto..."
```

### Opción 2: Newman CLI
```powershell
cd backend_alkosto
.\run-integration-tests.ps1
```

---

## 🐛 Si Algo Falla

### Problemas Comunes

| Problema | Solución |
|----------|----------|
| Backend no responde | Verificar que `python manage.py runserver` está corriendo |
| 401 Unauthorized | Ejecutar IT-001 primero para generar tokens |
| 404 Not Found | Verificar que las URLs en `urls.py` están correctas |
| Productos no encontrados | Cargar datos de prueba en la BD |
| Tests de cálculo fallan | Verificar configuración de IVA (19%) en backend |

### Logs de Debugging

Si las pruebas fallan, revisar:

1. **Consola de Django**: Ver requests y errores
2. **Postman Console**: Ver detalles de requests/responses
3. **Postman Test Results**: Ver qué validaciones fallaron
4. **Newman Reports**: Si usas CLI, revisar reportes HTML/JSON

---

## 📞 Recursos Adicionales

- **Guía Completa**: `GUIA_PRUEBAS_INTEGRACION_POSTMAN.md`
- **Ejemplos de Respuestas**: `EJEMPLOS_RESPUESTAS_TESTS_INTEGRACION.md`
- **README Rápido**: `README_TESTS_INTEGRACION.md`

---

## 📝 Notas Finales

- ✅ Este checklist garantiza que tienes el ambiente configurado correctamente
- ✅ Si todas las verificaciones pasan, las pruebas deberían ejecutarse al 100%
- ✅ Guarda este checklist para futuras ejecuciones

**¡Buena suerte con las pruebas! 🚀**

---

**Última actualización**: 21 de Octubre de 2025  
**Versión**: 1.0.0
