# 📱 SUKE - Documentación del Proyecto

## 🎯 1. INTRODUCCIÓN

### 1.1 Nombre del Proyecto
**SUKE** - Smart User Keeper & Experience

### 1.2 Descripción General
Suke es una aplicación móvil innovadora diseñada para jóvenes que buscan organizar su vida de manera inteligente y estilizada. Combina gestión de horarios, tareas, hábitos y productividad en una interfaz moderna e intuitiva.

### 1.3 Objetivo Principal
Crear una experiencia de organización personal completa que sea atractiva visualmente, fácil de usar y que motive a los jóvenes a mantenerse productivos sin sentirse abrumados.

### 1.4 Público Objetivo
- Estudiantes (16-25 años)
- Jóvenes profesionales (22-30 años)
- Personas que buscan mejorar su productividad de forma moderna

---

## 🎨 2. CARACTERÍSTICAS PRINCIPALES

### 2.1 Módulos Principales

#### 📅 **Gestor de Horarios**
- Vista diaria, semanal y mensual
- Horarios personalizables con colores
- Recordatorios inteligentes
- Sincronización con calendario del sistema

#### ✅ **Gestor de Tareas**
- Lista de tareas con prioridades
- Categorización por proyectos
- Sistema de etiquetas
- Modo Pomodoro integrado
- Estadísticas de productividad

#### 🎯 **Seguimiento de Hábitos**
- Tracker diario de hábitos
- Rachas y logros
- Gráficos de progreso
- Sistema de recompensas

#### 📝 **Notas Rápidas**
- Editor de notas con formato
- Organización por carpetas
- Búsqueda inteligente
- Notas de voz

#### 📊 **Dashboard Personal**
- Resumen diario de actividades
- Gráficos de productividad
- Motivación diaria
- Tiempo dedicado por categoría

#### 👤 **Perfil Personalizable**
- Temas oscuro/claro/custom
- Avatares y personalización
- Configuración de notificaciones
- Metas personales

---

## 💻 3. TECNOLOGÍAS UTILIZADAS

### 3.1 Lenguaje de Programación
- **Kotlin** - Lenguaje principal para Android
  - Moderno, conciso y seguro
  - Soporte completo de Google
  - Interoperabilidad con Java

### 3.2 Entorno de Desarrollo
- **Android Studio** (última versión)
- **Gradle** - Sistema de construcción

### 3.3 Arquitectura
- **MVVM (Model-View-ViewModel)**
  - Separación clara de responsabilidades
  - Fácil de testear
  - Recomendado por Google

### 3.4 Bibliotecas y Frameworks

#### Core
- **Jetpack Compose** - UI moderna y declarativa
- **Kotlin Coroutines** - Programación asíncrona
- **Flow** - Manejo de streams de datos

#### Base de Datos
- **Room Database** - Persistencia de datos local
  - ORM oficial de Android
  - Type-safe
  - LiveData integrado

#### Inyección de Dependencias
- **Hilt/Dagger** - Gestión de dependencias

#### Navegación
- **Navigation Component** - Navegación entre pantallas

#### UI Components
- **Material Design 3** - Componentes UI modernos
- **Coil** - Carga de imágenes
- **MPAndroidChart** - Gráficos y estadísticas

#### Notificaciones
- **WorkManager** - Tareas en segundo plano
- **AlarmManager** - Recordatorios precisos

#### Otros
- **DataStore** - Almacenamiento de preferencias
- **Calendar API** - Gestión de fechas

### 3.5 Versionamiento
- **Git & GitHub** - Control de versiones

---

## 🏗️ 4. ARQUITECTURA DEL PROYECTO

