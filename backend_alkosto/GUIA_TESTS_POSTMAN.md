# 🧪 Guía Rápida - Tests Postman API Alkosto

## 🚀 Instrucciones Rápidas

### 1. Preparar Servidor
```bash
cd backend_alkosto
python manage.py runserver
```

### 2. Importar en Postman
1. **Import** → `Alkosto_Testing_Suite_Collection.postman_collection.json`
2. **Import** → `Alkosto_Testing_Environment.postman_environment.json` 
3. **Activar environment:** Seleccionar "Alkosto Testing Environment"

### 3. Ejecutar Tests
- **Método 1:** Seleccionar colección completa → **Run**
- **Método 2:** Ejecutar por RF individual
- **Método 3:** Test individual → **Send**

## 📋 Tests Incluidos

### ✅ RF-01: Gestión de Usuarios
- RF-01.1 - Registro de Usuario Válido
- RF-01.2 - Login de Usuario  

### ✅ RF-02: Gestión de Productos
- RF-02.1 - Listar Todos los Productos

## 🎯 Validaciones Automáticas

- ✅ **Status codes** correctos (200, 201, etc.)
- ✅ **Estructura** de respuestas JSON válidas
- ✅ **Tokens JWT** automáticos para autenticación
- ✅ **Variables dinámicas** (timestamps, IDs únicos)

## 🔧 Troubleshooting

**Servidor no responde:** Verificar `python manage.py runserver`
**Tests de carrito fallan:** Ejecutar primero RF-01 para generar tokens
**Variables no se actualizan:** Verificar environment activo

---
🎉 **¡Listo!** Ejecuta y valida los RF automáticamente
