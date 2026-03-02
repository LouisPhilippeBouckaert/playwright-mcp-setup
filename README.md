# Playwright MCP voor Claude Code

Handleiding om de [Playwright MCP server](https://github.com/anthropics/playwright-mcp) te configureren in Claude Code. Hiermee kan Claude Code een browser aansturen: websites openen, formulieren invullen, screenshots maken, etc.

## Vereisten

- [Node.js](https://nodejs.org/) v18 of hoger (inclusief `npm` en `npx`)
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) geinstalleerd en ingelogd

## Installatie

### Stap 1: Playwright MCP toevoegen aan Claude Code

Open een terminal en voer het volgende commando uit:

**Windows:**
```bash
claude mcp add playwright -- npx.cmd @playwright/mcp@latest
```

**macOS / Linux:**
```bash
claude mcp add playwright -- npx @playwright/mcp@latest
```

> **Let op:** Op Windows moet je `npx.cmd` gebruiken in plaats van `npx`. Dit is nodig omdat Claude Code de MCP servers buiten een shell context start en `.cmd` wrappers niet automatisch herkent.

### Stap 2: Claude Code herstarten

Sluit Claude Code volledig af en start het opnieuw. Bij het opstarten wordt de Playwright MCP server automatisch geladen.

### Stap 3: Controleren

In Claude Code kun je controleren of de MCP server actief is via:

```
/mcp
```

Je zou `playwright` moeten zien in de lijst met actieve servers.

## Wat kan Playwright MCP?

Zodra de MCP server actief is, kan Claude Code:

- **Navigeren** - websites openen en links volgen
- **Formulieren invullen** - tekstvelden, dropdowns, checkboxen
- **Klikken** - knoppen, links en andere elementen
- **Screenshots maken** - van de hele pagina of specifieke elementen
- **Pagina-inhoud lezen** - accessibility snapshots van de pagina
- **JavaScript uitvoeren** - op de pagina
- **Bestanden uploaden** - via file inputs
- **Tabs beheren** - openen, sluiten, schakelen

## Configuratie (optioneel)

De Playwright MCP server ondersteunt extra opties. Je kunt deze toevoegen via de `args` in je configuratie:

| Optie | Beschrijving |
|---|---|
| `--browser chrome` | Gebruik Chrome in plaats van de standaard browser |
| `--headless` | Draai de browser zonder venster (headless mode) |
| `--viewport-size 1280x720` | Stel de viewport grootte in |
| `--device "iPhone 15"` | Emuleer een specifiek apparaat |
| `--ignore-https-errors` | Negeer HTTPS certificaat fouten |

Voorbeeld met opties:

**Windows:**
```bash
claude mcp add playwright -- npx.cmd @playwright/mcp@latest --browser chrome --headless
```

**macOS / Linux:**
```bash
claude mcp add playwright -- npx @playwright/mcp@latest --browser chrome --headless
```

## Handmatige configuratie

Als alternatief kun je de configuratie handmatig toevoegen aan `.claude.json` in je home directory:

```json
{
  "mcpServers": {
    "playwright": {
      "type": "stdio",
      "command": "npx.cmd",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

> Vervang `npx.cmd` door `npx` op macOS/Linux.

## Troubleshooting

### MCP server laadt niet na herstart

1. Controleer of Node.js correct is geinstalleerd: `node -v`
2. Test of het commando handmatig werkt: `npx @playwright/mcp@latest --help`
3. Op Windows: zorg dat je `npx.cmd` gebruikt, niet `npx`
4. Verwijder en voeg opnieuw toe:
   ```bash
   claude mcp remove playwright
   claude mcp add playwright -- npx.cmd @playwright/mcp@latest
   ```

### Browser opent niet

Playwright installeert standaard zijn eigen browsers. Als je een foutmelding krijgt, installeer de browsers handmatig:

```bash
npx playwright install
```

## Links

- [Playwright MCP GitHub](https://github.com/anthropics/playwright-mcp)
- [Claude Code documentatie](https://docs.anthropic.com/en/docs/claude-code)
- [Playwright documentatie](https://playwright.dev/)
