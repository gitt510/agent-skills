---
name: c4-container-techstack
description: Summarize a repository's tech stack as a table of its C4 containers, taking each technology from the manifests and its version from the lockfiles. Use when overviewing the tech stack of a repository, such as which apps, services, and data stores it holds and what each runs on.
---

# c4-container-techstack

Take the technologies from the manifests and lockfiles, sort them into the containers of the repository, and reply with the table in the chat.

## Workflow

1. Find the manifests tracked by git, of two kinds:
   - Dependency manifests, such as `package.json`, `go.mod`, `Cargo.toml`, `pyproject.toml`, or `Gemfile`, each with its lockfile
   - Platform manifests, such as `wrangler.toml`, `wrangler.jsonc`, `Dockerfile`, `compose.yaml`, `fly.toml`, `vercel.json`, or Terraform files
2. List the containers, each a unit that runs or stores data on its own, such as an app, a worker, a CLI, a database, a bucket, or a folder of files.
3. Take the runtime dependencies of each dependency manifest, and the runtime, compatibility date, and bindings of each platform manifest.
4. Sort each technology into the container whose code or config declares it, following the entry points when one manifest serves two containers.
5. Reply with the table in the [Output](#output) format.

- The summary is done when the table is in the chat, and no file is written unless the user asks for one.
- A diagram of the same containers belongs to the `c4-container-diagram` skill.

## Rules

1. Take a client-side app as its own container even when a server serves its files, because it runs in the browser.
2. Take a data store that a platform manifest binds, such as a D1 database or an R2 bucket, as its own container.
3. Take the runtime dependencies, such as `dependencies` in `package.json`, and leave out the dev dependencies and type packages.
4. Take the language of each container even when only the dev dependencies declare it, such as `typescript`.
5. Leave out a runtime dependency that only a local dev server or script uses, and say so below the table, because the manifest puts it in the wrong section.
6. Leave out the packages of the repository's own workspace.
7. Merge the packages of one technology into one row, such as `react` and `react-dom`, and name a package by the role it plays when the same technology plays another role in another container, such as a framework's RPC client.
8. Give each technology its own row, and repeat it in each container that uses it.
9. Take a technology that no manifest declares from the code itself, such as a script's language from its shebang and the commands it calls.
10. Write the version that the lockfile resolves, in full, never the range in the manifest and never the version in `node_modules`, which can be stale.
11. Write the version of a platform as the compatibility date it is pinned to, such as `compat 2026-05-01`, or as `—` when nothing is pinned.
12. Write the source as the manifest that declares the technology, with the key when the manifest holds several kinds, such as ``wrangler.toml `[[d1_databases]]` ``.
13. Order the containers in the direction a request travels, with the data stores after the containers that read or write them, and a CLI or job last.
14. Write the Software Systems outside the scope that no manifest declares, such as an auth proxy set up in a dashboard, in one line below the table, not as rows.

## Output

```markdown
| container | technology | version | source |
|---|---|---|---|
| Web (SPA) | TypeScript | 5.9.3 | `apps/web/package.json` |
| Web (SPA) | React | 19.3.1 | `apps/web/package.json` |
| Web (SPA) | Hono (RPC client) | 4.12.14 | `apps/web/package.json` |
| API (Worker) | Cloudflare Workers | compat 2026-05-01 | `apps/api/wrangler.toml` `main` |
| API (Worker) | Hono | 4.12.14 | `apps/api/package.json` |
| API (Worker) | Drizzle ORM | 0.45.2 | `apps/api/package.json` |
| Database | Cloudflare D1 | — | `apps/api/wrangler.toml` `[[d1_databases]]` |
| CLI | POSIX sh | — | `bin/cli` shebang |

- Outside: Cloudflare Access, in front of the Worker
- Left out: `@hono/node-server`, in `dependencies` but used only by the local dev server
```

- Name a container by its role and its type in parentheses, such as `API (Worker)`.
