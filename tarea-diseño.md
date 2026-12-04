# Pre tarea (opcional): el diseño

Si querés explorar algo importante que en las clases no vemos en profundidad, antes de la tarea podés armar el diseño de las pantallas. Hay tres niveles:

| Nivel | Qué es |
| --- | --- |
| **Wireframe** | La estructura de cada pantalla, sin colores ni estilo. |
| **Diseño (mockup)** | Cómo se ve de verdad. |
| **Prototipo** | Un diseño navegable. |

Cualquiera de los tres le da a Claude más información que una descripción escrita.

## Opciones

### 1. Imagen en una carpeta (la más básica)

Dibujás en Excalidraw, Figma o Miro, exportás cada pantalla como PNG y la guardás en `docs/design/`. Antes de ejecutar, pedile a Claude que actualice la configuración (`CLAUDE.md` y la rule de frontend) para que sepa que tiene que usar esas imágenes como referencia de cada pantalla.

- Excalidraw: <https://excalidraw.com>
- Figma: <https://www.figma.com>
- Miro: <https://miro.com>

### 2. Wireframes en HTML hechos por Claude (sin herramientas extra)

Pedile a Claude Code que arme cada pantalla como una página HTML estática en `docs/design/`, a partir del manual funcional. Las abrís en el navegador, pedís cambios y, cuando estén bien, quedan como referencia para el frontend.

### 3. MCP de Figma (la que da mejor información)

Claude no ve solo una imagen: lee el contexto del diseño (componentes, variables, datos de layout, contenido de FigJam), genera código a partir de los frames seleccionados y puede escribir en el canvas de Figma para crear o actualizar contenido. El servidor remoto funciona en todos los planes de Figma.

- Instalación: `claude plugin install figma@claude-plugins-official`, reiniciar Claude Code e iniciar sesión desde `/plugin`.
- Guía: <https://help.figma.com/hc/en-us/articles/39888612464151-Claude-and-Figma-Set-up-the-MCP-server>

### 4. MCP de Miro

Sirve para pizarras, flujos de usuario y diagramas. Funciona en todos los planes de Miro, incluso en equipos gratuitos.

- Instalación: `claude plugin install miro@claude-plugins-official`
- Guía: <https://developers.miro.com/docs/mcp-intro>

### 5. MCP de Excalidraw

Bocetos rápidos con estilo dibujado a mano. El MCP oficial de Excalidraw le permite a Claude crear diagramas con estilo dibujado a mano.

- Oficial: <https://claude.com/connectors/excalidraw-app-demo>
- Versión de la comunidad pensada para Claude Code, que guarda el canvas en el repositorio: <https://github.com/yctimlin/mcp_excalidraw>

### 6. Claude Design

Es un producto de Anthropic Labs para crear con Claude trabajo visual como diseños, prototipos, slides y one-pagers. Podés empezar con un prompt, subir imágenes y documentos, o apuntarlo a tu código. Está en beta en los planes Pro, Max, Team y Enterprise.

Para el curso lo más útil es que funciona dentro de Claude Code: le pedís un diseño desde la sesión que ya tenés abierta, en la app de escritorio o en la terminal, o usás `/design` para crear, editar y sincronizar proyectos de diseño. Después se puede importar el diseño al código o convertir el código en un prototipo.

- Más info: <https://claude.com/product/claude-design>

## Las herramientas más usadas

- **Figma** es el estándar para diseño de interfaces.
- **Miro** y **FigJam** se usan para pizarras y flujos.
- **Excalidraw** sirve para bocetos rápidos y es gratis.

## Recomendación

Si nunca diseñaste, empezá por la opción 1 o la 2. Si ya usás Figma, la opción 3 es la que más mejora el resultado del frontend.
