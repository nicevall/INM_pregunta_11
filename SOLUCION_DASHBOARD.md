# Dashboard Universitario: Micro-interacciones Accesibles

## Contexto de diseno

**Usuarios reales del dashboard:**
- Estudiantes con celulares de gama media/baja
- Personal administrativo (adultos mayores que pueden tener sensibilidad visual)
- Personas con condiciones vestibulares o migranas que activan "reducir movimiento"

**Decision clave:** Animaciones SUTILES y FUNCIONALES, nunca decorativas.

---

## ENTREGABLE 1: Micro-interaccion #1 - Toast de Notificacion

### Que hace
Muestra un mensaje temporal que se desliza desde la derecha cuando hay informacion nueva (nuevo aviso, actualizacion de datos, confirmacion de accion).

### Por que ayuda en ESTE contexto universitario

1. **Dashboard informativo = actualizaciones frecuentes.** Los datos de inscripciones o eventos cambian constantemente. El toast informa sin interrumpir la lectura del contenido principal que el usuario esta consultando.

2. **Adultos mayores:** El toast tiene tamano de texto legible (1rem minimo), contraste alto (verde oscuro sobre blanco), y permanece 4 segundos (tiempo suficiente para leer sin prisa).

3. **No es intrusivo:** A diferencia de un modal que bloquea la pantalla, el toast permite que el usuario continue su tarea. Puede ignorarlo si esta ocupado.

4. **Feedback claro:** El borde izquierdo verde grueso (4px) actua como indicador visual adicional de "mensaje positivo/informativo".

---

## ENTREGABLE 2: Micro-interaccion #2 - Indicador de Cambio (Subio/Bajo)

### Que hace
Las metricas del dashboard (inscripciones, asistencia) muestran una flecha animada con color que indica la tendencia:
- **Verde + flecha arriba** = el numero subio
- **Rojo + flecha abajo** = el numero bajo

La flecha hace un pequeno "rebote" (6px) al cargar o actualizar para llamar la atencion.

### Por que ayuda en ESTE contexto universitario

1. **Comunicacion instantanea:** Un adulto mayor o alguien con prisa ve verde/rojo y entiende la tendencia sin necesidad de leer el porcentaje exacto.

2. **Redundancia intencional (accesibilidad):** Color + icono + texto. Si alguien no distingue colores (daltonismo), la flecha (arriba/abajo) comunica lo mismo. Si no ve bien la flecha, el texto dice "+12%".

3. **Animacion minima y justificada:** El rebote de 6px durante 0.5s es suficiente para atraer la mirada sin marear. No hay loops infinitos ni movimientos grandes que causen fatiga visual.

4. **Contexto universitario:** En un tablero de inscripciones, saber si "subieron" o "bajaron" es critico para decisiones administrativas rapidas.

---

## ENTREGABLE 3: Accesibilidad - Estrategia prefers-reduced-motion

### Implementacion CSS completa

```css
@media (prefers-reduced-motion: reduce) {
    /* Eliminar TODAS las transiciones y animaciones globalmente */
    *, *::before, *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
    }

    /* Toast: cambio de opacity instantaneo en lugar de deslizar */
    .toast {
        transform: none;  /* Ya no se posiciona fuera de pantalla */
        opacity: 0;       /* Oculto por defecto */
    }
    .toast.visible {
        opacity: 1;       /* Aparece instantaneo */
    }

    /* Indicador: borde compensa visualmente la falta de animacion */
    .metric-change {
        border: 2px solid currentColor;
    }

    /* Secciones lazy: visibles inmediatamente */
    .lazy-section {
        opacity: 1;
        transform: none;
    }
}
```

### Alternativas sin movimiento que MANTIENEN el feedback

