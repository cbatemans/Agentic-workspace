# Flujo Claude + Copilot

## Objetivo
Repartir el trabajo entre Copilot (ve el correo, el calendario y las carpetas corporativas de Carlos) y Claude (piensa y construye), para ganar tiempo sin sacar información sensible de la empresa.

## Qué necesita
- La tarea concreta de Carlos.
- Un resumen filtrado de Copilot, si la tarea depende de correos o documentos internos.
- Las plantillas y criterios de Carlos (semáforo, formatos de la empresa).

## Pasos
1. **Recoger (Copilot).** Si hacen falta datos internos, dar a Carlos el prompt para Copilot. Por ejemplo: "Busca en mi correo y carpetas todo sobre [tema] y resúmelo con fechas, decisiones y pendientes."
2. **Filtrar (Carlos).** Carlos pega el resumen en Claude y quita lo que no deba salir de la empresa: presupuestos exactos, datos personales, material marcado "no compartir".
3. **Construir (Claude).** Claude estructura, redacta o diseña. Usa € y $ sin mezclarlos (pregunta si hay duda), las plantillas existentes de la empresa y sin "vosotros" en textos en nombre de Carlos.
4. **Entregar (Copilot).** Claude termina diciendo en una línea qué hace Copilot: guardar el archivo en su carpeta, preparar el email con adjuntos, agendar el seguimiento.
5. **Cerrar.** Claude pregunta si lo trabajado se guarda como aprendizaje o directiva.

## Resultado esperado
Un entregable listo para que Copilot lo guarde o envíe, y una línea clara de qué hacer después.

## Si algo falla
- Si Copilot no encuentra los datos, pedir a Carlos que los pegue a mano.
- Si el resumen trae algo sensible, avisarlo y no usarlo.
- Si faltan datos para una cifra, preguntar en lugar de suponer.

## Prompts base para Copilot
- Resumen matinal: "Resume mis correos de ayer por marca, con lo urgente primero y lo que espera mi respuesta."
- Antes de una reunión: "Dame un briefing de [cliente/agencia] con el historial de correos y documentos relacionados."
- Después de una reunión: "Sácame las acciones y decisiones de la transcripción de Teams."
- Recopilar un tema: "Busca todo lo relativo a [proyecto] y resúmelo con fechas, decisiones y pendientes."