### 4.1 Estructura de Carpetas
```
app/
├── src/
│   ├── main/
│   │   ├── java/com/tuusuario/suke/
│   │   │   ├── data/
│   │   │   │   ├── database/
│   │   │   │   ├── model/
│   │   │   │   └── repository/
│   │   │   ├── di/
│   │   │   ├── ui/
│   │   │   │   ├── screens/
│   │   │   │   │   ├── home/
│   │   │   │   │   ├── schedule/
│   │   │   │   │   ├── tasks/
│   │   │   │   │   ├── habits/
│   │   │   │   │   └── profile/
│   │   │   │   ├── components/
│   │   │   │   └── theme/
│   │   │   ├── viewmodel/
│   │   │   └── utils/
│   │   └── res/
│   │       ├── drawable/
│   │       ├── values/
│   │       └── xml/
```

### 4.2 Patrones de Diseño
- **Repository Pattern** - Abstracción de fuentes de datos
- **Observer Pattern** - Actualización reactiva de UI
- **Singleton** - Instancias únicas (Database, Repository)

---

## 📋 5. FUNCIONALIDADES DETALLADAS

### 5.1 Pantalla Principal (Home)
- Saludo personalizado según hora del día
- Resumen de tareas del día
- Próximo evento del horario
- Progreso de hábitos
- Acceso rápido a funciones principales

### 5.2 Horarios
- **Agregar eventos**: Título, hora inicio/fin, color, descripción
- **Editar/Eliminar**: Gestión completa de eventos
- **Vista calendario**: Cambio entre día/semana/mes
- **Recordatorios**: 5, 10, 15, 30 min antes
- **Repetición**: Diaria, semanal, mensual

### 5.3 Tareas
- **Crear tarea**: Título, descripción, prioridad, fecha límite
- **Estados**: Pendiente, En progreso, Completada
- **Filtros**: Por prioridad, fecha, categoría
- **Subtareas**: División de tareas grandes
- **Timer Pomodoro**: 25 min trabajo, 5 min descanso

### 5.4 Hábitos
- **Configurar hábito**: Nombre, frecuencia, objetivo
- **Check diario**: Marcar como completado
- **Estadísticas**: Racha actual, mejor racha, % cumplimiento
- **Categorías**: Salud, productividad, aprendizaje, etc.

### 5.5 Perfil
- **Información personal**: Nombre, avatar, biografía
- **Temas**: Claro, oscuro, automático, personalizados
- **Notificaciones**: Configuración por tipo
- **Estadísticas generales**: Resumen de actividad
- **Backup**: Exportar/importar datos

---

## 🎨 6. DISEÑO UI/UX

### 6.1 Paleta de Colores
**Modo Claro:**
- Primary: #6366F1 (Índigo vibrante)
- Secondary: #EC4899 (Rosa energético)
- Background: #F8FAFC
- Surface: #FFFFFF
- Accent: #14B8A6 (Turquesa)

**Modo Oscuro:**
- Primary: #818CF8 (Índigo claro)
- Secondary: #F472B6 (Rosa claro)
- Background: #0F172A
- Surface: #1E293B
- Accent: #2DD4BF

### 6.2 Tipografía
- **Títulos**: Poppins Bold
- **Subtítulos**: Poppins SemiBold
- **Cuerpo**: Inter Regular
- **Botones**: Inter Medium

### 6.3 Componentes
- Cards con sombras suaves
- Bordes redondeados (12-16dp)
- Animaciones fluidas
- Iconos modernos (Material Icons)
- Bottom Navigation con animaciones

### 6.4 Principios de Diseño
- **Minimalismo**: Interfaz limpia y clara
- **Consistencia**: Mismo estilo en toda la app
- **Feedback visual**: Respuesta a todas las acciones
- **Accesibilidad**: Contrastes adecuados, tamaños legibles

---

## 🔄 7. FLUJO DE LA APLICACIÓN

### 7.1 Primera Vez
1. Splash Screen (logo animado)
2. Onboarding (3 pantallas explicativas)
3. Configuración inicial (nombre, preferencias)
4. Dashboard principal

### 7.2 Uso Normal
1. Splash Screen
2. Dashboard principal
3. Navegación libre entre secciones

