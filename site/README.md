# Kaind Sounds website

This public repository contains only the compiled static site files for https://kaindsounds.com. The editable source remains in the Kaind Sounds Replit workspace.

## Publishing updates from Replit

1. Edit and preview the portfolio in Replit.
2. Build it with PORT=20010 BASE_PATH=/ pnpm --filter @workspace/kaind-sounds run build.
3. Replace the contents of the site/ directory with artifacts/kaind-sounds/dist/public.
4. Commit and push the updated site/ files to main.
5. GitHub Actions publishes the update automatically.

GitHub Pages serves the public website; do not put secrets or private files in this repository.
