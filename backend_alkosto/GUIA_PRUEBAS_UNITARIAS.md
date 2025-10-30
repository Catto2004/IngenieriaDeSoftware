# 🧪 Guía de Pruebas Unitarias - Sistema Alkosto

## 📋 Descripción General

Este documento proporciona instrucciones detalladas para ejecutar las **10 pruebas unitarias** basadas en el plan de pruebas del proyecto Alkosto.

---

## 📦 Archivos Relacionados

| Archivo | Descripción |
|---------|-------------|
| `Alkosto_Unit_Tests.postman_collection.json` | Colección completa de Postman con las 10 pruebas unitarias |
| `EJEMPLOS_RESPUESTAS_TESTS_UNITARIOS.md` | Ejemplos detallados de respuestas esperadas |
| `Alkosto_Testing_Environment.postman_environment.json` | Variables de entorno para las pruebas |

---

## 🚀 Configuración Inicial

### 1. Importar Colección en Postman

```bash
# Ruta del archivo
backend_alkosto/Alkosto_Unit_Tests.postman_collection.json
```

**Pasos en Postman:**
1. Abre Postman
2. Click en **Import** (esquina superior izquierda)
3. Arrastra el archivo `Alkosto_Unit_Tests.postman_collection.json`
4. Click en **Import**

### 2. Importar Environment

```bash
# Ruta del archivo
backend_alkosto/Alkosto_Testing_Environment.postman_environment.json
```

**Pasos en Postman:**
1. Click en el ícono de **Environments** (⚙️)
2. Click en **Import**
3. Selecciona `Alkosto_Testing_Environment.postman_environment.json`
4. Activa el environment seleccionándolo en el dropdown superior derecho

### 3. Verificar Backend Ejecutándose

Asegúrate de que el backend Django esté corriendo:

```powershell
# Navegar al directorio del backend
cd backend_alkosto

# Activar entorno virtual (si aplica)
.\venv\Scripts\Activate.ps1

# Iniciar servidor
python manage.py runserver
```

El servidor debe estar corriendo en: `http://localhost:8000`

---

## 📊 Plan de Pruebas Unitarias

### Resumen de Casos de Prueba

| ID | Nombre | Componente | Prioridad | Autenticación |
|----|--------|------------|-----------|---------------|
| **UT-001** | CustomUser String Representation | CustomUser Model | Alta | ❌ No |
| **UT-002** | Email Unique Validation | CustomUser Model | Alta | ❌ No |
| **UT-003** | Required Fields Validation | CustomUser Model | Media | ❌ No |
| **UT-004** | Discount Percentage Calculation | Product Model | Alta | ❌ No |
| **UT-005** | Product No Original Price | Product Model | Media | ❌ No |
| **UT-006** | Product Is In Stock (True) | Product Model | Alta | ❌ No |
| **UT-007** | Product Is In Stock (False) | Product Model | Alta | ❌ No |
| **UT-008** | Product SKU Unique Validation | Product Model | Media | ✅ Admin |
| **UT-009** | Product Price Positive Validation | Product Model | Media | ✅ Admin |
| **UT-010** | Cart Get Total Items Multiple | Cart Model | Alta | ✅ User |

---

## 🔑 Configuración de Autenticación

### Obtener Token de Admin (UT-008, UT-009)

**Método 1: Usar endpoint de login**
```http
POST http://localhost:8000/api/auth/login/
Content-Type: application/json

{
  "username": "admin",
  "password": "admin123"
}
```

**Método 2: Crear usuario admin**
```powershell
# En el directorio backend_alkosto
python manage.py createsuperuser
```

**Configurar en Environment:**
1. Abre el environment en Postman
2. Agrega variable `access_token` con el token obtenido
3. Guarda los cambios

### Obtener Token de Usuario (UT-010)

**Crear usuario de prueba:**
```http
POST http://localhost:8000/api/auth/register/
Content-Type: application/json

{
  "username": "testuser_cart",
  "email": "testuser@alkosto.com",
  "password": "TestPass123!",
  "password2": "TestPass123!"
}
```