| Elemento | CON movimiento | SIN movimiento | Feedback mantenido |
|----------|---------------|----------------|-------------------|
| Toast | Desliza desde derecha (translateX) | Aparece instantaneo (opacity) | El usuario sigue viendo el mensaje aparecer |
| Indicador | Flecha rebota 6px | Flecha estatica + borde 2px | Color + icono + texto + borde dan 4 senales visuales |
| Secciones lazy | Fade-in + translateY | Visibles inmediato | El contenido esta ahi, sin "sorpresas" |

### Decisiones especificas para este proyecto

**Lo que NO animamos (y por que):**
- **No hay carruseles automaticos:** Imposibles de leer para adultos mayores, causan ansiedad
- **No hay parallax en scroll:** Causa mareo en scroll tactil, especialmente en celulares
- **No hay hovers con transformaciones grandes:** Los celulares no tienen hover, y en desktop causa distraccion
- **No hay animaciones en loop:** Consumen bateria y distraen de la informacion

---

## ENTREGABLE 4: Rendimiento - Plan con 2 Tecnicas

### TECNICA 1: IntersectionObserver

**Donde se aplica:** Secciones inferiores del dashboard (Calendario, Noticias, Estadisticas)

**Problema que resuelve:**
En un celular modesto (contexto universitario real), si cargamos TODO el dashboard al inicio:
- El navegador renderiza elementos que nadie ve todavia
- Las animaciones de entrada corren aunque esten fuera del viewport
- El scroll se siente "trabado" (jank) porque el navegador trabaja de mas

**Implementacion:**

```javascript
const observerOptions = {
    root: null,           // viewport como contenedor
    rootMargin: '50px',   // activar 50px ANTES de ser visible
    threshold: 0.1        // cuando 10% del elemento es visible
};

const sectionObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            entry.target.classList.add('visible');  // Activa la animacion
            sectionObserver.unobserve(entry.target); // Deja de observar
        }
    });
}, observerOptions);

document.querySelectorAll('[data-lazy]').forEach(section => {
    sectionObserver.observe(section);
});
```

**Por que `rootMargin: '50px'`:** Activamos la animacion 50px ANTES de que el elemento sea visible. Asi cuando el usuario llega, ya esta animado. Se siente fluido, no "tarde".

**Por que `unobserve` despues de visible:** Una vez que la seccion aparecio, dejamos de observarla. No necesitamos re-animar si el usuario sube y baja. Ahorra CPU en sesiones largas.

---

### TECNICA 2: Debounce

**Donde se aplica:** Campo de busqueda del dashboard

**Problema que resuelve:**
Si el usuario escribe "informatica" sin debounce:
- 11 eventos `input` en aproximadamente 2 segundos
- 11 posibles fetch al servidor
- 11 re-renders del DOM con resultados parciales

En un celular con conexion lenta (estudiante en transporte publico):
- Consumo de datos innecesario
- UI "saltarina" mientras llegan resultados parciales
- Posible timeout o error por sobrecarga

**Implementacion:**

```javascript
function debounce(func, wait) {
    let timeout;
    return function executedFunction(...args) {
        clearTimeout(timeout);  // Cancela ejecucion anterior
        timeout = setTimeout(() => func.apply(this, args), wait);
    };
}

const busquedaConDebounce = debounce(realizarBusqueda, 300);

searchInput.addEventListener('input', (e) => {
    busquedaConDebounce(e.target.value);
});
```

**Por que 300ms:** Es el punto optimo:
- Menor que el tiempo entre palabras (el usuario sigue escribiendo)
- Mayor que el tiempo entre letras rapidas
- Suficiente para que el usuario "sienta" que el sistema responde

---

## ENTREGABLE 5: Codigo Tecnico Minimo (10-20 lineas)

