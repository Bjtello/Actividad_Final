# 📸 Instrucciones para Imágenes - SportHub

## Estructura de Carpetas para Imágenes

Las imágenes deben colocarse en las siguientes carpetas:

```
assets/img/
├── productos/       # Imágenes de los 8 productos
├── categorias/      # Imágenes de las 4 categorías
└── banners/         # Imágenes principales y banners
```

## Productos (8 imágenes)

### En: `assets/img/productos/`

1. **zapatillas-running.jpg** - Zapatillas de Running Premium
   - Tamaño recomendado: 400x300px
   - Formato: JPG o PNG
   
2. **playera-deportiva.jpg** - Playera Deportiva Transpirable
   - Tamaño recomendado: 400x300px
   
3. **mochila-backpack.jpg** - Mochila BackPack Pro
   - Tamaño recomendado: 400x300px
   
4. **pesas-ajustables.jpg** - Pesas Ajustables Dumbbells
   - Tamaño recomendado: 400x300px
   
5. **botella-termo.jpg** - Botella Térmica 750ml
   - Tamaño recomendado: 400x300px
   
6. **banda-resistencia.jpg** - Banda de Resistencia Set
   - Tamaño recomendado: 400x300px
   
7. **reloj-deportivo.jpg** - Reloj Deportivo Inteligente
   - Tamaño recomendado: 400x300px
   
8. **guantes-entrenamiento.jpg** - Guantes de Entrenamiento
   - Tamaño recomendado: 400x300px

## Categorías (4 imágenes)

### En: `assets/img/categorias/`

1. **calzado.jpg** - Categoría Calzado Deportivo
   - Tamaño recomendado: 600x400px
   
2. **ropa.jpg** - Categoría Ropa Deportiva
   - Tamaño recomendado: 600x400px
   
3. **accesorios.jpg** - Categoría Accesorios
   - Tamaño recomendado: 600x400px
   
4. **equipamiento.jpg** - Categoría Equipamiento
   - Tamaño recomendado: 600x400px

## Banners (Opcional)

### En: `assets/img/banners/`

- **banner-principal.jpg** - Banner para página de inicio
  - Tamaño recomendado: 1920x600px

## Alternativas para Obtener Imágenes

### Gratis con Licencia:
1. **Unsplash** (https://unsplash.com)
   - Búscar: "sports equipment", "athletic gear", "fitness"
   
2. **Pexels** (https://www.pexels.com)
   - Búscar: "sports", "running shoes", "gym equipment"
   
3. **Pixabay** (https://pixabay.com)
   - Búscar: "sports", "fitness products"

4. **Freepik** (https://www.freepik.com) - Parcialmente gratis
   - Ofrece vectores y fotos de artículos deportivos

### Stock Photography Pagos:
- Shutterstock
- Getty Images
- iStock

## Cómo Agregar las Imágenes

1. Descarga las imágenes desde las fuentes mencionadas
2. Optimiza el tamaño (usa CompressJPEG.com o Tinypng.com)
3. Guarda con el nombre exacto en la carpeta correspondiente:
   ```
   assets/img/productos/zapatillas-running.jpg
   assets/img/categorias/calzado.jpg
   etc...
   ```
4. Verifica que las rutas en los HTML coincidan

## Solución Temporal (Placeholder)

Mientras no tengas imágenes reales, el proyecto actualmente usa:
- URLs de placeholder que funcionan en línea
- Esto permite ver el sitio completamente funcional sin imágenes locales
- Cámbialas cuando tengas imágenes propias

**Nota**: Las imágenes placeholder pueden no cargar si no hay conexión a internet.

## Recomendaciones

- **Formato**: JPG para fotografías, PNG para gráficos con transparencia
- **Tamaño**: Mantén archivos bajo 500KB para mejor rendimiento
- **Resolución**: Mínimo 400x300px para productos, 600x400px para categorías
- **Optimización**: Usa herramientas como ImageOptim o TinyPNG

## Verificar Imágenes

Abre el navegador y verifica:
1. Las imágenes cargan correctamente
2. Se ven bien en móvil y desktop
3. Los tiempos de carga son aceptables

Si alguna imagen no carga:
- Verifica el nombre exacto del archivo
- Comprueba que esté en la carpeta correcta
- Abre la consola (F12) para ver errores