La respuesta incluirá el `access_token` que puedes usar para UT-010.

---

## ▶️ Ejecución de Pruebas

### Opción 1: Ejecutar Prueba Individual

1. Abre la colección **Alkosto - Unit Tests Collection**
2. Selecciona una prueba (ej. UT-001)
3. Click en **Send**
4. Verifica el resultado en la pestaña **Test Results**

**Ejemplo de salida exitosa:**
```
✓ [UT-001] Status code es 201 Created
✓ [UT-001] Usuario creado exitosamente
✓ [UT-001] Formato __str__() correcto: "username (email)"
✓ [UT-001] Campos requeridos presentes
✅ UT-001 PASSED: CustomUser __str__() representation verified
```

### Opción 2: Ejecutar Toda la Colección

1. Click derecho en la colección **Alkosto - Unit Tests Collection**
2. Selecciona **Run collection**
3. Configura opciones:
   - **Iterations**: 1
   - **Delay**: 100ms (para evitar conflictos)
   - **Save responses**: ✅
4. Click en **Run Alkosto - Unit Tests**

### Opción 3: Ejecutar con Newman (CLI)

```powershell
# Instalar Newman (si no está instalado)
npm install -g newman

# Ejecutar colección
newman run Alkosto_Unit_Tests.postman_collection.json `
  -e Alkosto_Testing_Environment.postman_environment.json `
  --reporters cli,html `
  --reporter-html-export newman-results.html
```

---

## 📝 Interpretación de Resultados

### Estados de Prueba

| Símbolo | Estado | Descripción |
|---------|--------|-------------|
| ✅ | PASSED | Prueba exitosa - todos los assertions pasaron |
| ❌ | FAILED | Prueba fallida - al menos un assertion falló |
| ⚠️ | SKIPPED | Prueba omitida - precondiciones no cumplidas |

### Verificaciones Comunes

Cada prueba incluye verificaciones específicas:

#### UT-001: CustomUser String Representation
- ✅ Status code: 201 Created
- ✅ Usuario creado con username y email correctos
- ✅ Formato de representación: `"username (email)"`

#### UT-002: Email Unique Validation
- ✅ Primera creación: Status 201
- ✅ Segunda creación (email duplicado): Status 400
- ✅ Mensaje de error menciona "email"

#### UT-004: Discount Percentage Calculation
- ✅ Status code: 200 OK
- ✅ Cálculo correcto: `round(((original_price - price) / original_price) * 100)`
- ✅ `original_price > price` para todos los productos

#### UT-010: Cart Get Total Items
- ✅ Status code: 200 OK
- ✅ `total_items` = suma de cantidades
- ✅ `total_price` = suma de subtotales

---

## 🛠️ Solución de Problemas

### Problema 1: Error de Conexión

**Síntoma:**
```
Error: connect ECONNREFUSED 127.0.0.1:8000
```

**Solución:**
```powershell
# Verificar que el backend esté corriendo
python manage.py runserver

# Verificar la URL en el environment
# Debe ser: http://localhost:8000
```

### Problema 2: Error 401 Unauthorized (UT-008, UT-009, UT-010)

**Síntoma:**
```json
{
  "detail": "Authentication credentials were not provided."
}
```

**Solución:**
1. Obtén un token válido (ver sección de Autenticación)
2. Actualiza la variable `access_token` en el environment
3. Verifica que el header `Authorization: Bearer {{access_token}}` esté presente

### Problema 3: Error 404 Not Found

**Síntoma:**
```json
{
  "detail": "Not found."
}
```

**Solución:**
1. Verifica que la URL base sea correcta: `http://localhost:8000`
2. Comprueba que las rutas de la API estén configuradas correctamente
3. Revisa `backend_alkosto/api/urls.py`

### Problema 4: UT-008/UT-009 - No se pueden crear productos

**Síntoma:**
```json
{
  "detail": "You do not have permission to perform this action."
}
```

