# 🌟 Sistema de Partículas Interactivo

Un proyecto educativo para aprender JavaScript, npm, bundling y desarrollo web moderno a través de la creación de un sistema de partículas visual e interactivo.

## 📚 ¿Qué vas a aprender?

Este proyecto te enseñará conceptos fundamentales del desarrollo web:
- **JavaScript moderno** (ES6 modules, clases, canvas API)
- **npm** (Node Package Manager) para gestión de dependencias
- **Bundling** con Vite para optimizar código
- **Git** para control de versiones
- **Estructura de proyectos** web modernos
- **Conceptos del navegador** (DOM, eventos, renderizado)

## 🎯 ¿Qué hace el proyecto?

Es un sistema de partículas que:
- Muestra 150 partículas de colores que se mueven por la pantalla
- Las partículas son atraídas hacia tu cursor del mouse
- Líneas conectan partículas cercanas creando efectos visuales
- Los colores cambian constantemente creando un arcoíris dinámico

## 🚀 Cómo empezar desde cero

### Paso 1: Clonar el repositorio

```bash
git clone https://github.com/vicluber/playing_with_npm_and_javascript.git
```

**¿Qué hace este comando?**
- `git clone`: Descarga una copia completa del proyecto desde GitHub a tu computadora
- Crea una carpeta local con todos los archivos del proyecto
- Mantiene la conexión con el repositorio remoto para futuras actualizaciones

### Paso 2: Entrar al directorio del proyecto

```bash
cd playing_with_npm_and_javascript
```

**¿Qué hace este comando?**
- `cd` significa "change directory" (cambiar directorio)
- Te mueve dentro de la carpeta del proyecto que acabas de descargar
- Ahora todos los comandos siguientes se ejecutarán dentro de esta carpeta

### Paso 3: Instalar dependencias

```bash
npm install
```

**¿Qué hace este comando?**
- `npm install`: Lee el archivo `package.json` y descarga todas las dependencias necesarias
- Crea una carpeta `node_modules` con las librerías necesarias (en este caso, Vite)
- Es como "preparar el entorno" antes de poder ejecutar el proyecto
- **¿Por qué es necesario?** Nuestro proyecto usa herramientas externas (Vite para bundling) que necesitan ser descargadas

### Paso 4: Ejecutar el proyecto en modo desarrollo

```bash
npm run dev
```

**¿Qué hace este comando?**
- Ejecuta el script "dev" definido en `package.json`
- Inicia el servidor de desarrollo de Vite
- **Servidor de desarrollo**: Un programa que sirve tu código y lo actualiza automáticamente cuando haces cambios
- Te da una URL (ejemplo: `http://localhost:5174/`) donde puedes ver tu proyecto funcionando
- **Hot reload**: Cada vez que guardes un archivo, la página se actualiza automáticamente

### Paso 5: Ver el proyecto

1. Abre tu navegador web
2. Ve a la dirección que te muestra la terminal (algo como `http://localhost:5174/`)
3. ¡Mueve tu mouse y disfruta las partículas!

### Comandos adicionales útiles

```bash
# Construir para producción (crear archivos optimizados)
npm run build

# Ver la versión de producción
npm run preview
```

## 🏗️ Estructura del proyecto

```
playing_with_npm_and_javascript/
├── src/                    # Código fuente principal
│   ├── index.js           # Archivo principal que inicia todo
│   ├── ParticleSystem.js  # Maneja el conjunto de partículas
│   └── Particle.js       # Define cómo se comporta cada partícula
├── index.html            # Página web principal
├── style.css            # Estilos visuales
├── package.json         # Configuración del proyecto y dependencias
└── README.md           # Este archivo de documentación
```

### 📄 Descripción de cada archivo

#### `package.json`
**¿Qué es?** El "documento de identidad" de tu proyecto npm.

**¿Qué contiene?**
- **Nombre y versión** del proyecto
- **Scripts**: Comandos personalizados que puedes ejecutar con `npm run`
- **Dependencias**: Lista de librerías externas que usa el proyecto
- **Tipo de módulos**: Configuración para usar ES6 modules modernos

```json
{
  "name": "practica",
  "scripts": {
    "dev": "vite",        // Comando para desarrollo
    "build": "vite build", // Comando para producción
    "preview": "vite preview" // Comando para previsualizar
  },
  "type": "module",       // Usa módulos ES6 modernos
  "devDependencies": {
    "vite": "^7.1.11"     // Herramienta de bundling
  }
}
```

#### `index.html`
**¿Qué es?** La página web principal que ve el usuario.

**Características importantes:**
- Define la estructura básica de la página
- Incluye el elemento `<canvas>` donde se dibujan las partículas
- Carga los estilos CSS
- Importa el JavaScript principal como módulo

