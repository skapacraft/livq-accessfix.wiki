# LivQ AccessFix

Server-side WCAG 2.2 AA & EAA (European Accessibility Act) remediation for WordPress. LivQ AccessFix intercepts the fully rendered HTML via PHP output buffering and fixes it at the source, before it reaches the browser, instead of patching the DOM client-side like JS overlay widgets do.

- **Plugin**: [livq-accessfix](https://github.com/skapacraft/livq-accessfix), the core plugin. Works on any WordPress site. [Available on WordPress.org](https://wordpress.org/plugins/livq-accessfix/).
- **PA add-on**: [livq-accessfix-pa-italia](https://github.com/skapacraft/livq-accessfix-pa-italia), WCAG 2.2 AA fixes targeted at the **Design Comuni Italia** WordPress theme used by Italian public administrations. Auto-detects the theme and applies five targeted EAA remediations, zero configuration.

## Pages

- [Home](Home) (this page)
- [Home (Italiano)](Home-it)

## License

Both projects are released under GPL-2.0-or-later.
