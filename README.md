# Zahnarzt Kirchlindach

Website der Zahnarztpraxis Kirchlindach – Ruby on Rails (7.1) mit TailwindCSS,
PostgreSQL und Docker. Aufbau identisch zu `garage_hofwil` (Dev-Container mit
eigenem User, Git und Claude Code im Container).

## Tech-Stack

- Ruby 3.4.4 / Rails 7.1
- PostgreSQL 15
- TailwindCSS (tailwindcss-rails, v4 `@theme`)
- Hotwire (Turbo + Stimulus), Importmaps

## Entwicklung

### Variante A – Dev-Container (VS Code)

`.devcontainer/` öffnen → Container erstellt User `vscode`, installiert Ruby,
GitHub CLI, Postgres-Client und Claude Code. Danach im Container:

```bash
bin/dev        # Rails-Server + Tailwind-Watch (Port 3000 -> Host 3003)
```

### Variante B – docker-compose

```bash
docker compose up --build
# App: http://localhost:3003
```

## Ports

| Dienst   | Container | Host |
|----------|-----------|------|
| Rails    | 3000      | 3003 |
| Postgres | 5432      | 5434 |

(garage_hofwil belegt 3002/5433 – dieses Projekt läuft parallel.)

## Seiten

`/` Start · `/leistungen` · `/team` · `/kontakt`

Aktuell Platzhalter-Inhalte – noch mit echten Praxis-Inhalten zu füllen.
