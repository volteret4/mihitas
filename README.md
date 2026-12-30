# mihitas

Notas y recetas cortas de Linux y terminal: comandos que se olvidan y cómo se arreglaron las cosas.

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/mihitas/)

## Instalación

Necesitas [Hugo](https://gohugo.io/) en su edición extendida. El tema es un submódulo.

```bash
git clone --recurse-submodules https://github.com/volteret4/mihitas.git && cd mihitas
```

```bash
hugo server
```

Se abre en <http://localhost:1313> (con la ruta que tenga `baseURL`).

## Uso

**Versión pública:** <https://volteret4.github.io/mihitas/>.

Cada nota es un Markdown en `content/posts/`. Al subir a `main`, GitHub Actions publica la web.

```bash
hugo new posts/mi-nota.md
```
