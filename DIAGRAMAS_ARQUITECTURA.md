# 📐 SUKE - Diagramas y Arquitectura Visual

## 🏗️ 1. ARQUITECTURA MVVM

```
┌─────────────────────────────────────────────────────────────┐
│                         UI Layer                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │ HomeScreen  │  │ TaskScreen  │  │ScheduleScreen│         │
│  │  (Compose)  │  │  (Compose)  │  │   (Compose)  │         │
│  └──────┬──────┘  └──────┬──────┘  └──────┬───────┘         │
│         │                │                 │                  │
│         └────────────────┼─────────────────┘                  │
└──────────────────────────┼────────────────────────────────────┘
                           │
                           │ Observa StateFlow/LiveData
                           │
┌──────────────────────────▼────────────────────────────────────┐
│                     ViewModel Layer                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐        │
│  │ HomeViewModel│  │ TaskViewModel│  │ScheduleView  │        │
│  │              │  │              │  │   Model      │        │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘        │
│         │                 │                  │                 │
│         └─────────────────┼──────────────────┘                 │
└───────────────────────────┼────────────────────────────────────┘
                            │
                            │ Llama funciones
                            │
┌───────────────────────────▼────────────────────────────────────┐
│                     Repository Layer                            │
│  ┌───────────────────────────────────────────────────────┐     │
│  │              TaskRepository                            │     │
│  │  - getTasks()                                         │     │
│  │  - insertTask()                                       │     │
│  │  - updateTask()                                       │     │
│  │  - deleteTask()                                       │     │
│  └───────────────────┬───────────────────────────────────┘     │
└──────────────────────┼────────────────────────────────────────┘
                       │
                       │ Accede a datos
                       │
┌──────────────────────▼────────────────────────────────────────┐
│                      Data Layer                                │
│  ┌─────────────────────┐        ┌──────────────────────┐      │
│  │   Room Database     │        │    DataStore         │      │
│  │   (SQLite Local)    │        │   (Preferencias)     │      │
│  │                     │        │                      │      │
│  │  ┌───────────────┐  │        │  - Tema actual       │      │
│  │  │  Task Table   │  │        │  - Nombre usuario    │      │
│  │  │  Schedule     │  │        │  - Configuraciones   │      │
│  │  │  Habit Table  │  │        │                      │      │
│  │  │  Note Table   │  │        │                      │      │
│  │  └───────────────┘  │        │                      │      │
│  └─────────────────────┘        └──────────────────────┘      │
└───────────────────────────────────────────────────────────────┘
```

---

## 🔄 2. FLUJO DE DATOS

### Lectura de Datos (Flow de Abajo hacia Arriba)
```
Database → DAO → Repository → ViewModel → UI

Ejemplo: Mostrar lista de tareas
1. UI solicita datos al ViewModel
2. ViewModel llama a repository.getTasks()
3. Repository consulta al DAO
4. DAO ejecuta query en Room Database
5. Datos fluyen de vuelta como Flow
6. UI se actualiza automáticamente
```

### Escritura de Datos (Flow de Arriba hacia Abajo)
```
UI → ViewModel → Repository → DAO → Database

Ejemplo: Crear nueva tarea
1. Usuario presiona botón "Agregar Tarea"
2. UI llama a viewModel.addTask(task)
3. ViewModel procesa y llama a repository.insertTask(task)
4. Repository ejecuta dao.insertTask(task)
5. DAO inserta en Room Database
6. Room emite nuevo Flow
7. UI se actualiza automáticamente
```

---

## 📱 3. ESTRUCTURA DE PANTALLAS

