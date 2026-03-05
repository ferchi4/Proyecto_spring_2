# Análisis Avanzado de Datos de Clientes para Store 1

Este proyecto representa la segunda fase del análisis de datos de clientes de Store 1, en la que aplicamos técnicas avanzadas de programación en Python para extraer información significativa y atender las necesidades crecientes del negocio.

## Objetivo
Implementar funciones y estructuras de control avanzadas para procesar, analizar y filtrar los datos de clientes, permitiendo obtener insights valiosos sobre patrones de compra y comportamiento del consumidor.

## 🛠️ Tecnologías Utilizadas
- **Python:** Programación estructurada, funciones, bucles y manejo de listas anidadas.
- **Jupyter Notebook:** Entorno interactivo para desarrollo y documentación del análisis.

## Pasos Clave

### 1. **Automatización de Limpieza de Datos**
   - Creación de la función `clean_user` para estandarizar nombres (eliminación de espacios, reemplazo de guiones bajos, separación en nombre/apellido)
   - Conversión automática de edades a tipo entero
   - Transformación de categorías a minúsculas para uniformidad

### 2. **Estandarización de Categorías**
   - Implementación de bucles anidados para convertir todas las categorías favoritas a minúsculas
   - Creación de listas procesadas manteniendo la estructura original de datos

### 3. **Análisis de Ingresos Totales**
   - Cálculo de ingresos totales de la empresa mediante iteración sobre la lista de usuarios
   - Sumatoria de gastos por categoría para cada cliente

### 4. **Simulación de Programa de Lealtad**
   - Implementación de bucle `while` para simular compras adicionales hasta alcanzar un umbral de gasto
   - Uso de generación aleatoria de montos de compra (30-80 unidades)

### 5. **Filtrado Demográfico**
   - Identificación de clientes menores de 30 años
   - Combinación de filtros: edad menor a 30 y gasto total superior a 1000

### 6. **Análisis por Categorías Específicas**
   - Identificación de clientes que compraron en la categoría "clothes"
   - Extracción de información relevante (nombre completo y edad)

### 7. **Función Avanzada de Consulta**
   - Desarrollo de `get_client_by_cat`: función parametrizada para filtrar clientes por categoría
   - Retorno estructurado incluyendo ID, nombre completo, edad y gasto total

## Resultados Clave

- **Automatización exitosa** del proceso de limpieza de datos mediante funciones reutilizables
- **Identificación precisa** de clientes elegibles para programas de descuento
- **Segmentación efectiva** por edad y patrones de gasto
- **Implementación de consultas flexibles** que permiten análisis por categorías específicas

## Aplicaciones de Negocio

Los resultados obtenidos permiten a Store 1:
- Implementar programas de fidelización basados en umbrales de gasto
- Realizar marketing dirigido por categorías de productos
- Analizar el comportamiento de compra por segmentos demográficos
- Automatizar el procesamiento de nuevos datos de clientes

## Cómo Ejecutar
Clona este repositorio:
(https://github.com/ferchi4/Proyecto_spring_2)