```html
<canvas id="canvas"></canvas>
<script type="module" src="/src/index.js"></script>
```

#### `style.css`
**¿Qué es?** Define cómo se ve la página.

**¿Qué hace?**
- **Reset**: Elimina márgenes y padding por defecto del navegador
- **Fondo**: Gradiente oscuro para que las partículas se vean mejor
- **Canvas**: Configuración para que ocupe toda la pantalla
- **Cursor**: Cambia el cursor a una cruz cuando está sobre el canvas

#### `src/index.js` - Archivo principal
**¿Qué es?** El punto de entrada de la aplicación.

**¿Qué hace?**
```javascript
import ParticleSystem from './ParticleSystem.js'; // Importa el sistema de partículas

// Configuración inicial
const canvas = document.getElementById('canvas');  // Obtiene el canvas del HTML
const ctx = canvas.getContext('2d');              // Obtiene el contexto para dibujar

// Ajusta el canvas al tamaño de la ventana
canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

// Crea el sistema de partículas
const particleSystem = new ParticleSystem(canvas, ctx);

// Bucle de animación
function animate() {
    ctx.clearRect(0, 0, canvas.width, canvas.height); // Borra el frame anterior
    particleSystem.update();                          // Actualiza posiciones
    particleSystem.draw();                           // Dibuja nuevo frame
    requestAnimationFrame(animate);                  // Programa el siguiente frame
}
```

#### `src/ParticleSystem.js` - Gestor del sistema
**¿Qué es?** La clase que maneja todas las partículas juntas.

**Responsabilidades:**
- **Crear partículas**: Inicializa 150 partículas en posiciones aleatorias
- **Gestionar eventos**: Escucha el movimiento del mouse
- **Actualizar**: Llama al método update de cada partícula
- **Dibujar**: Renderiza partículas y conexiones
- **Conexiones**: Dibuja líneas entre partículas cercanas

```javascript
// Detección de mouse
this.canvas.addEventListener('mousemove', (e) => {
    this.mouseX = e.clientX;  // Posición X del mouse
    this.mouseY = e.clientY;  // Posición Y del mouse
});

// Dibujar conexiones entre partículas cercanas
if (distance < 80) {
    // Dibuja línea entre partículas cercanas
}
```

#### `src/Particle.js` - Partícula individual
**¿Qué es?** La clase que define el comportamiento de cada partícula.

**Propiedades de cada partícula:**
- **Posición**: x, y (dónde está)
- **Velocidad**: vx, vy (qué tan rápido y hacia dónde se mueve)
- **Tamaño**: radius (qué tan grande es)
- **Color**: hue (color que cambia con el tiempo)
- **Opacidad**: transparency level

**Comportamientos:**
```javascript
// Atracción al mouse
if (distance < 100) {
    const force = (100 - distance) / 100;        // Fuerza basada en distancia
    this.vx += (dx / distance) * force * 0.1;    // Acelera hacia el mouse
}

// Física básica
this.x += this.vx;    // Mueve la partícula
this.vx *= 0.99;     // Fricción (desacelera gradualmente)

// Rebote en bordes
if (this.x < 0 || this.x > this.canvas.width) this.vx *= -1;
```

## 🧠 Conceptos fundamentales explicados

### ¿Qué es JavaScript?
JavaScript es el lenguaje de programación que hace que las páginas web sean **interactivas**. En nuestro proyecto:
- **Detecta** cuando mueves el mouse
- **Calcula** las nuevas posiciones de las partículas
- **Dibuja** todo en el canvas
- **Anima** creando 60 frames por segundo

### ¿Qué es npm?
npm (Node Package Manager) es como una "tienda de aplicaciones" para desarrolladores:
- **Instala librerías**: Como Vite en nuestro proyecto
- **Gestiona versiones**: Se asegura de que uses versiones compatibles
- **Scripts**: Te permite crear comandos personalizados (`npm run dev`)
- **Dependencias**: Mantiene registro de qué librerías necesita tu proyecto

### ¿Qué es un bundler (Vite)?
Un bundler es una herramienta que **optimiza** tu código para producción:

**En desarrollo:**
- **Hot reload**: Actualiza la página automáticamente cuando cambias código
- **Servidor local**: Crea un servidor web en tu computadora
- **Módulos**: Permite usar `import`/`export` entre archivos

**En producción:**
- **Minificación**: Hace el código más pequeño eliminando espacios y comentarios
- **Bundling**: Combina múltiples archivos en uno solo
- **Optimización**: Hace que tu sitio cargue más rápido