```
┌──────────────────────────────────────────┐
│           Splash Screen (3s)              │
│         [Logo animado de SUKE]           │
└──────────────┬───────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────┐
│        Onboarding (Primera vez)          │
│  ┌────────┐  ┌────────┐  ┌────────┐     │
│  │ Paso 1 │→ │ Paso 2 │→ │ Paso 3 │     │
│  └────────┘  └────────┘  └────────┘     │
└──────────────┬───────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────┐
│           Main Navigation                 │
│                                           │
│  ┌─────────────────────────────────┐     │
│  │       Área de Contenido         │     │
│  │     (Cambia según sección)      │     │
│  │                                 │     │
│  └─────────────────────────────────┘     │
│                                           │
│  ┌─────────────────────────────────┐     │
│  │    Bottom Navigation Bar        │     │
│  │  [🏠] [📅] [✓] [🎯] [👤]        │     │
│  └─────────────────────────────────┘     │
└──────────────────────────────────────────┘

Navegación entre pantallas:

Home ←→ Schedule ←→ Tasks ←→ Habits ←→ Profile
 ↓        ↓          ↓         ↓         ↓
Detalles  Eventos   Editar   Stats    Config
```

---

## 🗂️ 4. MODELO DE DATOS

### Task (Tarea)
```
┌─────────────────────────────┐
│          Task               │
├─────────────────────────────┤
│ id: Int                     │
│ title: String               │
│ description: String         │
│ isCompleted: Boolean        │
│ priority: Priority          │
│ dueDate: Long?              │
│ categoryId: Int?            │
│ createdAt: Long             │
│ updatedAt: Long             │
│ reminderTime: Long?         │
└─────────────────────────────┘
```

### Schedule (Evento/Horario)
```
┌─────────────────────────────┐
│         Schedule            │
├─────────────────────────────┤
│ id: Int                     │
│ title: String               │
│ description: String         │
│ startTime: Long             │
│ endTime: Long               │
│ color: String               │
│ isRecurring: Boolean        │
│ recurringType: String?      │
│ location: String?           │
│ reminderBefore: Int?        │
│ createdAt: Long             │
└─────────────────────────────┘
```

### Habit (Hábito)
```
┌─────────────────────────────┐
│           Habit             │
├─────────────────────────────┤
│ id: Int                     │
│ name: String                │
│ description: String         │
│ frequency: Frequency        │
│ targetDays: Int             │
│ currentStreak: Int          │
│ bestStreak: Int             │
│ color: String               │
│ iconName: String            │
│ createdAt: Long             │
│ isActive: Boolean           │
└─────────────────────────────┘
```

### HabitLog (Registro de Hábito)
```
┌─────────────────────────────┐
│         HabitLog            │
├─────────────────────────────┤
│ id: Int                     │
│ habitId: Int                │
│ date: Long                  │
│ completed: Boolean          │
│ note: String?               │
└─────────────────────────────┘
```

### Note (Nota)
```
┌─────────────────────────────┐
│           Note              │
├─────────────────────────────┤
│ id: Int                     │
│ title: String               │
│ content: String             │
│ folderId: Int?              │
│ color: String               │
│ isPinned: Boolean           │
│ createdAt: Long             │
│ updatedAt: Long             │
└─────────────────────────────┘
```

---

## 🔗 5. RELACIONES ENTRE ENTIDADES

```
        ┌──────────────┐
        │   Category   │
        └───────┬──────┘
                │ 1
                │
                │ N
        ┌───────▼──────┐
        │     Task     │
        └──────────────┘


        ┌──────────────┐
        │    Habit     │
        └───────┬──────┘
                │ 1
                │
                │ N
        ┌───────▼──────┐
        │  HabitLog    │
        └──────────────┘


        ┌──────────────┐
        │    Folder    │
        └───────┬──────┘
                │ 1
                │
                │ N
        ┌───────▼──────┐
        │     Note     │
        └──────────────┘
```

---

## 🎨 6. FLUJO DE UI COMPONENTS

