# Resultados oficiales

Las predicciones de cada visitante se guardan en su navegador. Para desbloquear
las fases siguientes para todos, actualiza `results.json` con los resultados
reales y publica los cambios del sitio.

Añade cada partido usando su ID como clave y los puntos de los equipos `a` y
`b` como números enteros entre 0 y 15. Por ejemplo:

```json
{
  "day1-A-flama-tordos": { "a": 3, "b": 1 },
  "day1-A-flama-fabrica": { "a": 2, "b": 4 },
  "day1-A-tordos-fabrica": { "a": 5, "b": 3 }
}
```

Los IDs de la primera fase siguen el formato `day1-<grupo>-<equipo-a>-<equipo-b>`.
Los partidos del Día 2 usan `day2-<grupo>-<equipo-a>-<equipo-b>`; los equipos de
esos grupos se determinan automáticamente por la clasificación real del Día 1.
Publica los nueve resultados de cada fase para desbloquear la siguiente. En
finales, usa `final-semi-1` y `final-semi-2` para determinar los equipos de la
final y del partido por el tercer puesto.

Los empates no son válidos: cada resultado debe definir un ganador.
