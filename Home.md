# ProtoFlow

ProtoFlow is a local-first desktop application for designing, previewing, and sharing interactive prototypes. It brings a visual canvas, responsive device previews, and prototype interactions together, with optional cloud features for publishing, collaboration, and AI-assisted interaction generation.

## What you can do

- **Design screens visually:** add and arrange elements on a canvas, edit their appearance, and organize them in a layer tree.
- **Create responsive prototypes:** set device presets and breakpoints, adjust layouts for different screen sizes, and preview across devices.
- **Add behavior:** connect screens and configure interactions, conditions, variables, expressions, dynamic panels, and repeaters.
- **Preview and export:** test a prototype in a separate preview window; create local HTML exports or, where configured, React/Tailwind code exports.
- **Document your work:** add notes to widgets, map screen flows, and save checkpoints in project version history.
- **Choose optional cloud services:** use features such as published previews, real-time collaboration, an account wallet, and AI interaction generation. These require the appropriate cloud service configuration and may use credits.

ProtoFlow is inspired by workflows found in visual prototyping tools, including Axure RP. Its compatibility documentation distinguishes implemented features and automated test coverage from workflows that still need hands-on testing and user confirmation. See [Axure parity and verification](https://github.com/arbazfareed/Proto-Flow/blob/main/AXURE-PARITY.md).

## Getting started

### Requirements

- Node.js 20.19+ or 22.12+
- Rust stable and the platform prerequisites required by Tauri 2

### Run the desktop app for development

```sh
npm install
npm run tauri dev
```

The Vite development server uses port `1420`.

### Build and test

```sh
npm run build
npm test
npm run test:components
npm run test:e2e:browser
```

Desktop end-to-end tests use Tauri/WebDriver and require the relevant platform prerequisites. See the [README](https://github.com/arbazfareed/Proto-Flow/blob/main/README.md) for additional checks and environment details.

## Project files and privacy

Projects are saved as `.pflow` files. The app validates project data against a versioned schema and supports migrations from older schema versions. Desktop file operations are handled by the Rust/Tauri layer.

Projects are designed to stay on your device unless you choose a cloud feature that sends project content to ProtoFlow. Cloud publishing, collaboration, and AI actions can transmit selected project data to provide those services. Crash reporting and anonymous telemetry are separate, optional settings. Read the [Privacy Policy](https://github.com/arbazfareed/Proto-Flow/blob/main/PRIVACY.md) before using cloud features.

## Technology

- **Frontend:** React, TypeScript, and Vite
- **Desktop application:** Tauri 2 with a Rust backend
- **Canvas and state:** Konva/react-konva and Zustand
- **Cloud API:** Cloudflare Workers using Hono, with D1, KV, R2, and Durable Objects bindings
- **Validation and testing:** Zod, Vitest, Playwright, and WebdriverIO

## Repository guide

```text
src/          React application: canvas, editor, preview, project model, and UI
src-tauri/    Rust/Tauri desktop integration and native file operations
cloud/        Cloudflare Worker API, database migrations, and admin dashboard
docs/         User guides, feature notes, and workflow documentation
plugin-sdk/   TypeScript API for ProtoFlow plugins
devices/      Device-related project assets and data
demos/        Example prototype projects
examples/     Example code and integrations
e2e/          Browser and desktop end-to-end tests
benchmarks/   Performance benchmark setup and baselines
scripts/      Development, verification, and QA scripts
reports/      QA and performance reports
public/       Static assets
```

The editor shell in `src/AppShell.tsx` brings together the canvas, sidebars, inspector, preview, help, exports, and project tools. Project data and validation live in `src/project/`; the editor state is organized into Zustand slices in `src/store/`. Native project file operations are exposed through commands in `src-tauri/src/commands/`.

## Testing and quality

The project includes unit, component, browser, and desktop tests, along with performance and export checks. Accessibility guidance and test commands are documented in [ACCESSIBILITY.md](https://github.com/arbazfareed/Proto-Flow/blob/main/ACCESSIBILITY.md). Automated accessibility checks support the process, but do not replace manual testing with assistive technology.

## Current scope and limitations

- Axure-style compatibility is documented as work in progress; the parity guide records evidence and outstanding verification rather than claiming complete compatibility.
- Some cloud functionality depends on separately configured Worker services, storage, authentication providers, and secrets.
- The plugin SDK and sandbox are documented, but production plugin installation remains disabled until signing and revocation services are configured.
- Automated tests cover selected workflows; passing tests should not be treated as proof that every feature works identically on every operating system.

## More information

- [README and development instructions](https://github.com/arbazfareed/Proto-Flow/blob/main/README.md)
- [Privacy Policy](https://github.com/arbazfareed/Proto-Flow/blob/main/PRIVACY.md)
- [Accessibility guidance](https://github.com/arbazfareed/Proto-Flow/blob/main/ACCESSIBILITY.md)
- [Axure parity and verification](https://github.com/arbazfareed/Proto-Flow/blob/main/AXURE-PARITY.md)
- [Beta program guide](https://github.com/arbazfareed/Proto-Flow/blob/main/docs/beta-program.md)