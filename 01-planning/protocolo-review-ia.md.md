# Protocolo de Review — Code Review Forense

> **Instrucciones de uso:**
> 1. Abre este protocolo junto con tu brief original antes de revisar código
> 2. Recorre cada punto en orden — no te saltes ninguno
> 3. Documenta los hallazgos al final
> 4. Si no encuentras fallos, pídele a la IA que revise su propio código con esta checklist
> 5. Si hiciste correcciones, vuelve a pasar los 5 puntos completos, no solo el que falló

---

## 1. Alucinaciones

### Pregunta clave

**¿Todo lo que importa el código existe en el mundo real?**

La IA puede inventar librerías, funciones, métodos y APIs completas que suenan reales pero no existen. Este es el error más fácil de detectar y el más peligroso de ignorar.

### Qué buscar

**Imports y paquetes:**
- ¿El paquete existe en npm / PyPI? Verificar con `npm info nombre` o `pip show nombre`
- ¿La versión es compatible con tu stack?
- ¿La función que se usa existe en esa versión específica?

> **Ojo:** A veces el nombre del paquete no coincide con el import. Ejemplo: se instala `Pillow` pero se importa `PIL`. La IA confunde estos constantemente.

**APIs y servicios externos:**
- ¿Los endpoints de Supabase, Twilio, Claude API, Meta CAPI son reales?
- ¿Los parámetros que se pasan existen en la documentación oficial?
- ¿La respuesta esperada coincide con lo que realmente devuelve la API?

**Componentes de shadcn/ui y Tailwind:**
- ¿El componente de shadcn/ui existe? (`Button`, `Card`, `Dialog` sí; `SuperTable`, `AnimatedModal` probablemente no)
- ¿Las clases de Tailwind son reales? (La IA a veces inventa clases como `text-primary-dark` que no existen por default)

### Cómo verificar rápido

```bash
# npm — ¿existe el paquete?
npm info nombre-paquete

# Python — ¿existe y está instalado?
pip show nombre-paquete

# Buscar imports sospechosos en el proyecto
grep -r "import " src/ | sort | uniq
```

### Checklist

- [ ] Los imports existen y son paquetes reales
- [ ] Las funciones y métodos usados existen en la versión instalada
- [ ] Los endpoints de APIs externas son correctos
- [ ] Los componentes de UI son reales (shadcn/ui, Tailwind)

---

## 2. Lógica de negocio

### Pregunta clave

**¿La lógica es correcta en todos los escenarios, incluyendo los raros?**

La IA es optimista: asume que todo input será perfecto. Los errores más peligrosos están en cálculos sutiles, condiciones incompletas, y casos que nadie prueba hasta que explotan en producción.

### Qué buscar

**Cálculos y dinero:**
- ¿Se usa `float` para dinero? → Esto es un bug. Usar `Decimal` en Python o librerías de precision en JS.
- ¿Los redondeos se aplican al final o en pasos intermedios? (Intermedios acumulan error)
- ¿Las fórmulas de descuento, impuestos, comisiones son correctas?

```python
# MAL — float para dinero
total = 19.99 * 0.90  # puede dar 17.991000000000003

# BIEN — Decimal
from decimal import Decimal
total = Decimal("19.99") * Decimal("0.90")  # da 17.991 exacto
```

**Fechas y horarios:**
- ¿Se manejan zonas horarias? (México tiene múltiples)
- ¿`now()` vs `utcnow()` — cuál se usa y por qué?
- ¿Los rangos son inclusivos o exclusivos? ¿Coincide con el brief?

**Casos borde que siempre debes probar:**

| Caso | Ejemplo |
|------|---------|
| Valor cero | Monto = 0, cantidad = 0 |
| Valor negativo | Descuento mayor al total |
| Campo vacío | String vacío, null, undefined |
| Tipo incorrecto | Texto donde va número |
| Valor no soportado | País que no existe en las reglas |
| Lista vacía | Carrito sin productos |
| Valor extremo | 999,999,999 o 0.0001 |

**Condiciones y lógica:**
- ¿Hay `if` sin `else`? ¿Qué pasa en el caso no contemplado?
- ¿Los operadores son correctos? (`==` vs `===`, `>` vs `>=`)
- ¿La lógica de negocio coincide con lo que dice el brief?