### Home Screen
```
┌─────────────────────────────────────────┐
│  TopBar: "Hola, [Nombre]! 👋"           │
├─────────────────────────────────────────┤
│                                          │
│  ┌────────────────────────────────┐     │
│  │    Quick Stats (Grid 2x2)     │     │
│  │  ┌──────────┐  ┌──────────┐   │     │
│  │  │ Tareas   │  │Completadas│   │     │
│  │  └──────────┘  └──────────┘   │     │
│  │  ┌──────────┐  ┌──────────┐   │     │
│  │  │  Racha   │  │  Tiempo   │   │     │
│  │  └──────────┘  └──────────┘   │     │
│  └────────────────────────────────┘     │
│                                          │
│  "Tareas de Hoy" [Ver todas →]          │
│  ┌────────────────────────────────┐     │
│  │ ☐ Tarea 1    [Alta]            │     │
│  │ ☑ Tarea 2    [Media]           │     │
│  │ ☐ Tarea 3    [Alta]            │     │
│  └────────────────────────────────┘     │
│                                          │
│  "Hábitos Esta Semana"                  │
│  ┌────────────────────────────────┐     │
│  │ [✓][✓][✓][✓][✓][ ][ ]         │     │
│  │  L  M  M  J  V  S  D           │     │
│  └────────────────────────────────┘     │
│                                          │
├─────────────────────────────────────────┤
│ [🏠] [📅] [✓] [🎯] [👤]  [+] FAB        │
└─────────────────────────────────────────┘
```

### Task Screen
```
┌─────────────────────────────────────────┐
│  TopBar: "Mis Tareas"  [Filtro] [Sort] │
├─────────────────────────────────────────┤
│                                          │
│  Tabs: [Todas] [Pendientes] [Hoy]      │
│                                          │
│  "Pendientes (5)"                       │
│  ┌────────────────────────────────┐     │
│  │ ☐ Tarea título                 │     │
│  │   Descripción corta            │     │
│  │   📅 Vence: Hoy  [Alta]        │     │
│  ├────────────────────────────────┤     │
│  │ ☐ Otra tarea                   │     │
│  │   📅 Mañana      [Media]       │     │
│  └────────────────────────────────┘     │
│                                          │
│  "Completadas (12)"                     │
│  ┌────────────────────────────────┐     │
│  │ ☑ Tarea completada             │     │
│  │   ✓ 10:30 AM                   │     │
│  └────────────────────────────────┘     │
│                                          │
├─────────────────────────────────────────┤
│ [🏠] [📅] [✓] [🎯] [👤]  [+] FAB        │
└─────────────────────────────────────────┘
```

---

## 🎯 7. FLUJO DE USUARIO TÍPICO

### Agregar Nueva Tarea
```
1. Usuario está en cualquier pantalla
   ↓
2. Presiona FAB [+]
   ↓
3. Se muestra Bottom Sheet o Dialog
   ┌─────────────────────────┐
   │  Crear Nueva Tarea      │
   ├─────────────────────────┤
   │  Título: [________]     │
   │  Descripción: [_____]   │
   │  Fecha: [📅]            │
   │  Prioridad: [Alta ▼]   │
   │  Categoría: [____▼]     │
   │                         │
   │  [Cancelar] [Guardar]   │
   └─────────────────────────┘
   ↓
4. Usuario completa campos
   ↓
5. Presiona "Guardar"
   ↓
6. ViewModel valida datos
   ↓
7. Repository guarda en DB
   ↓
8. UI se actualiza automáticamente
   ↓
9. Snackbar: "Tarea creada ✓"
```

### Completar Tarea
```
1. Usuario ve lista de tareas
   ↓
2. Tap en checkbox de una tarea
   ↓
3. Animación de check
   ↓
4. ViewModel actualiza estado
   ↓
5. Repository actualiza DB
   ↓
6. Tarea se mueve a "Completadas"
   ↓
7. Estadísticas se actualizan
   ↓
8. Si completa todas: Celebración 🎉
```

---

## 🔔 8. SISTEMA DE NOTIFICACIONES

