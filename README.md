# Configo

[![Docs](https://github.com/ghostland-dev/configo-generator/actions/workflows/pages.yml/badge.svg)](https://ghostland-dev.github.io/configo-generator/)
[![Live demo](https://img.shields.io/badge/demo-live-6366f1)](https://ghostland-dev.github.io/configo-generator/demo/)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Fill in a form, get a working configuration file. Configo generates **Dockerfiles**, **Docker Compose** files, **Kubernetes** manifests, **Ansible** playbooks, **backup scripts** and **web server** configs (nginx, Apache, Caddy), with a live preview and one-click copy. It runs entirely in the browser.

- **Live demo:** https://ghostland-dev.github.io/configo-generator/demo/
- **Documentation:** https://ghostland-dev.github.io/configo-generator/

## Generators

| Generator | Options |
|-----------|---------|
| Dockerfile | Environment, base image, working directory, port, custom commands, multi-stage build, dev dependencies |
| Docker Compose | Service name, image, port, environment, domain, Traefik labels, PostgreSQL, Redis |
| Kubernetes | App name, image, replicas, port, domain, Ingress, PersistentVolumeClaim, ConfigMap, Secret |
| Ansible | Environment, host pattern, remote user; install Nginx, Node.js, Docker; firewall; monitoring |
| Backup script | Full or incremental, source and target directories, retention, PostgreSQL / MySQL / MongoDB / Redis dumps |
| Web server | nginx, Apache or Caddy; server name, port, root; SSL, PHP, HTTP/2, caching |

Each generator adapts its output to the selected environment (development, test or production).

## Quick start

```bash
git clone https://github.com/ghostland-dev/configo-generator.git
cd configo-generator
npm install
npm run dev        # http://localhost:8080
```

| Script | Description |
|--------|-------------|
| `npm run dev` | Development server with hot reload |
| `npm run build` | Production build in `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | ESLint |

## Tech stack

Vite, React 18, TypeScript, Tailwind CSS, shadcn/ui (Radix UI), TanStack Query, React Router.

## Deployment

- **GitHub Pages**: every push to `main` publishes the documentation and the live demo (`.github/workflows/pages.yml`).
- **Vercel**: [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fghostland-dev%2Fconfigo-generator)

## Contributing

New generators are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) and the [architecture page](https://ghostland-dev.github.io/configo-generator/architecture/) for how to add one.

## License

Released under the [MIT License](LICENSE).

## Author

**Ismail Mouyahada**, Software Engineer and DevSecOps
- [GitHub](https://github.com/ghostland-dev)
- [LinkedIn](https://www.linkedin.com/in/ismail-mouyahada/)
- [Website](https://www.ismail-mouyahada.com)
