# Task Manager – Jetpack Compose + Room Database

Aplicación Android de gestión de tareas desarrollada como proyecto académico.
Permite **agregar, visualizar, editar, eliminar y marcar como completadas**
tareas, utilizando una arquitectura moderna basada en **MVVM**, **Jetpack
Compose** y **Room Database**.

## 🧱 Arquitectura

El proyecto sigue el patrón **MVVM (Model-View-ViewModel)** con una capa de
repositorio intermedia:

```
UI (Compose) → ViewModel (StateFlow) → Repository → DAO (Room) → SQLite
```

| Capa | Paquete | Responsabilidad |
|---|---|---|
| Entity | `data/Task.kt` | Modelo de datos / tabla `tasks` |
| DAO | `data/TaskDao.kt` | Operaciones CRUD sobre la base de datos |
| Database | `data/TaskDatabase.kt` | Configuración de Room (Singleton) |
| Repository | `repository/TaskRepository.kt` | Abstracción del acceso a datos |
| ViewModel | `viewmodel/TaskViewModel.kt` | Estado de UI (StateFlow) y lógica de negocio |
| UI | `ui/screens`, `ui/components` | Pantallas y componentes Compose |

## 🚀 Funcionalidades

- ✅ Agregar nuevas tareas (título + descripción opcional)
- ✅ Listar tareas en tiempo real (observación reactiva con `Flow`/`StateFlow`)
- ✅ Editar tareas existentes
- ✅ Eliminar tareas
- ✅ Marcar tareas como completadas/pendientes (checkbox)

## 🛠️ Tecnologías

- Kotlin
- Jetpack Compose (Material 3)
- Room Database (KSP)
- ViewModel + StateFlow
- Navigation Compose
- Coroutines

## 📂 Cómo abrir el proyecto

1. Clonar el repositorio: `git clone <url-del-repo>`
2. Abrir la carpeta en **Android Studio** (Koala o superior recomendado).
3. Esperar la sincronización de Gradle.
4. Ejecutar en un emulador o dispositivo físico con **API 24+**.

## 🧪 Pruebas

El proyecto incluye pruebas instrumentadas del DAO en
`app/src/androidTest/java/com/example/taskmanager/TaskDaoTest.kt`, usando una
base de datos Room en memoria.

## 👥 Integrantes del grupo

- Integrante 1
- Integrante 2

## 📄 Documentación

Ver el documento `Documentacion_Proyecto.docx` incluido en la entrega para el
detalle de arquitectura, implementación de Room y de Jetpack Compose.
