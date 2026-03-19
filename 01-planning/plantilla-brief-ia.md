# Plantilla Maestra de Briefs

> **Instrucciones de uso:**
> 1. Copia este archivo y renómbralo con el nombre de tu proyecto
> 2. Llena cada sección — borra las instrucciones entre `[corchetes]`
> 3. Lo que dice **"DE LEY"** ya está decidido, no lo cambies
> 4. Lo que dice **"DECIDE"** requiere tu decisión según el proyecto
> 5. Antes de pedir código, pásale el brief a la IA con esta instrucción:
>    *"Este es mi Technical Brief. Antes de escribir código, critica el brief: ¿qué falta? ¿qué está ambiguo? ¿qué restricción añadirías?"*

---

## 1. Título de la tarea

[Una oración que deje claro qué se construye y cómo. El título debe contener intención arquitectónica — no solo el "qué", sino el "cómo" a alto nivel.]

> **Tip:** Si tu título podría ser el de mil proyectos distintos, le falta especificidad.

**Así sí:**
- "Landing page para veterinaria con componentes reutilizables, contenido configurable vía Supabase y SEO vía SSG"
- "Servicio desacoplado de cálculo de impuestos con reglas dinámicas por país y strategy pattern"
- "Dashboard de analytics para Mi Compa con filtros dinámicos, datos de PostgreSQL y deploy en Vercel"

**Así no:**
- "Landing page para veterinaria"
- "Calcular impuestos"
- "Dashboard de datos"

---

## 2. Contexto

[Sin contexto, la IA asume. Con contexto, la IA entiende. Esta sección es la más importante del brief.]

### ¿Qué existe hoy?

[¿Arrancas de cero? ¿Hay sistema legacy? ¿Hay código, base de datos, o servicios que respetar? ¿Hay algo en Lovable que vas a migrar?]

> **Tip:** Si es proyecto nuevo, di "proyecto desde cero, sin código existente." Eso también es contexto.

### ¿Qué problema resuelve?

[¿Por qué se necesita esto? ¿Qué dolor tiene el usuario o el negocio? Sé concreto — no "mejorar la experiencia" sino "hoy el usuario no puede agendar cita desde WhatsApp."]

### ¿Quién lo usa?

[**DECIDE:** ¿Usuario final? ¿Equipo interno? ¿Otro servicio vía API? Esto cambia toda la interfaz.]

### ¿Qué parte del sistema toca?

[**DECIDE:** ¿Frontend? ¿Backend? ¿Base de datos? ¿Integración con terceros? ¿Full-stack?]

### ¿Hay restricciones de negocio?

[Tiempo, presupuesto, dependencias de otros equipos, regulaciones. Si no hay, di "sin restricciones de negocio adicionales."]

---

## 3. Requerimientos técnicos

### 3.1 Tipo de proyecto

**DECIDE** — elige uno:

- Frontend (interfaz de usuario)
- Backend (API / servicio)
- Full-stack (frontend + backend)
- Automatización / workflow
- Análisis de datos / ML
- Integración entre servicios

### 3.2 Stack

**DECIDE** — marca lo que aplica, borra lo que no:

| Capa | Tecnología | ¿Aplica? |
|------|-----------|----------|
| Frontend | React + Next.js + TypeScript | ✅ / ❌ |
| Estilos | TailwindCSS + shadcn/ui | ✅ / ❌ |
| Backend | Node.js + TypeScript | ✅ / ❌ |
| Backend (si hay ML/datos) | Python + FastAPI | ✅ / ❌ |
| Base de datos | PostgreSQL vía Supabase | ✅ / ❌ |
| LLM / IA | Claude API | ✅ / ❌ |
| ML custom | Python + scikit-learn / PyTorch | ✅ / ❌ |
| Automatización | n8n | ✅ / ❌ |
| Mensajería | Twilio (WhatsApp / SMS) | ✅ / ❌ |
| Ads / Atribución | Meta CAPI | ✅ / ❌ |
| Deploy frontend | Vercel | ✅ / ❌ |
| Deploy backend | AWS / Docker | ✅ / ❌ |
| Prototipo rápido | Lovable (antes de código custom) | ✅ / ❌ |

> **Tip:** Si dudas entre JS Vanilla y React, probablemente necesitas React. Si dudas entre Lovable y código custom, empieza con Lovable y migra si escala.

### 3.3 Arquitectura

