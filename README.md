# HOLOTA CRM

CRM de ventas y atención por WhatsApp con agentes de IA. Se instala en tu propio servidor: sin mensualidad y con los datos de tu lado.

Basado en [DeskcommCRM](https://github.com/melgarafael/DeskcommCRM), de Rafael Melgaço, bajo licencia MIT. El aviso de copyright original está en [LICENSE](LICENSE).

## Qué trae

- Bandeja de WhatsApp (WAHA o el canal oficial de Meta) compartida entre agentes humanos y agentes de IA.
- Agentes de IA que atienden, califican y mueven leads en el embudo, con base de conocimiento por organización.
- Embudo de ventas tipo kanban, contactos, tareas, agenda, campañas y follow-ups automáticos.
- Varias organizaciones en una misma instalación, con aislamiento por RLS en Postgres.
- API REST en `/api/v1/` y servidor MCP.

## Stack

Next.js 16, React 19, TypeScript, Tailwind 4, Supabase (Postgres, Auth, Storage, Realtime), WAHA, Redis y Docker.

## Instalar en un servidor (VPS)

Necesitás:

| Qué | Detalle |
|---|---|
| VPS con Docker | 4 GB de RAM recomendados. Si no tiene Docker, el instalador lo instala |
| Dominio | Un registro A apuntando a la IP del servidor |
| Base de datos | Un proyecto en [supabase.com](https://supabase.com) (sirve el plan gratis) |
| IA | Una clave de OpenRouter, Anthropic u OpenAI |
| WhatsApp | El número que vas a usar; se conecta por QR desde el onboarding |

Dentro del servidor:

```bash
git clone https://github.com/HOLORTA/holota-crm.git
cd holota-crm
bash hostgator-setup-kit/install.sh
```

El instalador pregunta el dominio, las claves y la contraseña del admin, valida cada respuesta, aplica el esquema (`supabase/baseline.sql`), crea el primer admin y levanta todo con HTTPS. Se puede volver a correr sin romper nada.

Detalle paso a paso y errores comunes: [`hostgator-setup-kit/README.md`](hostgator-setup-kit/README.md) y [`docs/runbooks/`](docs/runbooks/).

## Actualizar

Cuando hay versión nueva, el menú lateral muestra "Nueva versión" al dueño del servidor. Desde **Configuración → Actualización** se hace backup de la base y se actualiza sin entrar por SSH. Si la versión nueva falla, vuelve sola a la anterior.

## Desarrollo local

```bash
git clone https://github.com/HOLORTA/holota-crm.git
cd holota-crm
corepack enable
pnpm install
cp .env.example .env.local   # completar con tus claves
docker compose up -d         # WAHA local (opcional)
psql "$SUPABASE_DB_URL" -v ON_ERROR_STOP=1 -f supabase/baseline.sql
pnpm dev                     # http://localhost:3000
```

Usá `supabase/baseline.sql` para crear el esquema, no las migraciones sueltas: la cadena de migraciones no arranca desde cero. En un proyecto nuevo de Supabase habilitá antes las extensiones `vector`, `citext` y `pg_trgm`. La guía completa de integraciones está en [`docs/SETUP.md`](docs/SETUP.md).

## Tests

```bash
pnpm typecheck
pnpm lint
pnpm test:unit
pnpm test:db     # necesita Docker
pnpm test:e2e    # necesita el servidor levantado
```

## Licencia

MIT. Ver [LICENSE](LICENSE).
