# Preguntas de Arquitectura - Contacts App

¡Hola! Como tu Arquitecto de Software, he revisado los requisitos de la prueba técnica. Tenemos una base sólida: NestJS, Next.js, Prisma y PostgreSQL. 

Para asegurar que la implementación sea perfecta y destaque en tu prueba, necesito que definamos algunos detalles clave. Por favor, responde a las siguientes preguntas:

### 1. Frontend: UI y Estilos
He notado que la "buena UX" e interfaz prolija son requisitos extra.
- ¿Tienes preferencia por alguna librería de componentes o estilos? (Ej: Tailwind CSS, Material-UI, Shadcn/ui, o prefieres CSS Modules/Vanilla CSS). *Nota: Para prototipado rápido con excelente estética moderna, recomiendo Tailwind + Shadcn.*

### 2. Frontend: Manejo de Formularios y Validación
- ¿Prefieres alguna librería específica para los formularios y su validación en el frontend? (Recomiendo usar `react-hook-form` junto con `zod` para integrarse de forma natural y robusta con TypeScript).

### 3. Backend: Estructura y Validaciones
- Para NestJS, lo estándar es usar `class-validator` y `class-transformer` en los DTOs. ¿Estás de acuerdo con esto?
- En cuanto a la arquitectura, ¿buscas algo estándar (Controller -> Service -> Repository/Prisma) que es ágil para una prueba, o quieres mostrar algo más avanzado como Clean Architecture/DDD (puede ser overkill para una app simple)?

### 4. Funcionalidades Extra: Buscador y Paginación
- Para el buscador de contactos, ¿debería buscar únicamente por **nombre**, o te gustaría que también busque por **email** y **teléfono**?
- ¿Te gustaría incluir paginación (ej. mostrar de a 10 contactos), o una lista simple es suficiente para el alcance de la prueba?

### 5. Despliegue (Deploy Online)
- El despliegue es un requisito extra. ¿Tienes plataformas en mente? Si no, propongo:
  - **Frontend:** Vercel (gratuito, nativo para Next.js).
  - **Backend:** Render o Railway (tienen tiers gratuitos/económicos fáciles de configurar con Docker).
  - **Base de Datos:** Neon, Supabase o el mismo Railway para la base de datos PostgreSQL en producción. ¿Te parece bien este stack de despliegue?

---
**Instrucciones:**
Una vez que me respondas estas preguntas, generaré el archivo `plan.md` con todos los pasos detallados de la arquitectura y la implementación para que podamos comenzar a codear.