[Describe cómo se conectan las piezas. Un diagrama simple en texto es suficiente.]

```
[Usuario] → [Frontend (Next.js / Vercel)]
                ↓
          [API / Endpoints]
                ↓
    ┌───────────┼───────────┐
    ↓           ↓           ↓
[Servicio A] [Servicio B] [Servicio C]
    ↓           ↓           ↓
         [Supabase (PostgreSQL)]
                ↓
          [n8n Workflows]
                ↓
    ┌───────────┼───────────┐
    ↓           ↓           ↓
[Twilio]   [Claude API]  [Meta CAPI]
```

[Adapta: borra lo que no aplique, agrega lo que falte.]

### 3.4 Contratos de datos

[**DECIDE** para cada endpoint o servicio: qué entra y qué sale.]

```
Endpoint: [MÉTODO] [/ruta]
Input:  { campo: tipo, campo: tipo }
Output: { campo: tipo, status: "valor" | "valor" }
Error:  { error: string, code: number }
```

> **Tip:** Si no defines contratos, la IA los inventa. Mejor defínelos tú, aunque sea a alto nivel.

### 3.5 Estructura de archivos

[Define la organización. Si no la defines, la IA la inventa.]

```
proyecto/
├── src/
│   ├── components/        # Componentes de UI reutilizables
│   ├── app/ o pages/      # Rutas (Next.js)
│   ├── services/          # Lógica de negocio (desacoplada)
│   ├── adapters/          # Adaptadores para servicios externos
│   ├── config/            # Configuración (sin valores hardcodeados)
│   ├── types/             # Interfaces y tipos (TypeScript)
│   ├── lib/               # Clientes inicializados (Supabase, Sentry)
│   ├── utils/             # Funciones auxiliares
│   └── tests/             # Tests
├── supabase/
│   └── migrations/        # Migraciones de BD versionadas
├── public/                # Assets estáticos
├── .env.example           # Variables de entorno (plantilla sin valores reales)
└── README.md
```

---

## 4. Constraints (Restricciones)

### DE LEY — Aplican siempre, no se negocian

**Arquitectura:**
- Servicios desacoplados: cada dominio de lógica en su propio módulo/servicio. Se comunican vía API, nunca por acceso directo a base de datos ajena.
- Stateless: cada request contiene toda la información necesaria. Sin estado en memoria entre llamadas.
- No monolito: frontend, backend y servicios auxiliares separados. Si el proyecto crece, cada pieza debe poder deployarse independientemente.
- Strategy Pattern cuando existan variantes de lógica (por país, por tipo, por plan). Estrategias intercambiables, no cadenas de if/else.
- Adapter Pattern para cada servicio externo (Twilio, Meta, Supabase, etc.). Si mañana cambias de proveedor, solo cambias el adaptador.
- API REST para comunicación entre servicios. Contratos claros definidos.
- Sin valores hardcodeados: precios, textos, configuraciones, reglas de negocio — todo en base de datos, variables de entorno, o archivos de config. Nunca en el código.
- Versionamiento de API: usar prefijos `/api/v1/` para no romper clientes existentes cuando la API evolucione.

**Frontend (cuando aplique):**
- Mobile-first y 100% responsive. Probar en 375px (móvil), 768px (tablet), 1280px (desktop) como mínimo.
- SEO + contenido configurable: contenido dinámico renderizado vía SSR o SSG con Next.js. Nunca client-side fetch para contenido indexable. Google debe recibir HTML completo.
- HTML semántico: usar etiquetas correctas (`<nav>`, `<main>`, `<article>`, `<button>`), no todo `<div>`.
- Accesibilidad básica: contraste mínimo 4.5:1, alt text en imágenes, navegación por teclado, focus visible, atributos ARIA donde corresponda.
- Imágenes optimizadas: WebP, lazy loading, dimensiones definidas. Usar `<Image>` de Next.js.
- Meta tags completos: title, description, Open Graph, canonical URL.
- Lighthouse >90 en Performance y SEO (mobile).

**Calidad de código:**
- TypeScript estricto en frontend y backend Node.js. Sin `any`. Interfaces definidas.
- Type hints completos en Python (si aplica).
- Docstrings / JSDoc en toda interfaz pública.
- Código limpio: nombres descriptivos, funciones cortas, responsabilidad única, sin código muerto.

