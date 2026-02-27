# 🎤 Guía para la Exposición - SportHub

## Duración: 8-10 minutos
*Ambos integrantes deben participar activamente*

---

## 📋 Esquema de la Presentación

### 1. INTRODUCCIÓN (1 minuto)

**Qué decir:**
- "Somos [Nombre 1] y [Nombre 2]"
- "Presentamos SportHub: una tienda de artículos deportivos"
- "Fue desarrollada con HTML5, CSS y JavaScript vanilla"

**Lo que muestras:**
- La página de inicio del sitio en vivo
- El diseño responsive en diferentes tamaños

---

### 2. ESTRUCTURA HTML5 SEMÁNTICO (2 minutos)

**Integrante:** [Nombre 1 - Encargado de HTML/CSS]

**Qué explicar:**
- Uso de etiquetas semánticas: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`
- Por qué es importante la semántica:
  - Mejor accesibilidad
  - Mejor SEO
  - Código más legible
  - Mejor estructura lógica

**Cómo mostrarlo:**
- Abre el código HTML en VS Code
- Señala las etiquetas semánticas principales
- Muestra cómo está organizado en cada página
- Explica la diferencia con usar solo `<div>`

**Código de ejemplo a mostrar:**
```html
<header>
  <div class="header-container">
    <div class="logo">...</div>
    <nav class="navbar">...</nav>
  </div>
</header>

<main class="main-content">
  <section>...</section>
  <section>...</section>
</main>

<footer>...</footer>
```

---

### 3. DISEÑO RESPONSIVE (2.5 minutos)

**Integrante:** [Nombre 1 - Continuación]

**Qué explicar:**
- El sitio se adapta a 3 tipos de dispositivos:
  - Móviles (480px y menores)
  - Tablets (481px - 768px)
  - Desktops (769px+)

**Cómo mostrarlo:**
1. Abre el sitio en el navegador
2. Abre las DevTools (F12)
3. Activa el "Device Toolbar" (Ctrl+Shift+M)
4. Cambia entre diferentes tamaños:
   - iPhone SE (375px)
   - iPad (768px)
   - Desktop (1920px)
5. Muestra cómo:
   - El menú cambia
   - Las columnas se adaptan
   - Los productos se reorganizan
   - No hay desbordamiento horizontal

**Media Queries principales:**
```css
@media (max-width: 768px) {
  /* Cambios para tablets */
}

@media (max-width: 480px) {
  /* Cambios para móviles */
}
```

**Lo importante:**
- Menciona CSS Grid y Flexbox
- Habla sobre "mobile-first approach"
- Destaca que NO se desborda en ningún dispositivo

---

### 4. VALIDACIÓN DEL FORMULARIO (2.5 minutos)

**Integrante:** [Nombre 2 - Encargado de JavaScript]

**Qué explicar:**
- El formulario valida 5 campos
- Las validaciones incluyen:

| Campo | Validación |
|-------|-----------|
| Nombre | Mínimo 3 caracteres |
| Ciudad | No vacío |
| Email | Formato válido |
| Asunto | Debe seleccionar |
| Descripción | Mínimo 10 caracteres |

**Cómo mostrarlo:**
1. Ve a la página de contacto
2. Intenta enviar sin completar:
   - Muestra los errores en rojo
   - Explica cada validación
3. Completa con datos inválidos:
   - Email sin @
   - Nombre con 2 caracteres
   - Descripción muy corta
4. Muestra los mensajes de error específicos
5. Finalmente, completa correctamente y envía:
   - Muestra el mensaje de éxito

**Código importante a mostrar:**
```javascript
function validarEmail(email) {
    const regexEmail = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return regexEmail.test(email);
}