### ¿Qué es Git?
Git es un sistema de **control de versiones**:
- **Historial**: Guarda cada cambio que haces al código
- **Colaboración**: Permite que múltiples personas trabajen en el mismo proyecto
- **Respaldo**: Tu código está seguro en GitHub
- **Ramas**: Puedes experimentar sin romper el código principal

### ¿Qué hace el navegador?
Cuando abres `http://localhost:5174/` el navegador:

1. **Descarga** el HTML, CSS y JavaScript
2. **Parsea** el HTML y crea el DOM (Document Object Model)
3. **Aplica** los estilos CSS
4. **Ejecuta** el JavaScript
5. **Renderiza** todo en la pantalla
6. **Gestiona eventos** como movimiento del mouse
7. **Actualiza** la pantalla 60 veces por segundo para la animación

### Canvas API
El elemento `<canvas>` es como un "lienzo digital":
- **2D Context**: Herramientas para dibujar (círculos, líneas, colores)
- **Píxeles**: Controla cada punto de la pantalla
- **Animación**: Borra y redibuja para crear movimiento
- **Eventos**: Detecta clics y movimiento del mouse

## 🎨 Personalización

### Cambiar número de partículas
En `src/ParticleSystem.js`, línea 15:
```javascript
const particleCount = 150; // Cambia este número
```

### Cambiar colores
En `src/Particle.js`, línea 47:
```javascript
ctx.fillStyle = `hsl(${this.hue}, 70%, 60%)`; // Ajusta saturación y brillo
```

### Cambiar velocidad
En `src/Particle.js`, líneas 7-8:
```javascript
this.vx = (Math.random() - 0.5) * 4; // Aumenta el 2 por un número mayor
this.vy = (Math.random() - 0.5) * 4;
```

### Cambiar área de atracción del mouse
En `src/Particle.js`, línea 18:
```javascript
if (distance < 150) { // Aumenta 100 para mayor área de influencia
```

## 🐛 Solución de problemas comunes

### Error: "command not found: npm"
**Problema**: No tienes Node.js instalado.
**Solución**: Descarga e instala Node.js desde [nodejs.org](https://nodejs.org/)

### Error: "Port 5173 is in use"
**Problema**: Ya hay algo ejecutándose en ese puerto.
**Solución**: Vite automáticamente usa otro puerto (como 5174). Usa la URL que te muestra.

### La página se ve en blanco
**Problema**: Error en el JavaScript.
**Solución**: 
1. Abre las herramientas de desarrollador (F12)
2. Ve a la pestaña "Console"
3. Busca mensajes de error en rojo

### Las partículas no aparecen
**Problema**: Error en el canvas o JavaScript.
**Solución**: Verifica que:
1. El navegador soporte canvas (navegadores modernos sí)
2. No hay errores en la consola
3. Los archivos están en las rutas correctas

## 🔄 Ciclo de desarrollo típico

1. **Hacer cambios** en el código
2. **Guardar** el archivo (Ctrl+S)
3. **Ver cambios** automáticamente en el navegador
4. **Iterar** hasta estar satisfecho
5. **Commit** cambios con git
6. **Push** al repositorio remoto

## 📈 Próximos pasos para aprender más

### Conceptos avanzados a explorar:
- **TypeScript**: JavaScript con tipos para proyectos más grandes
- **Frameworks**: React, Vue, o Angular para aplicaciones complejas
- **Testing**: Escribir pruebas automáticas para tu código
- **APIs**: Conectar con servicios externos para obtener datos
- **Performance**: Optimizar para que funcione bien en dispositivos lentos

### Proyectos relacionados que podrías hacer:
- **Juego de Snake** usando canvas
- **Visualizador de música** que reaccione al audio
- **Simulador de física** con gravedad y colisiones
- **Dashboard de datos** consumiendo APIs reales

## 🤝 Contribuir

¿Encontraste un bug o tienes una idea para mejorar el proyecto?
1. Haz un fork del repositorio
2. Crea una rama para tu feature: `git checkout -b mi-nueva-feature`
3. Commit tus cambios: `git commit -m 'Agrega nueva feature'`
4. Push a la rama: `git push origin mi-nueva-feature`
5. Abre un Pull Request

## 📚 Recursos adicionales

- [MDN Web Docs](https://developer.mozilla.org/) - Documentación web definitiva
- [JavaScript.info](https://javascript.info/) - Tutorial completo de JavaScript
- [Vite Docs](https://vitejs.dev/) - Documentación oficial de Vite
- [Git Tutorial](https://learngitbranching.js.org/) - Aprende Git visualmente
- [npm Docs](https://docs.npmjs.com/) - Documentación de npm

## 📄 Licencia

Este proyecto es de código abierto y está disponible bajo la licencia MIT.

---

¡Diviértete aprendiendo y experimentando con el código! 🚀