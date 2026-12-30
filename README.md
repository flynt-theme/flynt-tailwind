# Flynt for Tailwind CSS v4 and shadcn/ui

Warm tones. Zero visual noise. - [Flynt](https://flynt-theme.github.io/flynt) for [Tailwind CSS v4](https://tailwindcss.com) and [shadcn/ui](https://ui.shadcn.com).


![Flynt dark and light](assets/screenshot.png)
## Usage

Copy `flynt.css` into your project and import it after Tailwind in your main stylesheet:

```css
@import "tailwindcss";
@import "./flynt.css";
```

Light mode is active by default on `:root`. Toggle dark mode by adding `.dark` or `data-theme="dark"` to `<html>` (or any subtree):

```html
<html class="dark">
<!-- or -->
<html data-theme="dark">
```

### Palette utilities

All 10 Flynt accents (`ember`, `clay`, `amber`, `moss`, `fern`, `teal`, `delft`, `iris`, `plum`, `rose`) are available across all 13 shade stops (`50`, `100`, `150`, `200`, `300`, `400`, `500`, `600`, `700`, `800`, `850`, `900`, `950`), alongside adaptive base tokens (`flynt-bg` through `flynt-bg-5`, `flynt-tx` through `flynt-tx-5`, and `flynt-amber`, etc.):

```html
<div class="bg-flynt-bg text-flynt-tx border border-flynt-bg-4">
  <span class="text-amber-400">Accent</span>
  <span class="text-teal-500">Status</span>
</div>
```

### shadcn/ui

`flynt.css` maps all standard shadcn/ui semantic variables (`--background`, `--foreground`, `--card`, `--popover`, `--primary`, `--secondary`, `--muted`, `--accent`, `--destructive`, `--border`, `--input`, `--ring`, and `--chart-1` through `--chart-5`) and registers them in `@theme inline`:

```tsx
<div className="bg-card text-card-foreground border border-border rounded-lg p-6">
  <h2 className="text-foreground font-semibold">Flynt</h2>
  <p className="text-muted-foreground">Warm tones. Zero visual noise.</p>
  <button className="mt-4 bg-primary text-primary-foreground px-4 py-2 rounded-md">
    Continue
  </button>
</div>
```

## Building from source

`flynt.css` is generated from [`flynt.css.tmpl`](flynt.css.tmpl) using [strike](https://github.com/flynt-theme/strike).

```sh
brew tap flynt-theme/tap && brew install strike
strike build flynt.css.tmpl --combined --out .
```

## License

MIT - [Flynt Theme](https://github.com/flynt-theme)
