# KonradOS CLI

A portfolio built as a terminal. You type commands and get JSON back, and the project list comes live from the GitHub API.

**[Open it](https://konradxmalinowski.github.io/Portfolio/)**. My current portfolio is at [konrad.malinowski.ct8.pl](https://konrad.malinowski.ct8.pl).

```
$ whoami
{
  "name": "Konrad Malinowski",
  "role": "Full-Stack / Agentic AI Engineer",
  "location": "Zduńska Wola, Poland",
  ...
}
```

It uses React 19, TypeScript, Vite 8 and plain CSS, with no UI or state library.

## Commands

Tab completes a command, the up and down arrows go through the history.

| Command | Response |
|---|---|
| `help` | All available commands |
| `whoami` | Developer profile |
| `skills` | Tech stack grouped by category |
| `projects` | GitHub repositories (live data) |
| `get /projects/{name}` | Single project details |
| `get /projects/{name} --open` | Single project details + opens repo in browser |
| `experience` | Work history |
| `education` | Education |
| `awards` | Awards & recognitions |
| `contact` | Contact info |
| `stats` | GitHub aggregate stats (repos, languages, stars) |
| `health` | Application and GitHub API status check |
| `theme` | List available themes |
| `theme <name>` | Switch appearance |
| `clear` | Clear the terminal |

Themes: `dark`, `light`, `matrix`, `dracula`, `nord`.

## Run it locally

You need Node.js 20 or newer.

```bash
git clone https://github.com/konradxmalinowski/Portfolio.git
cd Portfolio
npm install
npm run dev
```

`npm run build` writes the production version to `dist/`.

## Documentation

[Commands with sample output](docs/COMMANDS.md), [themes](docs/THEMES.md), [architecture](docs/ARCHITECTURE.md), [contributing](docs/CONTRIBUTING.md)

## License

[MIT](LICENSE)