### 7.3 Navegación
- **Bottom Navigation**: Home, Horarios, Tareas, Hábitos, Perfil
- **FAB (Floating Action Button)**: Acción rápida según sección
- **Drawer (opcional)**: Configuración, estadísticas avanzadas

---

## 📱 8. REQUISITOS TÉCNICOS

### 8.1 Requisitos del Sistema
- **Android Version**: Mínimo API 24 (Android 7.0)
- **Target**: API 34 (Android 14)
- **Permisos necesarios**:
  - SCHEDULE_EXACT_ALARM (recordatorios)
  - POST_NOTIFICATIONS (Android 13+)
  - VIBRATE (feedback táctil)

### 8.2 Especificaciones
- **Tamaño aproximado**: 15-25 MB
- **RAM recomendada**: 2GB+
- **Almacenamiento**: 50MB para datos de usuario

---

## 🚀 9. PLAN DE DESARROLLO

### Fase 1: Setup y Fundamentos (Semana 1-2)
- ✅ Configurar proyecto en Android Studio
- ✅ Implementar arquitectura MVVM
- ✅ Configurar Room Database
- ✅ Crear modelos de datos básicos
- ✅ Implementar navegación

### Fase 2: UI Base (Semana 3-4)
- 🎨 Diseñar sistema de temas
- 🎨 Crear componentes reutilizables
- 🎨 Implementar Bottom Navigation
- 🎨 Pantalla de Splash y Onboarding

### Fase 3: Funcionalidad Core (Semana 5-7)
- 📅 Módulo de Horarios completo
- ✅ Módulo de Tareas completo
- 🎯 Módulo de Hábitos completo
- 📊 Dashboard con estadísticas

### Fase 4: Features Avanzados (Semana 8-9)
- 🔔 Sistema de notificaciones
- ⏱️ Timer Pomodoro
- 📈 Gráficos y visualizaciones
- 🎨 Personalización avanzada

### Fase 5: Pulido y Testing (Semana 10-11)
- 🐛 Corrección de bugs
- ⚡ Optimización de rendimiento
- 🎨 Animaciones y transiciones
- 📝 Documentación

### Fase 6: Lanzamiento (Semana 12)
- 🚀 Testing final
- 📱 Preparar para Play Store
- 📄 Crear assets de marketing
- 🎉 Lanzamiento Beta

---

## 🔒 10. CONSIDERACIONES DE SEGURIDAD

- Datos almacenados localmente (privacidad)
- Encriptación de datos sensibles
- Validación de entradas
- Backup seguro de datos

---

## 📈 11. FUTURAS MEJORAS (v2.0)

- 🌐 Sincronización en la nube
- 👥 Compartir tareas/horarios con amigos
- 🤖 Sugerencias con IA
- 🏆 Gamificación completa con niveles
- 📱 Widget para home screen
- ⌚ Versión para smartwatch
- 🎵 Integración con Spotify (música de concentración)
- 📸 Adjuntar imágenes a tareas/notas

---

## 📚 12. RECURSOS DE APRENDIZAJE

### Para Kotlin
- Documentación oficial de Kotlin
- Curso de Google: Android Basics with Compose
- Instructor: Velasquez Diaz, Christian David
- Instituto: SISE
- 
### Para Android
- Developer.android.com
- Material Design Guidelines

### Para el proyecto
- GitHub: Ejemplos de apps similares
- YouTube: Tutoriales de Jetpack Compose

---

## 👥 13. EQUIPO

**Desarrollador Principal**: Antony Brahams Paredes Paulino
**Tecnologías**: Kotlin, Android Studio, Jetpack Compose
**Versión**: 1.0.0 Beta
**Fecha de Inicio**: 5/12/2025

---

## 📞 14. CONTACTO Y SOPORTE

**Email**: brahamscompany@gmail.com
**GitHub**: github.com/BrahamsCode/suke

---

## 📄 15. LICENCIA

Este proyecto es de código abierto bajo licencia MIT.

---

