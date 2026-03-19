---
name: explicar-repo
description: Analiza el repositorio completo y lo explica en lenguaje natural y accesible en español, como si se lo explicaras a alguien que lo ve por primera vez.
disable-model-invocation: false
user-invocable: true
allowed-tools: Read, Grep, Glob
---

Analiza este repositorio completo y explícalo en lenguaje natural, claro y accesible, como si se lo explicaras a alguien que lo ve por primera vez.

Sigue estos pasos:

1. **Lee todos los archivos** del repositorio (excluyendo .git y node_modules).
2. **Identifica el propósito general** del proyecto: qué problema resuelve, para quién está pensado y cuál es su filosofía.
3. **Describe la estructura de carpetas y archivos**, explicando qué contiene cada uno y por qué existe.
4. **Explica los documentos clave** resumiendo su contenido en 2-3 frases cada uno, destacando las ideas más importantes.
5. **Detecta patrones y convenciones** que siga el proyecto (nomenclatura, stack tecnológico, metodología de trabajo).
6. **Resume en un párrafo final** el estado actual del repo: qué hay hecho, qué falta, y cuál sería el siguiente paso lógico.

## Reglas

- Usa español.
- Usa encabezados markdown para organizar la respuesta.
- Sé conciso pero completo. Nada de jerga innecesaria.
- Si encuentras algo raro o inconsistente, menciónalo al final como observación.
- No modifiques ningún archivo. Este skill es de solo lectura.
