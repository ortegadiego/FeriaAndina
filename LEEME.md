# Feria Andina · proyecto base de la clase 4

Reglas del negocio con sus pruebas, y el mismo pipeline que corre GitHub en cada pull request.

## Cómo se usa

Abrí una terminal en esta carpeta y corré, en este orden:

```text
npm ci
npm run lint
npm test
```

- `npm ci` instala las dependencias.
- `npm run lint` revisa los tipos.
- `npm test` corre las pruebas.

Son los mismos tres pasos de `.github/workflows/ci.yml`. Si alguno falla, en GitHub el PR queda en rojo.

## Qué hay

- `src/`: las reglas del negocio y sus pruebas (`*.test.ts`).
- `AGENTS.md`: las reglas del proyecto para la IA.
- `.agents/skills/describir-pr/`: una skill para pedirle a la IA la descripción de un PR.

## Qué hacer

Seguí la consigna de la diapositiva y de `review-y-pipeline.md`.
