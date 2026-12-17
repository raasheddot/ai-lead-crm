# AI Lead CRM

A tiny, open-source lead CRM in a single HTML file, made for small sales teams and real-estate agents who get leads from social ads and follow up on WhatsApp.

No server, no sign-up, no build step. Open `index.html` in a browser and start adding leads.

## Features

- **Pipeline board**: New → Contacted → Qualified → Viewing → Won / Lost, with drag and drop.
- **Search** across every lead field.
- **CSV import / export**: bring in leads from an ad platform export or a spreadsheet, and take them out again.
- **AI lead scoring** (optional): rates buying intent from 1 to 10 with a one-line reason.
- **AI follow-up drafts** (optional): writes a short WhatsApp follow-up in the language that fits the lead's country.
- **Private by default**: data lives in your browser's localStorage. Your AI key is stored only in your browser and sent only to the API URL you set.

## Getting started

1. Download `index.html` (or clone this repo).
2. Open it in any modern browser.
3. Optional: click **AI settings** and add an OpenAI-compatible API key, endpoint and model.

### CSV format

The first row is the header. Recognised columns (case-insensitive):

```
name,phone,email,country,source,budget,stage,notes,score
```

Unknown stages are imported as `New`.

## Limitations

- Data is stored per browser; clearing site data deletes it. Export CSV regularly as a backup.
- Single user, no sync between devices (yet).

## Roadmap

- Arabic interface and RTL layout
- Reminders for follow-ups
- Optional sync backend

## Contributing

Issues and pull requests are welcome.

## License

MIT, see [LICENSE](LICENSE).
