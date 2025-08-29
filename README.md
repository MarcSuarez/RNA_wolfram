# Compuertas Lógicas con Perceptrones en Wolfram Language

Este proyecto implementa las compuertas lógicas básicas (AND, OR, XOR) utilizando perceptrones en Wolfram Language. Cada archivo demuestra cómo las redes neuronales simples pueden realizar operaciones lógicas fundamentales.

## 📁 Archivos del Proyecto

### 1. `Compuertas/AND.nb` - Compuerta Lógica AND

**Tema:** Implementación de la compuerta AND usando un perceptrón de una sola capa.

**Características:**
- **Pesos:** `{1, 1}`
- **Sesgo:** `-1.5`
- **Función de activación:** Función escalón (step function)
- **Arquitectura:** Perceptrón de una sola capa

**Cómo ejecutarlo:**
1. Abrir el archivo en Wolfram Mathematica o Wolfram Player
2. Ejecutar todas las celdas (Ctrl+A, Shift+Enter)
3. Los resultados se mostrarán automáticamente

**Resultados esperados:**
```
{{0,0} -> 0, {0,1} -> 0, {1,0} -> 0, {1,1} -> 1}
```

**Conclusiones:**
- ✅ La compuerta AND es **linealmente separable**
- ✅ Un perceptrón simple puede implementarla perfectamente
- ✅ Los pesos `{1, 1}` y sesgo `-1.5` crean la frontera de decisión correcta
- ✅ Error total: 0 (implementación perfecta)

---

### 2. `Compuertas/OR.nb` - Compuerta Lógica OR

**Tema:** Implementación de la compuerta OR usando un perceptrón de una sola capa.

**Características:**
- **Pesos:** `{1, 1}` (igual que AND)
- **Sesgo:** `-0.5` (diferente para OR)
- **Función de activación:** Función escalón (step function)
- **Arquitectura:** Perceptrón de una sola capa

**Cómo ejecutarlo:**
1. Abrir el archivo en Wolfram Mathematica o Wolfram Player
2. Ejecutar todas las celdas (Ctrl+A, Shift+Enter)
3. Los resultados se mostrarán automáticamente

**Resultados esperados:**
```
{{0,0} -> 0, {0,1} -> 1, {1,0} -> 1, {1,1} -> 1}
```

**Conclusiones:**
- ✅ La compuerta OR es **linealmente separable**
- ✅ Un perceptrón simple puede implementarla perfectamente
- ✅ El sesgo `-0.5` (vs `-1.5` en AND) permite que más combinaciones den salida 1
- ✅ Error total: 0 (implementación perfecta)

---

### 3. `Compuertas/XOR.nb` - Compuerta Lógica XOR

**Tema:** Implementación de la compuerta XOR usando perceptrones de múltiples capas.

**Características:**
- **Arquitectura:** Red de perceptrones de dos capas
- **Primera capa:** NAND y OR
- **Segunda capa:** AND de los resultados de la primera capa
- **Función de activación:** Función escalón (step function)

**Cómo ejecutarlo:**
1. Abrir el archivo en Wolfram Mathematica o Wolfram Player
2. Ejecutar todas las celdas (Ctrl+A, Shift+Enter)
3. Los resultados se mostrarán automáticamente

**Resultados esperados:**
```
{{0,0} -> 0, {0,1} -> 1, {1,0} -> 1, {1,1} -> 0}
```

**Conclusiones:**
- ⚠️ La compuerta XOR **NO es linealmente separable**
- ✅ Requiere múltiples perceptrones (red de dos capas)
- ✅ Demuestra la limitación de perceptrones de una sola capa
- ✅ Error total: 0 (implementación perfecta con múltiples capas)

---

## 🔬 Análisis Comparativo

| Compuerta | Linealmente Separable | Capas Requeridas | Error Total |
|-----------|----------------------|------------------|-------------|
| AND       | ✅ Sí                 | 1                | 0           |
| OR        | ✅ Sí                 | 1                | 0           |
| XOR       | ❌ No                 | 2+               | 0           |

## 🧠 Conceptos Clave Demostrados

1. **Perceptrón Simple:** Implementa funciones linealmente separables
2. **Función de Activación:** Función escalón para clasificación binaria
3. **Pesos y Sesgo:** Controlan la frontera de decisión
4. **Limitaciones:** XOR requiere múltiples capas
5. **Redes Neuronales:** Combinación de perceptrones para funciones complejas

## 🚀 Cómo Usar

1. **Requisitos:** Wolfram Mathematica o Wolfram Player
2. **Ejecución:** Abrir cualquier archivo `.nb` y ejecutar todas las celdas
3. **Experimentación:** Modificar pesos y sesgos para ver cambios en comportamiento
4. **Extensión:** Crear nuevas compuertas lógicas siguiendo el mismo patrón

## 📊 Resultados Generales

- **AND y OR:** Perfectamente implementables con perceptrones simples
- **XOR:** Demuestra la necesidad de redes neuronales multicapa
- **Código:** Estructura limpia y reutilizable
- **Documentación:** Comentarios claros en español

Este proyecto demuestra los fundamentos de las redes neuronales y sus aplicaciones en lógica digital, proporcionando una base sólida para entender conceptos más avanzados en machine learning.
