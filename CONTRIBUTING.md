# Guía de contribución

Gracias por contribuir a react-products. Mantén cada propuesta centrada en un objetivo y explica los cambios en español.

## Antes de empezar

- Revisa las incidencias y pull requests existentes para evitar duplicados.
- Para errores y nuevas funcionalidades, utiliza la plantilla de incidencia correspondiente.
- Comenta primero los cambios grandes para acordar su alcance.
- No incluyas contraseñas, tokens, secretos ni datos personales.

## Preparar el entorno

Utiliza Node.js 22, la misma versión principal que emplea la integración continua.

```sh
npm ci
npm run dev
```

Consulta el README para conocer el funcionamiento de la aplicación y su conexión con el backend.

## Ramas de trabajo

Crea una rama desde `main` actualizada. Usa nombres breves en minúsculas, con guiones y uno de estos prefijos:

- `feature/`: nuevas funcionalidades, por ejemplo `feature/filtro-productos`.
- `fix/`: correcciones, por ejemplo `fix/validacion-precio`.
- `docs/`: documentación, por ejemplo `docs/actualiza-guia`.
- `ci/`: integración continua, por ejemplo `ci/comprobaciones`.
- `chore/`: mantenimiento, por ejemplo `chore/plantillas-github`.

## Mensajes de commit

Sigue Conventional Commits con el formato `tipo: descripción breve` o `tipo(alcance): descripción breve`.

Tipos habituales: `feat`, `fix`, `docs`, `ci`, `chore`, `refactor` y `test`.

Ejemplos:

```text
feat: añade filtro de productos
fix(formulario): valida el precio antes de guardar
docs: aclara los pasos de instalación
```

## Comprobaciones antes de abrir un PR

Ejecuta estos dos comandos y corrige cualquier error antes de abrir el pull request:

```sh
npm run lint
npm run build
```

Prueba manualmente los comportamientos afectados. Si cambias la interfaz, comprueba los estados de carga, error y formulario que correspondan.

## Abrir un pull request

1. Envía tu rama y abre el PR hacia `main`.
2. Usa un título de estilo Conventional Commits y completa la plantilla en español.
3. Explica qué cambia, por qué y cómo comprobarlo; añade capturas si cambia la interfaz.
4. Menciona las incidencias relacionadas y cualquier limitación conocida.
5. Espera a que pasen las comprobaciones automáticas y atiende los comentarios de revisión.

Evita cambios de formato ajenos al objetivo del PR y actualiza la documentación cuando sea necesario.
