# Modern Web Guidance installation

Installed [Modern Web Guidance v1.0.4](https://github.com/GoogleChrome/modern-web-guidance/releases/tag/v1.0.4)
(tag commit `583b65a74d801452949eee62242c1e432b804b1e`) in
`.github/skills/modern-web-guidance/`.

The folder contains `SKILL.md`, the upstream Apache 2.0 `LICENSE`, and 215
Markdown files in `guides/`, organized into `accessibility`, `built-in-ai`,
`css`, `forms`, `html`, `js`, `performance`, `privacy`, `pwa`, `security`,
`ui-atoms`, `ui-behaviors`, `ui-components`, `user-experience`,
`visual-design`, `wasm`, and `webmcp`. To list every file:

```sh
find .github/skills/modern-web-guidance -type f | sort
```

Commands used from the repository root:

```sh
npx --yes modern-web-guidance@1.0.4 install --telemetry=false
mkdir -p /tmp/modern-web-guidance-v1.0.4 && curl -fsSL https://codeload.github.com/GoogleChrome/modern-web-guidance/tar.gz/refs/tags/v1.0.4 -o /tmp/modern-web-guidance-v1.0.4/release.tar.gz && tar -xzf /tmp/modern-web-guidance-v1.0.4/release.tar.gz -C /tmp/modern-web-guidance-v1.0.4
mkdir -p .github/skills && cp -R /tmp/modern-web-guidance-v1.0.4/modern-web-guidance-1.0.4/skills/modern-web-guidance .github/skills/ && cp /tmp/modern-web-guidance-v1.0.4/modern-web-guidance-1.0.4/LICENSE .github/skills/modern-web-guidance/LICENSE
```

The installer detected GitHub Copilot but failed to clone with
`SKILLS_GIT_CLONE_FAILED`: configuring `core.fsmonitor` was not permitted
without enabling `allowUnsafeFsMonitor`. The tagged archive was copied instead.
No firewall warnings were observed.

The committed skill files are pinned to v1.0.4. The upstream `SKILL.md` invokes
the CLI with `@latest`, so future CLI executions are not pinned to that version
and require network access or a cached package.
