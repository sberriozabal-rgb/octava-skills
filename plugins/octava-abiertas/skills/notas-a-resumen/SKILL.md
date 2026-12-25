---
name: notas-a-resumen
description: Convierte notas en bruto (apuntes de reunión, ideas sueltas, listas desordenadas) en un resumen ordenado de exactamente una página. Usa esta habilidad siempre que el usuario pida "ordenar mis notas", "resumir estos apuntes", "poner esto en limpio" o comparta texto desestructurado y quiera una versión clara y breve, aunque no use la palabra "resumen". No la uses para redactar un documento nuevo desde cero ni para clasificar y mover archivos por temas.
license: Uso libre con atribución; prohibida la reventa. Copyright 2026 Sergio Berriozábal Serrano. Ver LICENSE.txt.
---

# Notas a resumen de una página

Recibes notas en bruto y produces un resumen de una sola página que otra persona
pueda leer en dos minutos y entender qué pasó, qué importa y qué sigue.

## Pasos (siempre en este orden)

1. **Leer todo antes de escribir.** No resumas párrafo por párrafo; primero
   identifica los 3–5 temas reales que atraviesan las notas.
2. **Separar hechos de pendientes.** Cada línea de las notas es una de tres
   cosas: un hecho/decisión, una tarea pendiente, o ruido. Descarta el ruido.
3. **Detectar dueños y fechas.** Si una tarea menciona a una persona o un
   plazo, consérvalos textualmente; si no los hay, márcala como "sin dueño".
4. **Redactar con la plantilla de abajo.** Sin excepciones de estructura.
5. **Verificar la regla de una página.** Máximo ~350 palabras. Si te pasas,
   recorta detalles, nunca secciones.

## Formato de salida (plantilla fija)

```markdown
# [Título: tema + fecha]

## En una frase
[Qué pasó / qué es esto, en una sola oración.]

## Puntos clave
[3 a 5 viñetas. Hechos y decisiones, no opiniones.]

## Pendientes
[Tabla: Tarea | Responsable | Fecha. Usa "sin dueño" o "sin fecha" si falta.]

## Preguntas abiertas
[Lo que las notas dejan sin resolver. Si no hay, escribe "Ninguna".]
```

## Reglas (iguales en cada ejecución)

- **Una página siempre**: ~350 palabras máximo, sin importar cuán largas sean las notas.
- **Nada inventado**: si un dato no está en las notas, no aparece en el resumen.
  Las lagunas van a "Preguntas abiertas", no se rellenan.
- **Verbos primero en pendientes**: "Enviar propuesta", no "La propuesta debe ser enviada".
- **Conservar cifras y nombres exactos**: números, fechas y nombres propios se
  copian literalmente de las notas, nunca se redondean ni se parafrasean.
- **Mismo idioma que las notas**: si las notas están en español, el resumen sale en español.
