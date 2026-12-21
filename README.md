# AspectClient Website

Premium monochrome website for AspectClient (Minecraft 1.21.11).

## Development

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Supabase environment

Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in the hosting environment. Never expose a service-role key in the browser. Database policies and protected admin roles must be configured before enabling account management.

## Deployment

Render static site: build command `npm ci && npm run build`, publish directory `dist`.
