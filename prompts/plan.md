# Plan de Implementación: Contacts App

## 1. Visión General del Proyecto
Aplicación web full-stack para la gestión de contactos.
- **Frontend**: Next.js (React), Tailwind CSS (estilos limpios y prolijos sin requerir configuración compleja), React Hook Form + Zod (validaciones robustas).
- **Backend**: NestJS, con arquitectura estándar (Controller -> Service).
- **Base de Datos**: PostgreSQL (levantada vía Docker Compose).
- **ORM**: Prisma.

## 2. Componentes Clave del Sistema

### 2.1 Infraestructura de Base de Datos
- **Docker Compose**: Se utilizará el archivo provisto para iniciar el contenedor de PostgreSQL de forma local.
- **Prisma Schema**:
  - Modelo `Contact` con los campos solicitados: `id` (UUID - PK), `name` (String), `email` (String, Unique).
  - Se añadirán timestamps (`createdAt`, `updatedAt`) como buena práctica.

### 2.2 Backend (NestJS)
- **Directorio Base**: `/backend`
- **Módulos Principales**:
  - `PrismaModule`: Servicio global para gestionar la conexión a la base de datos.
  - `ContactsModule`: Contendrá toda la lógica del dominio de contactos.
- **Endpoints REST**:
  - `POST /contacts`: Creación de contacto (con DTO y validación vía `class-validator`).
  - `GET /contacts`: Listado general. Soportará un parámetro `?search=...` para filtrar parcialmente por **nombre** y **email**.
  - `PUT /contacts/:id`: Edición de un contacto existente.
  - `DELETE /contacts/:id`: Eliminación de contacto por ID.
- **Validaciones (Backend)**:
  - Formato correcto de Email.
  - Cadenas de texto no vacías para Nombre.
### 2.3 Frontend (Next.js)
- **Directorio Base**: `/frontend`
- **Estructura UI (Tailwind CSS)**:
  - Diseño minimalista, limpio, utilizando tarjetas o tabla moderna.
- **Vistas y Componentes**:
  - **Página Principal**: Mostrará el header, el buscador y el listado.
  - **Componente Buscador (`SearchBar`)**: Input con debounce para evitar saturar el backend con llamadas en cada tipeo.
  - **Formulario (`ContactForm`)**: Componente reutilizable tanto para "Crear" como para "Editar", validado en cliente con `zod` para mostrar errores en tiempo real.
  - **Confirmación de Borrado**: Un simple popup/dialog para evitar borrados accidentales (Mejora la UX).

## 3. Plan de Acción Paso a Paso (Checklist)

- [ ] **Paso 1: Preparación del Entorno**
  - [ ] Levantar PostgreSQL usando `docker-compose up -d`.
  - [ ] Configurar `.env` para la base de datos en el Backend.

- [ ] **Paso 2: Implementación Backend (NestJS + Prisma)**
  - [ ] Definir el esquema en `schema.prisma`.
  - [ ] Ejecutar la migración inicial (`npx prisma migrate dev`).
  - [ ] Generar los CRUD usando el CLI de Nest (`nest g resource contacts`).
  - [ ] Implementar la lógica del servicio, DTOs y validaciones.
  - [ ] *Verificación*: Asegurar que la API responde correctamente testeando con cURL/Postman u Swagger si decidimos incluirlo.

- [ ] **Paso 3: Implementación Frontend (Next.js)**
  - [ ] Configurar proyecto Next.js con Tailwind.
  - [ ] Crear capa de servicios (fetch) para comunicarse con el backend.
  - [ ] Implementar listado general y renderizado en UI.
  - [ ] Implementar función de búsqueda (filtrado por nombre o email).
  - [ ] Implementar creación y edición usando `react-hook-form`.
  - [ ] Implementar eliminación.
  - [ ] *Verificación*: Flujo E2E de usuario (crear -> ver -> buscar -> editar -> eliminar).

- [ ] **Paso 4: Pulido UX (Detalles Finales)**
  - [ ] Mostrar estados de carga (Loading spinners o skeletons).
  - [ ] Mensajes de feedback (Toasts de éxito/error al crear o editar).
  - [ ] Asegurarse de que el formulario muestra adecuadamente los errores si faltan datos.

- [ ] **Paso 5: Despliegue (Deploy Online)**
  - [ ] **Base de Datos**: Configurar PostgreSQL en un proveedor cloud (ej. Neon o Supabase).
  - [ ] **Backend**: Desplegar la API de NestJS en Render o Railway, configurando las variables de entorno correspondientes (`DATABASE_URL`, habilitar CORS correctamente).
  - [ ] **Frontend**: Desplegar Next.js en Vercel, ajustando la variable de entorno de la API (`NEXT_PUBLIC_API_URL`) para apuntar al backend en producción.
  - [ ] *Verificación final*: Comprobar que el flujo completo funciona online (Frontend -> Backend -> Base de Datos) sin problemas de conexión o CORS.

## 4. Consideraciones Técnicas y de Arquitectura
- **Estándares de Código**: Configuración de ESLint y Prettier para garantizar un código limpio y legible.
- **Arquitectura de Software**: 
  - Backend: Estándar modular de NestJS (Controller -> Service -> Data Access/Prisma). Simple, mantenible y escalable.
  - Frontend: Component-based usando Next.js App Router (o Pages Router según configuración base), con separación clara entre lógica de API y UI.
- **Seguridad Básica**:
  - Habilitar CORS restrictivo en el entorno de producción.
  - Sanitización y validación fuerte (Zod + class-validator) en todas las entradas del usuario.
- **Rendimiento**: Minimizar re-renders en React con un manejo adecuado del estado y usar debounce en la búsqueda de contactos.
