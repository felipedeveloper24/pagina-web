# Página Web Profesional - Felipe Opazo

Una página web moderna y profesional desarrollada con Astro para promocionar servicios de informática, desarrollo de software, MVP y automatizaciones.

## 🚀 Características

- **Diseño Moderno**: Interfaz limpia y profesional con gradientes y animaciones suaves
- **Totalmente Responsivo**: Optimizado para dispositivos móviles, tablets y desktop
- **SEO Optimizado**: Meta tags y estructura semántica para mejor posicionamiento
- **Formulario de Contacto**: Formulario funcional para capturar leads
- **Páginas Incluidas**:
  - Inicio con hero section y servicios destacados
  - Servicios detallados con precios
  - Sobre mí con experiencia y habilidades
  - Contacto con formulario y información

## 🛠️ Tecnologías Utilizadas

- **Astro**: Framework web moderno y rápido
- **Tailwind CSS**: Framework de CSS para diseño responsivo
- **TypeScript**: Tipado estático para mejor desarrollo
- **HTML5 Semántico**: Estructura accesible y SEO-friendly

## 📁 Estructura del Proyecto

```
/
├── public/
│   └── favicon.svg
├── src/
│   ├── layouts/
│   │   └── Layout.astro          # Layout principal con header y footer
│   ├── pages/
│   │   ├── index.astro           # Página de inicio
│   │   ├── servicios.astro       # Página de servicios
│   │   ├── sobre-mi.astro        # Página sobre mí
│   │   └── contacto.astro        # Página de contacto
│   └── styles/
│       └── global.css            # Estilos globales con Tailwind
├── astro.config.mjs
└── package.json
```

## 🚀 Comandos Disponibles

| Comando                | Acción                                           |
| :--------------------- | :----------------------------------------------- |
| `npm install`          | Instala las dependencias                         |
| `npm run dev`          | Inicia el servidor de desarrollo en `localhost:4321` |
| `npm run build`        | Construye el sitio para producción en `./dist/`  |
| `npm run preview`      | Previsualiza la build localmente                 |
| `npm run astro ...`    | Ejecuta comandos CLI como `astro add`, `astro check` |

## 🎨 Personalización

### Colores
Los colores principales se pueden personalizar en las clases de Tailwind:
- **Azul principal**: `blue-600`
- **Púrpura**: `purple-700`
- **Amarillo**: `yellow-400`
- **Verde**: `green-600`

### Contenido
- Edita los archivos en `src/pages/` para modificar el contenido
- Actualiza la información de contacto en `src/layouts/Layout.astro`
- Modifica los precios en `src/pages/servicios.astro`

### Formulario de Contacto
Para hacer funcional el formulario de contacto:
1. Crea una cuenta en [Formspree](https://formspree.io/)
2. Reemplaza `YOUR_FORM_ID` en `src/pages/contacto.astro` con tu ID de formulario
3. O integra con tu servicio de email preferido

## 📱 Responsive Design

La página está optimizada para:
- **Mobile**: 320px - 768px
- **Tablet**: 768px - 1024px
- **Desktop**: 1024px+

## 🚀 Despliegue

### Netlify
1. Conecta tu repositorio a Netlify
2. Configura el comando de build: `npm run build`
3. Directorio de publicación: `dist`

### Vercel
1. Conecta tu repositorio a Vercel
2. Framework preset: Astro
3. Deploy automático en cada push

### GitHub Pages
1. Ejecuta `npm run build`
2. Sube el contenido de `dist/` a tu repositorio
3. Configura GitHub Pages para servir desde la carpeta raíz

## 📞 Soporte

Para cualquier consulta sobre la página web o servicios de desarrollo, contacta a:
- **Email**: felipeopazo2409@gmail.com
- **WhatsApp**: +56 9 8267 7284

## 📄 Licencia

Este proyecto está desarrollado para Felipe Opazo. Todos los derechos reservados.