# 🎮 Games Platform - Plataforma de Estadísticas y Gestión de Juegos

Una plataforma web moderna desarrollada con Next.js para el seguimiento de estadísticas de juegos, gestión de biblioteca personal, recomendaciones inteligentes y notificaciones en tiempo real.

## 🚀 Características Principales

### 🎯 Funcionalidades Core

- **📊 Estadísticas Detalladas**: Tracking completo de progreso, tiempo jugado, logros y métricas personalizadas
- **📚 Biblioteca Personal**: Gestión de colección de juegos con categorización y filtros avanzados
- **🔔 Notificaciones**: Sistema de notificaciones push para ofertas, lanzamientos y actualizaciones
- **🤖 Recomendaciones IA**: Algoritmos inteligentes para sugerencias personalizadas
- **👥 Social Features**: Seguimiento de amigos, comparación de estadísticas y actividades

### 🔐 Autenticación y Usuarios

- **Registro/Login seguro** con validación multi-factor
- **Perfiles personalizables** con avatares y biografías
- **Sistemas de privacidad** configurables
- **Gestión de sesiones** avanzada

### 📱 Experiencia de Usuario

- **Diseño responsivo** optimizado para todos los dispositivos
- **Interfaz moderna** con animaciones fluidas
- **Tema claro/oscuro** adaptativo
- **PWA support** para experiencia nativa

## 🏗️ Arquitectura del Proyecto

### 📁 Estructura de Carpetas

```
games/
├── app/                    # App Router de Next.js 15
│   ├── globals.css        # Estilos globales con Tailwind CSS
│   ├── layout.tsx         # Layout principal de la aplicación
│   ├── page.tsx           # Página principal/landing
│   └── favicon.ico        # Favicon de la aplicación
├── components/            # Componentes React reutilizables
│   ├── ui/               # Componentes base de UI (botones, inputs, etc.)
│   ├── forms/            # Componentes de formularios
│   ├── layout/           # Componentes de layout (header, sidebar, etc.)
│   └── game/             # Componentes específicos de juegos
├── store/                # Estado global con Redux Toolkit
│   ├── store.ts          # Configuración principal del store
│   └── slices/           # Slices de Redux por funcionalidad
│       ├── authSlice.ts  # Estado de autenticación
│       ├── gamesSlice.ts # Estado de juegos y biblioteca
│       └── uiSlice.ts    # Estado de UI (tema, modales, etc.)
├── types/                # Definiciones de tipos TypeScript
│   ├── game.ts           # Tipos relacionados con juegos
│   ├── user.ts           # Tipos de usuario y perfil
│   └── api.ts            # Tipos de respuestas de API
├── lib/                  # Utilidades y configuraciones
│   ├── utils.ts          # Utilidades generales
│   ├── api.ts            # Cliente de API y configuración
│   ├── auth.ts           # Lógica de autenticación
│   └── validations.ts    # Esquemas de validación
├── data/                 # Datos estáticos y configuraciones
│   ├── games.json        # Catálogo base de juegos
│   └── platforms.json    # Información de plataformas
├── utils/                # Funciones de utilidad específicas
├── layouts/              # Layouts específicos por sección
├── commons/              # Recursos compartidos
├── assets/               # Recursos estáticos (imágenes, iconos)
├── message/              # Sistema de mensajería y notificaciones
└── public/               # Archivos públicos estáticos
```

### 🔧 Stack Tecnológico

#### Frontend Core

- **Next.js 15** - Framework React con App Router y Turbopack
- **React 19** - Biblioteca de UI con las últimas características
- **TypeScript 5** - Tipado estático para mayor seguridad
- **Tailwind CSS 4** - Framework de CSS utilitario

#### Estado y Gestión de Datos

- **Redux Toolkit** - Gestión de estado global simplificada
- **React Redux** - Integración de Redux con React

#### UI/UX

- **Lucide React** - Iconografía moderna y consistente
- **Framer Motion** - Animaciones y transiciones fluidas
- **Class Variance Authority** - Gestión de variantes de componentes
- **React Hot Toast** - Notificaciones toast elegantes

#### Herramientas de Desarrollo

- **ESLint** - Linting de código con configuración Next.js
- **PostCSS** - Procesamiento de CSS
- **TW Animate CSS** - Animaciones adicionales para Tailwind

## 🚦 Estado del Proyecto

### ✅ Completado

- [x] Configuración inicial del proyecto
- [x] Setup de herramientas de desarrollo
- [x] Estructura base de carpetas
- [x] Configuración de TypeScript y Tailwind

### 🔄 En Desarrollo

- [ ] Sistema de autenticación
- [ ] Diseño de componentes UI base
- [ ] API de gestión de juegos
- [ ] Dashboard principal

### 📋 Roadmap

- [ ] Sistema de recomendaciones
- [ ] Notificaciones push
- [ ] Integración con APIs de juegos (Steam, Epic, etc.)
- [ ] Features sociales
- [ ] Aplicación móvil
- [ ] Análisis avanzado de datos

## 🛠️ Instalación y Desarrollo

### Prerequisitos

- Node.js 18+
- npm/yarn/pnpm

### Configuración Local

```bash
# Clonar el repositorio
git clone https://github.com/conradojuliosisnero/typescrip-project.git
cd games

# Instalar dependencias
npm install

# Iniciar servidor de desarrollo
npm run dev
```

La aplicación estará disponible en `http://localhost:3000`

### Scripts Disponibles

```bash
npm run dev      # Servidor de desarrollo con Turbopack
npm run build    # Build de producción
npm run start    # Servidor de producción
npm run lint     # Linting de código
```

## 🏢 Arquitectura de la Startup

### 🎯 Propuesta de Valor

Una plataforma integral que centraliza la experiencia gaming del usuario, proporcionando insights valiosos, descubrimiento de contenido y una comunidad activa.

### 💼 Modelo de Negocio

- **Freemium**: Funcionalidades básicas gratuitas, premium para características avanzadas
- **Partnerships**: Colaboraciones con desarrolladores y plataformas de juegos
- **Data Insights**: Análisis agregado y anonimizado para la industria

### 🎨 Principios de Diseño

- **User-First**: Experiencia de usuario como prioridad máxima
- **Performance**: Optimización constante de velocidad y eficiencia
- **Accessibility**: Diseño inclusivo para todos los usuarios
- **Scalability**: Arquitectura preparada para crecimiento exponencial

## 🤝 Contribución

Este proyecto está en desarrollo activo. Para contribuir:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver `LICENSE` para más detalles.

## 👥 Equipo

Desarrollado con ❤️ por el equipo de Games Platform

---

**Estado**: 🚧 En Desarrollo Activo | **Versión**: 0.1.0 | **Última Actualización**: Septiembre 2025
