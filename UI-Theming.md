# Basic UI Theming Guidelines

Subject to change, and pending review by @LaShawn

We welcome suggestions, especially from UI/UX designers

### Goals
- Provide a consistent and easy-to-use interface
- Meet WCAG AA Readability, be accessible for various users
- Be responsive (work on mobile, tablet, desktop)
- Work smoothly with Developer process (e.g we don't need our site to be perfect, but we do want to ensure it's friendly for users)


## Material Design

In general we use [Material Design](https://material.io/design) via the Vuetify Framework version 1.5:

- [Vuetify API Components](https://v15.vuetifyjs.com/en/components/api-explorer)
- [Breakpoints for responsive design](https://v15.vuetifyjs.com/en/framework/breakpoints)
- [Grid System](https://v15.vuetifyjs.com/en/framework/grid)

### Text

- Stick with black or white depending on background 
- Meet WCAG AA Readability:
  - You can use this site to pick colors: https://webaim.org/resources/contrastchecker/
  - Ensure fonts are a readable size

### Adding new icons

Use the MDI icons shown here: https://materialdesignicons.com/

Avoid adding other icon libraries like font-awesome, etc., for consistency and to keep the build size small

### Colors:

Project Color Palette: TBD by @LaShawn, for now, reference the colors she's set in the nuxt config

Please choose colors from the Material Palette: https://v15.vuetifyjs.com/en/framework/colors#material-colors

## Accessibility Checking Tools

- [Chrome Devtools Accessibility](https://developer.chrome.com/docs/devtools/accessibility/reference/)
- [WAVE](https://wave.webaim.org/)
