# Apitory Agent Skills (español)

Piezas pequeñas que hacen a tu IA un poco más inteligente en una tarea. No contienen programas peligrosos ni instrucciones para enviar tu información a ningún sitio. Si no estás seguro, pide a tu IA que lea una antes de instalarla y compruebe que es segura. ¡Disfruta tu vida con IA!

Herramientas para mejorar tu trabajo junto con tu IA. El trabajo lo hace tu IA; estas piezas le enseñan cómo hacerlo.

[English README](README.md)

## Limpio por diseño

- **Solo Markdown.** Sin scripts ni código ejecutable. Los únicos comandos sugeridos son listados de solo lectura.
- **Sin telemetría ni envío de datos.** Ninguna instrucción envía tus datos a Apitory ni a ningún otro sitio (salvo una acción externa que confirmes explícitamente). Al leer una fuente — una búsqueda, una página, un listado — esa consulta llega al servicio correspondiente.
- **Credenciales intactas.** Ninguna instrucción lee, pide, guarda ni escribe credenciales. Ante un muro de acceso, la skill se detiene y lo informa.
- **Solo lectura por defecto.** Borrar, fusionar, enviar, presentar o pagar siempre requiere confirmación humana explícita primero.
- **Licencia y fuentes declaradas.** Todo MIT. Si una skill se inspiró en otra, la fuente y su licencia se citan en una línea.
- **Pequeñas a propósito.** Una tarea por skill, máximo 80 líneas. Lo bastante cortas para leerlas enteras antes de confiar.

## Instalación

```bash
npx skills add Apitory/agent-skills
```

```bash
cp -r skills/no-failure-loop ~/.claude/skills/
cp -r skills/no-failure-loop ~/.codex/skills/
```

## Lista de skills

La lista completa está en el [README en inglés](README.md).

## Licencia

[MIT](LICENSE) — [Apitory](https://apitory.com)
