# Especificación: celulares de Bolivia

## Tarea
Validar y formatear celulares de Bolivia en TypeScript, con tests para casos válidos e inválidos.

## Reglas
- Un celular tiene 8 dígitos y empieza con 6 o 7.
- El prefijo de país `+591` (o `591`) es opcional en la entrada.
- Se permiten espacios y guiones como separadores.
- Formato de salida: `+591 71234567`.
- Una entrada inválida no lanza excepción: devuelve un resultado que lo indique.

## Ejemplos
| Entrada | Resultado |
|---|---|
| `71234567` | `+591 71234567` |
| `+591 6123-4567` | `+591 61234567` |
| `591 71234567` | `+591 71234567` |
| `21234567` | inválido |
| `7123456` | inválido |
| `7123456a` | inválido |
| (vacío) | inválido |
