# Cómo contribuir a HOLOTA CRM

## Antes de empezar

1. Leé [`ARCHITECTURE.md`](ARCHITECTURE.md) para tener el mapa general.
2. Partí siempre de la `main` actualizada: `git fetch origin && git merge origin/main`.

## Ramas

```
feat/descripcion-corta    # función nueva
fix/descripcion-corta     # arreglo
chore/descripcion-corta   # dependencias, configuración
docs/descripcion-corta    # solo documentación
```

## Commits

Formato `<tipo>: <descripción>`, con tipos `feat`, `fix`, `refactor`, `docs`, `test`, `chore` o `perf`.

## Cambios de base de datos

Todo cambio de esquema va en tres lugares a la vez:

1. Un archivo nuevo en `supabase/migrations/` con el formato `<timestamp>_<NNNN>_<slug>.sql`.
2. Una línea en `supabase/migrations/MANIFEST.md`.
3. Un bloque idempotente al final de `supabase/baseline.sql`, que es lo que aplica el instalador.

## Antes de abrir un PR

```bash
pnpm typecheck
pnpm lint
pnpm test:unit
pnpm test:db     # si tocaste esquema, RLS o permisos
```

## Seguridad

Si encontrás una vulnerabilidad, reportala por el [aviso privado de GitHub](https://github.com/HOLORTA/holota-crm/security/advisories/new) y no en un issue público.
