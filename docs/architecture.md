# Architecture

Configo is a static single-page app: each generator is a React component that turns form state into text.

```mermaid
flowchart LR
    S[Sidebar] -->|selected generator| I[Index page]
    I --> G[Generator component<br/>form state]
    G -->|template function| T[Generated text]
    T --> E[CodeEditor<br/>preview + copy]
```

## Source layout

| Path | Role |
|------|------|
| `src/pages/Index.tsx` | Layout and generator switch |
| `src/components/Sidebar.tsx` | Generator list |
| `src/components/*Generator.tsx` | One component per generator: form and template |
| `src/components/CodeEditor.tsx` | Read-only monospace preview with a copy button |
| `src/components/ui/` | shadcn/ui components (Radix UI + Tailwind CSS) |

## Add a generator

1. Create `src/components/MyGenerator.tsx`. Keep the form state in `useState` and build the output string from it.
2. Render the form on the left and `<CodeEditor code={output} language="yaml" />` on the right, like the existing generators.
3. Add an entry to `src/components/Sidebar.tsx`.
4. Add a `case` for it in the switch in `src/pages/Index.tsx`.
5. Document its options in `docs/generators.md`.

## Routing on GitHub Pages

The app uses normal URLs (`BrowserRouter`) by default and switches to hash URLs (`HashRouter`) when built under a sub-path, as for the GitHub Pages demo.
