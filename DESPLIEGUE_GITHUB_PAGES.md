# 🚀 Guía de Despliegue en GitHub Pages

Este documento contiene las instrucciones paso a paso para desplegar el sitio SportHub en GitHub Pages.

## ¿Qué es GitHub Pages?

GitHub Pages es un servicio gratuito que permite alojar sitios web directamente desde un repositorio de GitHub. Es perfecto para proyectos educativos, portafolios y páginas estáticas.

## Requisitos Previos

- Cuenta en GitHub (github.com)
- Git instalado en tu computadora
- El código del proyecto listo

## Pasos para Desplegar

### PASO 1: Crear un Repositorio en GitHub

1. Accede a [github.com](https://github.com)
2. Inicia sesión en tu cuenta (o crea una si no tienes)
3. Haz clic en el **"+"** en la esquina superior derecha
4. Selecciona **"New repository"**
5. Completa la información:
   - **Repository name**: `trabajo-final-sporthub` (o el nombre que prefieras)
   - **Description**: "Tienda de artículos deportivos - SportHub"
   - **Public**: Asegúrate que esté seleccionado (importante para GitHub Pages)
   - **Initialize this repository with**: Deja deshabilitado
6. Haz clic en **"Create repository"**

### PASO 2: Preparar la Rama Main

GitHub Pages usa por defecto la rama `main` o `master`. Necesitas asegurarte de:

1. Tener tu código listo localmente
2. Asegurarte de que todos los archivos estén en la raíz del repositorio:
   ```
   index.html
   categorias.html
   productos.html
   contacto.html
   assets/
   README.md
   .gitignore
   ```

### PASO 3: Subir el Código a GitHub

#### Opción A: Usando Git desde Terminal

1. Abre una terminal en la carpeta del proyecto
2. Ejecuta los siguientes comandos:

```bash
# Inicializar repositorio local
git init

# Agregar todos los archivos
git add .

# Crear primer commit
git commit -m "Commit inicial: Proyecto SportHub"

# Agregar el repositorio remoto (reemplaza "usuario" y "repositorio")
git remote add origin https://github.com/usuario/trabajo-final-sporthub.git

# Cambiar rama a main si es necesario
git branch -M main

# Subir los cambios a GitHub
git push -u origin main
```

#### Opción B: Usando GitHub Desktop

1. Descarga GitHub Desktop desde [desktop.github.com](https://desktop.github.com)
2. Inicia sesión con tu cuenta de GitHub
3. Haz clic en **"File" → "Add Local Repository"**
4. Selecciona la carpeta del proyecto
5. Haz clic en **"Publish repository"**
6. Asegúrate que sea público

### PASO 4: Activar GitHub Pages

1. Ve a tu repositorio en GitHub
2. Haz clic en **"Settings"** (Configuración)
3. En el menú izquierdo, busca **"Pages"** (Páginas)
4. En la sección **"Build and deployment"**:
   - **Source**: Selecciona **"Deploy from a branch"**
   - **Branch**: Selecciona **"main"** (o la rama donde subiste el código)
   - **Folder**: Selecciona **"/ (root)"**
5. Haz clic en **"Save"**

### PASO 5: Esperar a que se Construya

1. GitHub compilará tu sitio automáticamente (puede tomar 1-2 minutos)
2. Verás un mensaje verde diciendo "Your site is ready to be published at..."
3. El sitio estará disponible en: `https://usuario.github.io/trabajo-final-sporthub`

## ✅ Verificar que Todo Funcione

1. Copia la URL que proporcionó GitHub Pages
2. Abre en un navegador: `https://usuario.github.io/trabajo-final-sporthub`
3. Verifica que:
   - La página de inicio se carga correctamente
   - La navegación funciona
   - Los estilos CSS se aplican
   - Las imágenes se muestran
   - El formulario funciona
   - Se muestre en móvil correctamente

## 📝 Actualizar el Proyecto

Cada vez que hagas cambios localmente:

```bash
# Agregar cambios
git add .

# Crear commit con descripción
git commit -m "Descripción de los cambios"

# Subir cambios
git push
```

GitHub Pages se actualizará automáticamente en unos minutos.

## 🔧 Solucionar Problemas

### El sitio no carga
- Verifica que el archivo principal se llame `index.html`
- Comprueba que las rutas de archivos sean relativas (`assets/css/styles.css`)
- Revisa la consola del navegador (F12) para errores

### Las imágenes no se ven
- Verifica las rutas de las imágenes en los HTML
- Las rutas deben ser relativas: `assets/img/productos/nombre.jpg`
- Comprueba que los archivos existan en el repositorio

### El sitio ve diferente en GitHub Pages
- Algunos navegadores cachean. Intenta Ctrl+Shift+R (reload fuerte)
- Verifica que los nombres de archivos sean exactos (mayúsculas/minúsculas)
- En Windows/Mac pueden ser diferentes a Linux

### GitHub Pages no se activa
- Verifica que el repositorio sea **público** (no privado)
- Asegúrate de estar en Settings → Pages
- El branch debe ser "main" o "master"

## 📌 Ejemplo de URL Final

Si tu usuario es `juanperez` y el repositorio es `trabajo-final-sporthub`:

Tu sitio estará en:
```
https://juanperez.github.io/trabajo-final-sporthub
```

## 🎓 Puntos Importantes para la Exposición

Cuando presentes el proyecto, menciona:

1. **Cómo realizaste el despliegue**: 
   - Creaste un repositorio en GitHub
   - Subiste los archivos usando Git
   - Activaste GitHub Pages en las configuraciones

2. **La URL pública donde funciona**:
   - Muestra que el sitio está activo y funcionando

3. **Las ventajas de usar GitHub Pages**:
   - Es gratis
   - Se actualiza automáticamente con cada push
   - No requiere servidor propio
   - Tiene soporte para dominios personalizados

## 📚 Recursos Adicionales

- [Documentación oficial GitHub Pages](https://docs.github.com/pages)
- [Git Handbook](https://guides.github.com/introduction/git-handbook/)
- [Tutorial Git en español](https://git-scm.com/book/es/v2)

## ⚠️ Recuerda

- Mantén el repositorio actualizado mientras desarrollas
- Usa commits descriptivos
- Documenta los cambios en el README
- Haz push antes de la presentación

---

¡Tu sitio SportHub estará disponible en línea para que todos lo vean! 🎉

