# doc_scripts

Documentación de mis scripts sueltos y de los proyectos, vista desde dentro: qué hace cada pieza y cómo encajan.

La documentación general, para instalar y usar cada proyecto, está en [docs](https://volteret4.github.io/docs/).

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/otras/)

## Instalación

Necesitas [Hugo](https://gohugo.io/) en su edición extendida. El tema es un submódulo.

```bash
git clone --recurse-submodules https://github.com/volteret4/doc_scripts.git && cd doc_scripts
```

```bash
hugo server
```

Se abre en <http://localhost:1313> (con la ruta que tenga `baseURL`).

## Uso

**Versión pública:** <https://volteret4.github.io/doc_scripts/>.

- [Scripts](https://volteret4.github.io/doc_scripts/scripts/): utilidades, menús, atajos y herramientas del sistema.
- [Proyectos](https://volteret4.github.io/doc_scripts/proyectos/): aplicaciones y bots.

Cada página es un Markdown en `content/`. Al subir a `main`, GitHub Actions publica la web.