### Checklist

- [ ] No se usa `float` para cálculos de dinero
- [ ] Los redondeos se aplican correctamente
- [ ] Las fechas manejan zona horaria cuando es necesario
- [ ] Los casos borde están contemplados y probados
- [ ] La lógica coincide con los requerimientos del brief

---

## 3. Seguridad

### Pregunta clave

**¿El código introduce riesgos de seguridad que no existían antes?**

La IA genera código que funciona, pero frecuentemente ignora seguridad. Un endpoint sin validación o una query sin parametrizar pueden destruir tu base de datos.

### Qué buscar

**SQL Injection:**
```python
# MAL — vulnerable
query = f"SELECT * FROM users WHERE name = '{user_input}'"
cursor.execute(query)

# BIEN — parametrizada
cursor.execute("SELECT * FROM users WHERE name = %s", (user_input,))
```

```typescript
// MAL — vulnerable en Supabase
const { data } = await supabase
  .from('users')
  .select('*')
  .filter('name', 'eq', userInput)  // verificar que Supabase sanitice

// BIEN — usar RPC con parámetros cuando hay lógica compleja
const { data } = await supabase.rpc('get_user_by_name', { name_param: userInput })
```

**Credenciales expuestas:**
- ¿Hay API keys, tokens o contraseñas en el código?
- ¿Están en `.env` y no en el código fuente?
- ¿`.env` está en `.gitignore`?
- ¿Los logs no imprimen credenciales?

```python
# MAL — expone token en logs
logger.info(f"Llamando API con token={api_token}")

# BIEN — nunca logear credenciales
logger.info("Llamando API con token configurado")
```

**Inputs sin validar:**
- ¿Todo dato del usuario se valida antes de procesarse?
- ¿Se rechazan tipos incorrectos, valores fuera de rango, strings sospechosos?
- ¿Los endpoints tienen rate limiting?

**CORS y autenticación:**
- ¿CORS permite solo los dominios correctos, no `*`?
- ¿Los endpoints sensibles requieren autenticación?
- ¿Supabase RLS (Row Level Security) está activado en tablas sensibles?

### Checklist

- [ ] Todas las queries usan parámetros (no concatenación de strings)
- [ ] No hay credenciales en el código (todo en .env)
- [ ] Los logs no exponen datos sensibles
- [ ] Los inputs del usuario se validan y sanitizan
- [ ] CORS está configurado correctamente
- [ ] Los endpoints sensibles tienen autenticación

---

## 4. Respeto al brief (Context Window)

### Pregunta clave

**¿La IA olvidó algo de lo que le pedí?**

Cuando el contexto es largo, la IA pierde restricciones del inicio. Este punto es simple: comparar el código contra el brief original, sección por sección.

### Cómo verificar

Abre el brief y el código lado a lado. Recorre cada sección:

| Sección del brief | Qué verificar en el código |
|---|---|
| **Stack** | ¿Usa las tecnologías definidas y no otras? |
| **Arquitectura** | ¿Es desacoplado? ¿Stateless? ¿Sin monolito? |
| **Contratos de datos** | ¿Los inputs y outputs coinciden con lo definido? |
| **Estructura de archivos** | ¿Respeta la organización del brief? |
| **Constraints DE LEY** | ¿Strategy pattern? ¿Adaptadores? ¿Sin hardcodeo? ¿Responsive? ¿SSR/SSG? |
| **Constraints del proyecto** | ¿Cumple las restricciones específicas? |
| **Definition of Done** | ¿Cada criterio tiene evidencia de cumplimiento? |

### Señales de alerta

- La IA agrega dependencias que no estaban aprobadas
- Cambia la estructura de archivos sin razón
- Ignora el strategy pattern y usa if/else largos
- Hardcodea valores que deberían ser configurables
- Mezcla lógica de negocio con componentes de UI
- El frontend no es responsive o no tiene meta tags

```bash
# Verificar que no se usó una librería no aprobada
grep -r "import " src/ | grep -v "react\|next\|tailwind\|supabase"

# Verificar que no hay valores hardcodeados obvios
grep -rn "http://\|https://\|localhost\|password\|api_key" src/ --include="*.ts" --include="*.tsx"
```

