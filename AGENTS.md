Personal macOS configuration managed with chezmoi.

- **Secrets**: Never commit them: reference runtime env vars (`${VAR}`) or `include` an untracked `~/.<file>.local` from a `.tmpl`.
