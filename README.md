# Hephaestus, cliente web

Interfaz web de Hephaestus, el generador de flujos de CI/CD para GitHub Actions.

| | |
|---|---|
| Trabajo de grado | Implementación de una herramienta para automatizar el pipeline de CI/CD en empresas PYME |
| Autor | Juan Felipe Jaramillo Losada |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2025 |
| Repositorios del trabajo | [C21-Hephaestus_client](https://github.com/cardel-trabajos-de-grado/C21-Hephaestus_client) (interfaz web), [C21-Hephaestus](https://github.com/cardel-trabajos-de-grado/C21-Hephaestus) (servidor) |
| Repositorio original | [JuanFelipeJaramillo20/Hephaestus_client](https://github.com/JuanFelipeJaramillo20/Hephaestus_client) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C21-hephaestus-web/ |

## De qué trata

El trabajo automatiza la escritura de flujos de CI/CD para pequeñas y medianas empresas. En esta aplicación el usuario llena un formulario, recibe el archivo YAML con su documentación y consulta los archivos que generó antes. La generación ocurre en el servidor, cuyo README explica las plantillas, la API y los resultados de la evaluación.

## Cómo funciona

| Ruta | Pantalla |
|---|---|
| `/` | Presentación de la herramienta |
| `/generate` | Formulario, vista del YAML, documentación e historial |
| `/login`, `/register` | Inicio de sesión y registro |
| `/features`, `/pricing` | Características y precios |
| `/support` | Mensaje de soporte |

El formulario de `/generate` pide el nombre del flujo, los eventos que lo disparan, las ramas, la herramienta de construcción (Maven o Gradle), la ruta del proyecto, la nube y el tipo de despliegue, que cambia según la nube. El YAML se puede copiar o descargar. La documentación se muestra como Markdown y el historial aparece de a cinco archivos.

La interfaz está en español e inglés. El idioma activo viaja en la petición, y el servidor redacta la documentación en ese idioma.

## Tecnologías

React 18 con TypeScript, Vite 5, Mantine 7.14.2, React Router 6 y react-markdown. El proyecto partió de la plantilla Mantine Vite, de donde vienen la configuración de Storybook, Vitest, ESLint y Stylelint y el componente `Welcome`.

## Estructura del repositorio

```
src/
  pages/          una página por ruta
  components/     formulario, historial, encabezado, pie y demás piezas
  translations/   textos en español e inglés
  context/        idioma activo
  Router.tsx      rutas de la aplicación
```

## Cómo ejecutarlo

Los pasos salen del código y no se volvieron a probar. Se necesita Node 22.11.0 (`.nvmrc`), Yarn y el [servidor](https://github.com/cardel-trabajos-de-grado/C21-Hephaestus) en `http://localhost:8080`, dirección que está escrita en el código.

```bash
yarn install
yarn dev
```

| Orden | Qué hace |
|---|---|
| `yarn build` | Revisa los tipos y compila para producción |
| `yarn preview` | Sirve la versión compilada |
| `yarn test` | Corre tipos, formato, lint, Vitest y compilación |
| `yarn storybook` | Abre Storybook en el puerto 6006 |

## Limitaciones

- Aunque se puede entrar a `/generate` sin iniciar sesión, la página no envía la petición si falta el token.
- El formulario ofrece SonarQube como análisis estático, y el documento del trabajo lo describe como parte del flujo. La petición que define el servidor no tiene ese campo y el YAML no lo incluye.
- La única prueba es la del componente `Welcome` de la plantilla.

## Licencia

El repositorio no declara licencia.