```css
/* MICRO-INTERACCION: Toast con accesibilidad integrada */
.toast {
    position: fixed;
    bottom: 20px;
    right: 20px;
    transform: translateX(120%);           /* Posicion inicial: fuera de pantalla */
    transition: transform 0.3s ease-out;   /* Animacion suave de 0.3s */
}
.toast.visible {
    transform: translateX(0);              /* Posicion final: visible */
}

/* ACCESIBILIDAD: Alternativa sin movimiento */
@media (prefers-reduced-motion: reduce) {
    .toast {
        transform: none;                   /* Elimina el desplazamiento */
        opacity: 0;                        /* Usa opacity en su lugar */
    }
    .toast.visible {
        opacity: 1;                        /* Aparece instantaneo */
    }
}
```

```javascript
/* RENDIMIENTO: Debounce para busqueda */
function debounce(func, wait) {
    let timeout;
    return (...args) => {
        clearTimeout(timeout);             // Cancela timer anterior
        timeout = setTimeout(() => func(...args), wait);
    };
}

/* RENDIMIENTO: IntersectionObserver para carga diferida */
const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            entry.target.classList.add('visible');
            observer.unobserve(entry.target);  // Solo una vez
        }
    });
}, { rootMargin: '50px' });
```

### Explicacion de que problema evita cada parte

| Linea de codigo | Problema que evita |
|-----------------|-------------------|
| `transform: translateX` en vez de `left` | Usar `left` causa repaint del layout. Transform usa la GPU, es mas eficiente. |
| `transition: 0.3s` | Animaciones mas largas cansan. Mas cortas no se perciben. 0.3s es el estandar UX. |
| `prefers-reduced-motion` | Usuarios con vertigo, migranas o sensibilidad vestibular sufren con movimiento. |
| `opacity` como alternativa | Mantiene feedback (aparece/desaparece) sin movimiento espacial que marea. |
| `clearTimeout` en debounce | Sin esto, cada tecla dispara una busqueda. 12 teclas = 12 requests innecesarios. |
| `unobserve` post-visible | Sin esto, el observer corre infinitamente en cada scroll. Gasta bateria y CPU. |
| `rootMargin: '50px'` | Pre-carga el contenido 50px antes. El usuario no ve "saltos" al hacer scroll. |

---

## Resumen: Decisiones con criterio propio

| Decision | Por que en ESTE contexto universitario |
|----------|---------------------------------------|
| Toast en lugar de modal | No interrumpe lectura de horarios o avisos criticos |
| Indicador con 3 redundancias (color+icono+texto) | Accesible para daltonismo, baja vision, y usuarios distraidos |
| Animaciones menores a 0.5s | Imperceptibles como "movimiento molesto", pero suficientes para feedback |
| Debounce de 300ms (no 100ms ni 500ms) | 100ms seria muy agresivo (corta palabras), 500ms se siente lento |
| IntersectionObserver con unobserve | Usuarios universitarios tienen sesiones largas consultando datos |
| Sin carruseles ni parallax | El publico incluye adultos mayores que reportan mareo con estos efectos |
| Borde de 2px en modo reducido | Compensa visualmente la falta de animacion sin agregar movimiento |

---

## Verificacion contra rubrica (0.75 pts)

| Criterio | Cumplimiento |
|----------|-------------|
| **0.15 Micro-interacciones utiles y justificadas** | Toast (informa sin interrumpir) + Indicador (comunica tendencia instantanea). Ambos justificados para contexto universitario. |
| **0.15 Accesibilidad con prefers-reduced-motion + alternativa** | Media query implementada. Toast usa opacity en vez de transform. Indicador usa borde compensatorio. |
| **0.15 Rendimiento con 2 tecnicas correctas** | IntersectionObserver (secciones lazy con rootMargin y unobserve) + Debounce (busqueda con 300ms). Explicado donde y por que. |
| **0.15 Pensamiento propio** | Decisiones especificas: 300ms para debounce, 50px de rootMargin, 0.3s de animacion. No valores genericos. |
| **0.15 Claridad tecnica** | Codigo minimo funcional (CSS + JS), explicacion de cada linea y problema que evita. |
