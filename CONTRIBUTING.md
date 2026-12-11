# Contributing to Texas Grid Watch

Thanks for helping. This is a small educational project, so the bar is simple: keep it clear, tested and honest.

## Set up

Requires Node.js 22 (see `.nvmrc`).

```bash
npm install
npm run dev
```

Without an EIA key the app runs on labeled sample data. For live data, copy `.env.example` to `.env.local` and add a free key from <https://www.eia.gov/opendata/register.php>.

## Before you open a pull request

```bash
npm run typecheck
npm run lint
npm test
npm run build
```

CI runs the same four commands. A pull request needs all of them green.

## Guidelines

- **Calculations live in `src/lib/analysis`** as pure functions with unit tests. New aggregations need tests with values you can check by hand.
- **Mind units and time zones.** Hourly EIA values are MWh per hour (equal to average MW). EIA timestamps are UTC; group by Central Time with the helpers in `src/lib/time.ts`.
- **Keep TypeScript strict.** No `any`, no unused code, and comments only where they explain a reason.
- **No claims the data does not support.** Describe what the numbers show. Outside facts need a source link; if a number cannot be verified, leave it out.
- **No fabricated data.** Numbers shown to users must be real EIA data or clearly labeled as sample data.
- **Never commit API keys.** The EIA key is read only on the server.
- **Accessibility counts.** New controls need labels, keyboard support, a visible focus state, and a tap target of about 44px. Charts need a text summary.
- **Follow the design direction** in `DESIGN.md`, and use the fuel colors in `src/lib/fuels.ts` on every chart.

## Commits and pull requests

- Write commit messages that say what changed and why, in the imperative mood ("Add winter peak chart").
- Keep pull requests focused on one change, and describe how you checked it.
- For larger changes, open an issue first so we can agree on the approach.

## Good first contributions

- A CSV download for each chart's data
- A spring and fall option for the daily patterns season toggle
- Component tests for the files in `src/components`
