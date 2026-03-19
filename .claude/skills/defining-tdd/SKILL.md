---
name: defining-tdd
description: Aplica un flujo TDD estricto (RED → GREEN → REFACTOR) para implementar cualquier funcionalidad de forma incremental y respaldada por tests. Usar cuando el usuario quiera implementar una funcionalidad con metodología TDD.
disable-model-invocation: true
user-invocable: true
allowed-tools: Read, Grep, Glob, Bash, Write, Edit
---

Aplica un flujo TDD (Test-Driven Development) consistente para implementar la funcionalidad que el usuario describa. Sigue este proceso estricto en orden:

## Fase 1: Entender el requisito

1. Lee los archivos relevantes del repositorio para entender el contexto.
2. Si el usuario no ha especificado claramente qué funcionalidad implementar, pregúntale antes de continuar.
3. Define en una lista concisa los comportamientos esperados (casos de uso).

## Fase 2: RED — Escribir tests que fallen

4. Crea los archivos de test necesarios siguiendo la convención del proyecto.
5. Escribe tests unitarios que cubran:
   - El caso feliz (happy path)
   - Casos límite (edge cases)
   - Entradas inválidas o errores esperados
6. Ejecuta los tests y **confirma que todos fallan**. Si alguno pasa, revisa — el test no está probando algo nuevo.
7. Muestra al usuario los tests y los resultados de la ejecución.

## Fase 3: GREEN — Implementar el código mínimo

8. Escribe el código mínimo necesario para que **todos los tests pasen**. Nada más.
9. No optimices, no abstraigas, no refactorices. Solo haz que los tests pasen.
10. Ejecuta los tests y **confirma que todos pasan**.
11. Si algún test falla, corrige el código (no el test) hasta que pasen todos.

## Fase 4: REFACTOR — Limpiar sin romper

12. Revisa el código implementado y mejora:
    - Elimina duplicación
    - Mejora nombres de variables y funciones
    - Simplifica lógica si es posible
13. Ejecuta los tests después de cada cambio de refactor para asegurar que siguen pasando.
14. No añadas funcionalidad nueva en esta fase.

## Fase 5: Reporte

15. Muestra un resumen final con:
    - Tests escritos (nombre y qué validan)
    - Código implementado (archivos creados/modificados)
    - Resultado final de los tests
    - Observaciones o deuda técnica detectada

## Reglas

- Nunca escribas código de producción sin un test que lo respalde.
- Nunca modifiques un test para que pase — modifica el código.
- Los ciclos RED → GREEN → REFACTOR deben ser pequeños e incrementales.
- Usa el framework de testing que ya exista en el proyecto. Si no hay ninguno, pregunta al usuario cuál prefiere antes de instalar uno.
- Responde siempre en español.