### Checklist

- [ ] El stack usado coincide con el brief
- [ ] La arquitectura respeta los patrones definidos (desacoplado, stateless, strategy, adapter)
- [ ] Los contratos de datos coinciden
- [ ] No se agregaron dependencias no aprobadas
- [ ] No hay valores hardcodeados que deberían ser configurables
- [ ] Se cumplen todos los puntos de la Definition of Done

---

## 5. Mi stack — Punto personalizado

### Pregunta clave

**¿El código cumple con los estándares de calidad de mi stack específico?**

Este punto cubre lo que los 4 anteriores no: las particularidades de trabajar con React + Next.js + TypeScript + Supabase + n8n.

### Qué buscar

**TypeScript:**
- ¿Hay algún `any`? → No debe haber ninguno
- ¿Las interfaces están definidas en `src/types/`?
- ¿Los props de componentes tienen tipos explícitos?

**React / Next.js:**
- ¿Los componentes son reutilizables o están acoplados a datos específicos?
- ¿Se usa `<Image>` de Next.js en vez de `<img>` para imágenes?
- ¿El contenido indexable usa SSR/SSG y no client-side fetch?
- ¿Hay Error Boundaries para evitar crashes de página completa?
- ¿Los estados de carga, error y vacío están contemplados en la UI?

**Supabase:**
- ¿RLS está configurado en tablas que lo necesitan?
- ¿Las migraciones están versionadas en `supabase/migrations/`?
- ¿El cliente de Supabase se inicializa en `src/lib/` y se reutiliza?

**Frontend (siempre):**
- ¿Es responsive? Probar en 375px, 768px, 1280px
- ¿Lighthouse Performance >90 y SEO >90?
- ¿HTML semántico? ¿Alt text? ¿Contraste?
- ¿Meta tags completos (title, description, Open Graph)?

**Adaptadores:**
- ¿Cada servicio externo (Twilio, Claude API, Meta CAPI, n8n) tiene su adaptador en `src/adapters/`?
- ¿Si cambias de proveedor, solo cambias el adaptador y nada más?

**Tests:**
- ¿Los tests nuevos realmente ejecutan el código nuevo? (No tests vacíos o que siempre pasan)
- ¿Cubren casos borde?
- ¿El linter pasa sin errores?

### Checklist

- [ ] Sin `any` en TypeScript
- [ ] Componentes reutilizables y tipados
- [ ] `<Image>` de Next.js para imágenes
- [ ] SSR/SSG para contenido indexable
- [ ] Estados de carga, error y vacío en la UI
- [ ] Supabase RLS configurado
- [ ] Migraciones versionadas
- [ ] Responsive verificado (375px, 768px, 1280px)
- [ ] Lighthouse >90 (Performance + SEO)
- [ ] HTML semántico y accesible
- [ ] Adaptadores para servicios externos
- [ ] Tests reales con casos borde
- [ ] Linter pasando sin errores

---

## Resultado del Review

### Hallazgos

| # | Punto | Resultado | Detalle |
|---|-------|-----------|---------|
| 1 | Alucinaciones | ✅ OK / ❌ Corregir | [Qué se encontró] |
| 2 | Lógica de negocio | ✅ OK / ❌ Corregir | [Qué se encontró] |
| 3 | Seguridad | ✅ OK / ❌ Corregir | [Qué se encontró] |
| 4 | Respeto al brief | ✅ OK / ❌ Corregir | [Qué se encontró] |
| 5 | Mi stack | ✅ OK / ❌ Corregir | [Qué se encontró] |

### Veredicto

- [ ] El código pasa los 5 puntos del protocolo
- [ ] Se hicieron correcciones y se re-ejecutó el checklist completo
- [ ] El código está listo para commit

**Reviewer:** ____________________
**Fecha:** ____________________

---

> **Recuerda:**
> - Si encontraste problemas y la IA los corrigió, vuelve a pasar los 5 puntos completos
> - Si no encontraste fallos, pídele a la IA que revise su propio código con esta checklist
> - Este protocolo se usa *antes* de cada commit, no después
