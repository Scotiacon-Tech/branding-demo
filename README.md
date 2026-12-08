# Branding demo

Static pages showing how a site that is not part of Graze takes on an
organisation's look from the auth service's `/embed/organisation.js`: the
same code the auth service's own pages use, so the organisation looks the
same everywhere.

- `minimal.html`: the smallest working page (favicon, background, logo, name).
- `index.html`: the full example. It adds the organisation's colours for light
  and dark mode as CSS custom properties, its seasonal effects, the site's own
  fallback background, and a report of what the auth service answered.

## Running it

Serve the folder with any static server, for example:

```
npx serve .
python -m http.server 8080
```

With the Graze dev stack running (`scripts\all.ps1`), the auth service's pages
are on `http://localhost:3001`, which the pages use by default. Two query
parameters change that (`index.html` only):

- `?auth=https://auth.example.org` names another auth service.
- `?domain=north.localhost:5173` previews the organisation that has that
  domain, for a page served from a host that is no organisation's, such as
  `localhost`.

For example: `http://localhost:8080/?domain=north.localhost:5173`.

Give the auth service's `https://` address, not `http://`. The `http://`
address answers with a redirect to `https://` that has no CORS headers, and
the browser stops there, so the organisation never loads.

With no organisation found, the page keeps its own look, or shows the system
site's look if one is set in the auth dashboard.

## On a real site

1. In the auth dashboard, add the site's host (for example
   `www.north.example.org`) to the organisation's domains. The auth service
   then recognises the page from its `Origin`, and no `domain` is needed.
2. Load the script from the auth service and call `apply`:

   ```html
   <body class="bg-image">
     ...
     <script src="https://auth.example.org/embed/organisation.js"></script>
     <script>
       GrazeOrganisation.apply({ issuer: 'https://auth.example.org' })
         .then(function (o) { /* o is undefined when no organisation matched */ });
     </script>
   </body>
   ```

### Options to `apply`

| Option | Default | What it does |
|---|---|---|
| `issuer` | (required) | The auth service's address. |
| `domain` | the page's host | The domain to look the organisation up by. |
| `layer` | `.bg-image` | A CSS selector for the elements that show the background. |
| `theme` | none | A Vuetify theme, or an object of the same shape, to receive the colours. |
| `css` | `true` | Add the organisation's stylesheet. It was written for its registration site, so turn it off if it clashes with yours. |
| `html` | `false` | Run the organisation's own HTML and scripts on the page. Leave it off on any page where a signed-in session could reach beyond that organisation. |
| `root` | `<html>` | Where the background's CSS variables are set. |

### What it resolves to

The organisation (`Name`, `RegTitle`, `Slug`, `HasLogo`, `HasFavicon`,
`Branding`, ...), plus:

- `LogoURL`: the logo's address, or `''` when it has none.
- `BackgroundShown`: a promise of whether the organisation's picture is shown.
  Set your own fallback (`--org-background-default` on the layer) only when it
  resolves `false`, so the fallback is never downloaded just to be covered.
- `Stop()`: ends the background's timers and effects.

### Colours without Vuetify

The script writes the colours into a Vuetify theme. A site without Vuetify
passes an object of the same shape and reads it back afterwards:

```js
var palette = { themes: { value: { light: { colors: {} }, dark: { colors: {} } } } };
GrazeOrganisation.apply({ issuer: AUTH, theme: palette }).then(function () {
  // palette.themes.value.light.colors is now e.g.
  // { primary: '#7B1FA2', 'on-primary': '#FFFFFF', ... }, holding only the
  // colours the organisation has set.
});
```

`index.html` turns these into `--org-light-*` and `--org-dark-*` custom
properties, which its stylesheet uses with the site's own colours as the
fallback.

### Dark mode and effects

- The background is dimmed in dark mode under the class `v-theme--dark`
  (Vuetify's name), on the layer or any element around it. A site's dark mode
  puts that class on `<html>`.
- Seasonal effects (snow, confetti, fireworks) are drawn behind the page in
  the first element with the class `v-application`. Without one there are no
  effects, so `index.html` puts both classes on its wrapper:
  `<div class="v-application bg-image">`. Effects are skipped for people who
  ask for reduced motion.