**Solución:**
```powershell
# Crear usuario admin si no existe
cd backend_alkosto
python manage.py createsuperuser

# Obtener token de admin
# Luego hacer login desde Postman con esas credenciales
```

### Problema 5: UT-010 - Carrito vacío

**Síntoma:**
```json
{
  "items": [],
  "total_items": 0
}
```

**Solución:**
```powershell
# Agregar items al carrito primero
# Usar el endpoint POST /api/cart/items/
```

**Request de ejemplo:**
```http
POST http://localhost:8000/api/cart/items/
Authorization: Bearer {{access_token}}
Content-Type: application/json

{
  "product_id": 1,
  "quantity": 2
}
```

---

## 📈 Orden de Ejecución Recomendado

### Fase 1: Tests de CustomUser (Sin autenticación)
```
1. UT-001: CustomUser String Representation
2. UT-002: Email Unique Validation
3. UT-003: Required Fields Validation
```

### Fase 2: Tests de Product - Lectura (Sin autenticación)
```
4. UT-004: Discount Percentage Calculation
5. UT-005: Product No Original Price
6. UT-006: Product Is In Stock (True)
7. UT-007: Product Is In Stock (False)
```

### Fase 3: Tests de Product - Creación (Admin requerido)
```
8. Obtener token de admin
9. UT-008: Product SKU Unique Validation
10. UT-009: Product Price Positive Validation
```

### Fase 4: Tests de Cart (Usuario requerido)
```
11. Obtener token de usuario
12. Agregar items al carrito (setup)
13. UT-010: Cart Get Total Items Multiple
```

---

## 📊 Criterios de Éxito

Para que la suite de pruebas se considere exitosa:

- ✅ **10/10 pruebas** deben pasar (100%)
- ✅ Todas las validaciones de status code correctas
- ✅ Todas las aserciones de datos cumplen con el formato esperado
- ✅ No hay errores de servidor (500)
- ✅ No hay errores de autenticación en pruebas que requieren auth

---

## 🔄 Limpieza de Datos de Prueba

Después de ejecutar las pruebas, puedes limpiar los datos de prueba:

```powershell
# Opción 1: Resetear base de datos (desarrollo)
cd backend_alkosto
python manage.py flush --no-input

# Opción 2: Eliminar usuarios de prueba manualmente
python manage.py shell

from api.models import CustomUser
CustomUser.objects.filter(username__startswith='testuser_ut').delete()
CustomUser.objects.filter(username__startswith='user_unique_').delete()
```

---

## 📚 Recursos Adicionales

- **Documentación de Modelos**: `backend_alkosto/api/models.py`
- **Ejemplos de Respuestas**: `EJEMPLOS_RESPUESTAS_TESTS_UNITARIOS.md`
- **Guía de Integración**: `GUIA_INTEGRACION.md`
- **API Collection**: `Alkosto_API_Collection.postman_collection.json`

---

## 🎯 Checklist Pre-Ejecución

Antes de ejecutar las pruebas, verifica:

- [ ] Backend Django está corriendo en `http://localhost:8000`
- [ ] Base de datos tiene datos de ejemplo (productos, categorías, marcas)
- [ ] Colección importada en Postman
- [ ] Environment configurado y activado
- [ ] Variable `base_url` apunta a `http://localhost:8000`
- [ ] Token de admin disponible (para UT-008, UT-009)
- [ ] Token de usuario disponible (para UT-010)

---

## 📞 Soporte

Si encuentras problemas:

1. Revisa la sección **Solución de Problemas** arriba
2. Consulta `EJEMPLOS_RESPUESTAS_TESTS_UNITARIOS.md` para ver respuestas esperadas
3. Verifica logs del backend: `python manage.py runserver --verbosity 2`
4. Revisa la consola de Postman para logs detallados

---

**Última actualización**: 22 de Octubre de 2025  
**Versión**: 1.0.0  
**Autor**: Equipo Alkosto