**Testing:**
- Tests automatizados con cobertura mínima del 80%.
- Cubrir: casos normales, casos borde (0, negativo, vacío, tipo incorrecto, valor no soportado), y escenarios de error.
- Linter activo y pasando sin errores (ESLint para TS/JS, ruff o flake8 para Python).

**Seguridad:**
- Validación y sanitización de todo input. Nunca confiar en el cliente.
- Queries parametrizadas siempre. Nunca concatenar strings en queries SQL.
- Credenciales en variables de entorno (.env). Nunca en código. .env en .gitignore.
- HTTPS en producción.
- Rate limiting en endpoints públicos.
- CORS configurado.
- No logear datos sensibles (tokens, contraseñas, datos personales).

**Manejo de errores:**
- Try/catch en toda llamada a API o servicio externo.
- Error Boundaries en React (si aplica frontend).
- Códigos HTTP correctos y mensajes descriptivos en endpoints. Nunca exponer stack traces al usuario.

**Observabilidad:**
- Logs estructurados en backend.
- Sentry (o similar) para capturar errores en producción.

**Ambientes:**
- Variables de entorno separadas por ambiente (dev / staging / producción).
- .env.example siempre presente con todas las variables necesarias (sin valores reales).
- Migraciones de BD versionadas cuando cambie la estructura de la base de datos.

**Autenticación (al final):**
- Implementar auth en los últimos pasos del proyecto, una vez validada la lógica. Usar Supabase Auth.

### DECIDE — Restricciones específicas de este proyecto

[Agrega aquí lo que sea único para este proyecto:]

- [ ] [Ejemplo: No usar librerías de animación pesadas]
- [ ] [Ejemplo: Compatible con WhatsApp Business API]
- [ ] [Ejemplo: Máximo 3 dependencias externas]
- [ ] [Ejemplo: Preparar estructura para i18n]
- [ ] [Ejemplo: Incluir carrusel sin librerías externas]

---

## 5. Definition of Done

### DE LEY — Siempre se cumplen

**Calidad técnica:**
- [ ] Linter pasa sin errores (ESLint / ruff)
- [ ] Cobertura de tests ≥80%
- [ ] Tests de casos borde incluidos y pasando
- [ ] Docstrings / JSDoc en interfaz pública
- [ ] TypeScript estricto, sin `any`
- [ ] Sin warnings en consola (frontend) ni logs de error sin manejar (backend)

**Arquitectura:**
- [ ] Servicios desacoplados — ningún servicio accede a la lógica interna de otro
- [ ] Adaptadores para cada servicio externo
- [ ] Cero valores hardcodeados en lógica
- [ ] Estructura de archivos limpia y consistente

**Seguridad:**
- [ ] Inputs validados y sanitizados
- [ ] Queries parametrizadas
- [ ] Credenciales en variables de entorno
- [ ] Manejo de errores sin exponer información interna

**Frontend (cuando aplique):**
- [ ] 100% responsive (probado en 375px, 768px, 1280px)
- [ ] Lighthouse Performance >90 (mobile)
- [ ] Lighthouse SEO >90
- [ ] Contenido indexable vía SSR/SSG
- [ ] Imágenes optimizadas
- [ ] Meta tags completos
- [ ] HTML semántico y accesible

**Observabilidad:**
- [ ] Logs estructurados en backend
- [ ] Sentry integrado
- [ ] Error Boundaries en React (si aplica)

**Deploy:**
- [ ] App desplegada correctamente
- [ ] README.md con setup, variables de entorno, y cómo correr tests
- [ ] .env.example incluido
- [ ] Ambientes separados configurados
- [ ] Migraciones de BD aplicadas

### DECIDE — Criterios específicos de este proyecto

- [ ] [Ejemplo: Formulario de contacto envía datos a Supabase y dispara workflow en n8n]
- [ ] [Ejemplo: Integración con Twilio funcional de punta a punta]
- [ ] [Ejemplo: Chatbot responde correctamente en los 5 flujos definidos]

---

## 6. Notas adicionales

[Cualquier cosa relevante que no encaje en las secciones anteriores: links de referencia, diseños en Figma, conversaciones previas con la IA, decisiones de negocio que afectan el proyecto, etc.]

---

> **Siguiente paso después de completar este brief:**
> Pásalo a la IA con la instrucción de crítica. No pidas código hasta que el brief esté sólido.
> Luego pide solo el plan (sin código). Revisa el plan. Negocia cambios.
> Solo entonces implementa en bloques (Lazy Iteration).
