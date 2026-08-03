# Taller 1 — Estructuras Secuenciales: Calculadora de Materiales

## Enunciado

Un maestro de obra necesita calcular cuántos ladrillos requiere para levantar una pared, y cuánto le costará.

Escribe un programa en Java que:

1. Lea el **alto** de la pared en metros (número decimal).
2. Lea el **ancho** de la pared en metros (número decimal).
3. Lea el **precio unitario** del ladrillo (número entero).
4. Calcule:
   - **Área total** = alto × ancho (en m²).
   - **Ladrillos necesarios** = área total × 45 (asume 45 ladrillos por m²).
   - **Inversión total** = ladrillos necesarios (redondeados hacia arriba) × precio unitario.
5. Imprima el resumen exactamente con las etiquetas que se muestran en `Main.java`.

Este es el mismo ejercicio que vimos en la Sesión 9 — aquí lo vas a resolver tú desde cero.

## Qué debes entregar

Completa los `TODO` en `Main.java` y haz `git push` a tu repositorio de la tarea. No necesitas instalar nada adicional: GitHub Actions compila y corrige tu código automáticamente cada vez que subes cambios.

## Cómo te van a evaluar

Cada vez que hagas `push`, un robot (GitHub Actions) va a:

1. Compilar tu `Main.java`.
2. Ejecutarlo con 3 casos de prueba distintos (valores de alto, ancho y precio que tú no ves de antemano).
3. Comparar la salida de tu programa contra el resultado esperado.

Vas a ver un check (pasa) o X (falla) junto a cada uno de los 3 casos en la pestaña **Actions** de tu repositorio. Puedes corregir y volver a subir tantas veces como quieras antes de la fecha de entrega.

## Recomendaciones

- Prueba tu programa localmente antes de subirlo (con NetBeans, VSCode, IntelliJ, BlueJ o cualquier plataforma que estés usando).
- Usa exactamente los nombres de variables y el formato de salida sugerido en `Main.java` — el corrector compara texto, así que un texto distinto (aunque el resultado numérico sea correcto) puede marcar error.
- Si tu resultado da una X pero el número te parece correcto, revisa mayúsculas, espacios y símbolos (como el punto decimal) antes de pedir ayuda.