// Validar nombre
if (nombre.length < 3) {
    errores.nombre = 'Mínimo 3 caracteres';
}
```

**Lo importante:**
- Explica que es validación del lado del cliente
- Muestra cómo los mensajes de error son dinámicos
- Menciona que se limpia al escribir
- Habla sobre la experiencia del usuario

---

### 5. CARRITO DE COMPRAS (1 minuto)

**Integrante:** [Nombre 2 - Continuación]

**Qué explicar:**
- El sitio tiene un carrito simulado
- Usa localStorage para guardar datos
- Los cambios persisten entre sesiones

**Cómo mostrarlo:**
1. Ve a la página de productos
2. Agrega algunos productos al carrito
3. Abre DevTools (F12)
4. Ve a Application → localStorage
5. Muestra cómo se guarda:
```json
{
  "carrito": [
    {
      "nombre": "Zapatillas de Running",
      "precio": 129.99,
      "cantidad": 1
    }
  ]
}
```

**Lo importante:**
- Espera el mensaje de éxito con la notificación
- Explica qué es localStorage
- Cierra y reabre el navegador para demostrar persistencia

---

### 6. DESPLIEGUE EN GITHUB PAGES (1-1.5 minutos)

**Integrante:** [Ambos]

**Qué explicar:**
- El sitio está publicado en GitHub Pages
- Es gratis y se actualiza automáticamente
- Solo requiere hacer push a GitHub

**Cómo mostrarlo:**
1. Abre el repositorio en GitHub
2. Muestra los archivos ordenados
3. Ve a Settings → Pages
4. Muestra la URL en vivo
5. Abre el sitio en la URL pública

**Lo importante:**
- Destaca que está completamente funcional en línea
- Exlica brevemente qué es GitHub Pages
- Menciona que se actualiza con cada push
- Muestra que el código es público y auditable

---

### 7. ASPECTOS TÉCNICOS DESTACABLES (1 minuto)

**Qué mencionar:**

✅ **HTML5:**
- 4 páginas conectadas
- Estructura semántica en todas
- Código indentado

✅ **CSS:**
- Responsive design con media queries
- Uso de CSS Grid y Flexbox
- Variables CSS para colores
- Transiciones y animaciones suaves

✅ **JavaScript:**
- Validación completa del formulario
- Manipulación del DOM sin librerías
- localStorage para persistencia
- Código comentado

✅ **Organización:**
- Carpetas bien estructuradas
- Nombres descriptivos
- Código mantenible

---

### 8. MAYOR DESAFÍO DEL PROYECTO (30 segundos)

**Ejemplos de respuestas:**
- "El mayor desafío fue hacer que el sitio se vea bien en todos los dispositivos"
- "La validación del formulario fue compleja porque tenía que validar múltiples campos"
- "Organizar el código para que fuera mantenible y escalable"
- "Asegurarnos de que los estilos CSS no se solaparan"

**Sé honesto:** El evaluador aprecia la sinceridad

---

## 🎯 TIPS PARA UNA BUENA PRESENTACIÓN

### Antes de la Presentación
- [ ] Practica al menos 2 veces
- [ ] Sincroniza los tiempos con tu compañero
- [ ] Prueba que el internet funcione
- [ ] Verifica que GitHub Pages esté activo
- [ ] Ten el código abierto en VS Code
- [ ] Ten DevTools listo
- [ ] Practica con la pantalla compartida si es virtual

### Durante la Presentación
- ✅ Habla claro y despacio
- ✅ Mantén contacto visual
- ✅ Sé entusiasta con tu proyecto
- ✅ Deja que el otro hable sin interrumpir
- ✅ Señala con el cursor cuando muestres código
- ✅ Responde con confianza a preguntas
- ✅ Admite si no sabes algo ("Es una buena pregunta, podríamos investigarlo")
- ✅ Da ejemplos concretos

### Qué Evitar
- ❌ Leer directamente de un papel
- ❌ Hablar demasiado rápido
- ❌ Omitir parte del análisis
- ❌ Culpar al compañero si algo no funciona
- ❌ Entrar en debates sobre tecnología
- ❌ Asumir que todos saben qué es HTML5

---

## 📊 LISTA DE VERIFICACIÓN (Antes de Presentar)

### Funcionalidad
- [ ] Todas las páginas cargan correctamente
- [ ] La navegación funciona en todas las páginas
- [ ] El formulario valida correctamente
- [ ] El carrito guarda elementos
- [ ] Las imágenes se muestran
- [ ] El sitio es responsive

### Presentación
- [ ] El repositorio es público en GitHub
- [ ] GitHub Pages está activado y funciona
- [ ] La URL en vivo es accesible
- [ ] El README está completo
- [ ] Ambos integrantes entienden todo el código
- [ ] Ambos integrantes tienen algo que presentar

---

## 🎬 ESTRUCTURA RECOMENDADA (10 minutos)

```
0:00 - Introducción (1:00)
1:00 - HTML Semántico (2:00)
3:00 - Responsive Design (2:30)
5:30 - Validación Formulario (2:30)
8:00 - Despliegue GitHub (1:00)
9:00 - Cierre y Preguntas (1:00)
```

---

## 💡 PREGUNTAS POSIBLES DEL EVALUADOR

**P: ¿Por qué usaste HTML semántico?**  
R: Proporciona mejor accesibilidad, SEO, y hace el código más legible.

**P: ¿Por qué no usaste Bootstrap o tailwind CSS?**  
R: El proyecto requería CSS puro para demostrar conocimiento de las bases.

**P: ¿Cómo manejaste el responsive design?**  
R: Con media queries para 3 breakpoints principales (480px, 768px, 1200px).

**P: ¿Por qué localStorage en lugar de una base de datos?**  
R: Es una simulación. En producción usaríamos un servidor real.

**P: ¿Qué aprenderías diferente si lo hicieras de nuevo?**  
R: Quizás usar un preprocesador CSS como Sass...

---

## 🏆 CONSEJOS FINALES

1. **Confía en tu trabajo** - Hicieron un proyecto sólido
2. **Comunica claramente** - La presentación es tan importante como el código
3. **Respeta el tiempo** - 10 minutos van rápido
4. **Se profesional** - Visten bien, hablan con respeto
5. **Disfruta** - Es momento de mostrar lo que aprendieron

---

**¡Mucho éxito en la presentación! 🚀**