```
┌────────────────────────────────────────┐
│         NotificationManager            │
└───────────┬────────────────────────────┘
            │
            ├──→ Task Reminders
            │    • Antes de fecha límite
            │    • Personalizado por tarea
            │
            ├──→ Schedule Notifications
            │    • 5, 10, 15, 30 min antes
            │    • Al inicio del evento
            │
            ├──→ Habit Reminders
            │    • Recordatorio diario
            │    • Hora configurada
            │
            └──→ Daily Motivation
                 • Mensaje motivacional
                 • 8:00 AM diario
```

---

## 📊 9. FLUJO DE ESTADÍSTICAS

```
                 ┌──────────────┐
                 │  User Data   │
                 └──────┬───────┘
                        │
        ┌───────────────┼───────────────┐
        │               │               │
        ▼               ▼               ▼
   ┌─────────┐    ┌─────────┐    ┌─────────┐
   │  Tasks  │    │Schedule │    │ Habits  │
   └────┬────┘    └────┬────┘    └────┬────┘
        │              │              │
        │              │              │
        └──────────────┼──────────────┘
                       │
                       ▼
            ┌──────────────────┐
            │  Stats Processor │
            └─────────┬────────┘
                      │
        ┌─────────────┼─────────────┐
        │             │             │
        ▼             ▼             ▼
   ┌────────┐   ┌────────┐   ┌────────┐
   │Completed│   │ Time  │   │Streaks │
   │  Rate   │   │ Spent │   │  Info  │
   └────────┘   └────────┘   └────────┘
        │             │             │
        └─────────────┼─────────────┘
                      │
                      ▼
               ┌──────────────┐
               │   Charts &   │
               │ Visualizations│
               └──────────────┘
```

---

## 🎨 10. SISTEMA DE TEMAS

```
┌─────────────────────────────────────────┐
│          Theme Manager                   │
├─────────────────────────────────────────┤
│                                          │
│  ┌──────────────────────────────┐       │
│  │     Light Theme              │       │
│  │  Primary: #6366F1            │       │
│  │  Secondary: #EC4899          │       │
│  │  Background: #F8FAFC         │       │
│  └──────────────────────────────┘       │
│                                          │
│  ┌──────────────────────────────┐       │
│  │     Dark Theme               │       │
│  │  Primary: #818CF8            │       │
│  │  Secondary: #F472B6          │       │
│  │  Background: #0F172A         │       │
│  └──────────────────────────────┘       │
│                                          │
│  ┌──────────────────────────────┐       │
│  │   Custom Themes (Futuro)     │       │
│  │  - Tema Océano               │       │
│  │  - Tema Bosque               │       │
│  │  - Tema Atardecer            │       │
│  └──────────────────────────────┘       │
│                                          │
└─────────────────────────────────────────┘

Settings → Theme Preference → DataStore → UI Update
```

---

## 🔐 11. MANEJO DE PERMISOS

```
┌─────────────────────────────────────────┐
│        Permission Flow                   │
└──────────────┬──────────────────────────┘
               │
               ├──→ Notificaciones (API 33+)
               │    1. Check permission
               │    2. Request if needed
               │    3. Handle result
               │
               ├──→ Alarmas Exactas
               │    1. SCHEDULE_EXACT_ALARM
               │    2. For reminders
               │
               └──→ Vibración
                    1. VIBRATE
                    2. For feedback
```

---

## 🚀 12. CICLO DE VIDA DE LA APP

```
App Start
   ↓
Splash Screen (2-3s)
   ↓
[Primera vez?]
   ├─ Sí  → Onboarding (3 pasos) → Setup → Home
   └─ No  → Home
   ↓
Usuario interactúa
   ↓
[Sale de la app?]
   ├─ Home press → Background (WorkManager activo)
   ├─ Back press → Confirm exit
   └─ System kill → Save state
```

---

**Este documento debe acompañar tu presentación para mostrar la arquitectura técnica del proyecto.**
