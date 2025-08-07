# CIPSA - Plataforma de Soluciones Innovadoras

Un proyecto moderno construido con Next.js, TypeScript y Tailwind CSS que ofrece una base sólida para aplicaciones web profesionales.

## 🚀 Características

- **Next.js 15** - Framework React con App Router
- **TypeScript** - Tipado estático para mayor seguridad
- **Tailwind CSS** - Framework CSS utility-first
- **ESLint** - Linting y formateo de código
- **Estructura organizada** - Carpetas bien definidas para escalabilidad

## 📁 Estructura del Proyecto

```
src/
├── app/                    # App Router de Next.js
│   ├── layout.tsx         # Layout principal
│   ├── page.tsx           # Página de inicio
│   └── globals.css        # Estilos globales
├── components/             # Componentes reutilizables
│   ├── ui/                # Componentes de UI básicos
│   │   └── Button.tsx     # Componente de botón
│   └── layout/            # Componentes de layout
│       ├── Header.tsx     # Header de la aplicación
│       └── Footer.tsx     # Footer de la aplicación
├── hooks/                 # Custom hooks
│   └── useLocalStorage.ts # Hook para localStorage
├── lib/                   # Librerías y configuraciones
├── types/                 # Definiciones de tipos TypeScript
│   └── index.ts           # Tipos comunes
├── utils/                 # Funciones utilitarias
│   └── index.ts           # Utilidades comunes
└── styles/                # Estilos adicionales
```

## 🛠️ Tecnologías Utilizadas

- **Next.js 15** - Framework de React
- **React 18** - Biblioteca de UI
- **TypeScript** - Superset de JavaScript
- **Tailwind CSS** - Framework CSS
- **ESLint** - Linter de código
- **PostCSS** - Procesador CSS

## 🚀 Comenzar

### Prerrequisitos

- Node.js 18+
- npm, yarn, pnpm o bun

### Instalación

1. Clona el repositorio:

```bash
git clone <tu-repositorio>
cd CIPSA
```

2. Instala las dependencias:

```bash
npm install
```

3. Ejecuta el servidor de desarrollo:

```bash
npm run dev
```

4. Abre [http://localhost:3000](http://localhost:3000) en tu navegador.

## 📝 Scripts Disponibles

- `npm run dev` - Ejecuta el servidor de desarrollo
- `npm run build` - Construye la aplicación para producción
- `npm run start` - Ejecuta la aplicación en modo producción
- `npm run lint` - Ejecuta ESLint para verificar el código

## 🎨 Componentes Incluidos

### Button Component

Un componente de botón reutilizable con múltiples variantes:

- `primary` - Botón principal
- `secondary` - Botón secundario
- `outline` - Botón con borde
- `ghost` - Botón transparente

### Layout Components

- **Header** - Navegación principal con logo y menú
- **Footer** - Pie de página con enlaces y información de contacto

## 🔧 Configuración

### TypeScript

El proyecto está configurado con TypeScript para proporcionar tipado estático y mejor experiencia de desarrollo.

### Tailwind CSS

Configurado con clases utilitarias para un desarrollo rápido y consistente.

### ESLint

Configurado con reglas para mantener la calidad del código.

## 📦 Despliegue

### Vercel (Recomendado)

1. Conecta tu repositorio a Vercel
2. Vercel detectará automáticamente que es un proyecto Next.js
3. Despliega con un clic

### Otros proveedores

El proyecto puede ser desplegado en cualquier proveedor que soporte Node.js.

## 🤝 Contribución

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para detalles.

## 📞 Contacto

- Email: info@cipsa.com
- Sitio web: [cipsa.com](https://cipsa.com)
