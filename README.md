# Contabilidad DIY

A monthly bookkeeping calculator for a Spanish Sociedad Limitada or autónomo, with:

- **Tax inputs / Tax results**: works out Modelos 303, 111, 115, 130, 202 and 349, estimates the year-end Modelo 200 or 100, the 390/190/180/347 summaries, and lists the filing dates.
- **Business inputs / Dashboard**: P&L, EBITDA, adjusted EBITDA, free cash flow, CAC, LTV, churn, working capital, a PE-style checklist and a valuation snapshot.

Everything runs in the browser and is a single file (`index.html`). Nothing is sent to a server.

## Your data

Numbers are saved in the browser's local storage, **on that device and browser only**. Anyone who opens the link starts with empty books and only ever sees their own figures.

- Use **Setup → Download backup** after each month. Clearing browser data or switching device loses everything not backed up.
- **Setup → Restore from backup** loads a backup file on any device.

## Publish on GitHub Pages

1. Create a repository and upload `index.html` and this `README.md` to the main branch.
2. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then save.
3. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.

## Caveats

Tax rates and Social Security brackets are for 2026–2027 and are editable in Setup. Figures are estimates for preparing your returns, not tax advice; check each box on the AEAT form when you file.
