# Gary Ortuño - Portfolio Personal

Un portafolio web moderno, interactivo y responsive construido con HTML5, CSS3 y JavaScript vanilla.

## Características

- **Diseño Moderno**: Paleta de colores esmeralda/teal con acentos dorados
- **Totalmente Responsive**: Adaptado para móviles, tablets y escritorio
- **Animaciones Interactivas**: 
  - Cursor personalizado
  - Efectos de scroll reveal
  - Barras de habilidades animadas
  - Typing effect
  - Partículas flotantes
  - Efecto tilt en tarjetas
- **Secciones Completas**:
  - Hero con estadísticas
  - Sobre mí
  - Servicios
  - Metodología de trabajo
  - Habilidades (con tabs)
  - Proyectos (con filtros)
  - Investigación
  - Contacto (con formulario)

## Estructura del Proyecto

```
├── index.html          # Página principal
├── css/
│   └── styles.css      # Estilos completos
├── js/
│   └── main.js         # JavaScript interactivo
├── assets/
│   ├── profile.png     # Foto de perfil (hero)
│   ├── about.jpg       # Foto sección about
│   └── [imágenes de proyectos]
└── README.md
```

## Instalación

1. Clona este repositorio:
```bash
git clone https://github.com/garutech-web/garutech-web.github.io.git
```

2. Abre `index.html` en tu navegador o usa un servidor local:
```bash
# Con Python
python -m http.server 8000

# Con Node.js (npx)
npx serve
```

3. Visita `http://localhost:8000`

## Despliegue en GitHub Pages

1. Sube todos los archivos a tu repositorio `username.github.io`
2. Ve a Settings > Pages
3. Selecciona la rama `main` y carpeta `/root`
4. Tu sitio estará disponible en `https://username.github.io`

## Personalización

### Colores
Edita las variables CSS en `css/styles.css`:

```css
:root {
    --primary-color: #0d9488;    /* Teal */
    --secondary-color: #f59e0b;   /* Amber/Gold */
    --dark-color: #0f172a;        /* Dark blue */
}
```

### Contenido
- Modifica `index.html` para cambiar textos, enlaces y estructura
- Actualiza los proyectos en la sección correspondiente
- Cambia las tecnologías y porcentajes de habilidades

## Responsive

El diseño está optimizado para:
- Móviles (< 576px)
- Tablets (576px - 968px)
- Escritorio (> 968px)

## Tecnologías Utilizadas

- HTML5
- CSS3 (Flexbox, Grid, Variables CSS, Animaciones)
- JavaScript ES6+
- Font Awesome 6
- Google Fonts (Poppins)
- Devicon (iconos de tecnologías)

## Licencia

Este proyecto está bajo la Licencia MIT. Siéntete libre de usarlo y modificarlo.

## Autor

**Gary Ortuño**
- GitHub: [@garutech-web](https://github.com/garutech-web)
- Arquitecto de Soluciones & Especialista en IA

---

Si te gustó este proyecto, no olvides darle una estrella!
