# Local Docker Compose deployment

Keep a local environment file outside Git with the five variable names in `.env.example`.
Use a shared signing key for backend and auth, and select free localhost ports for each environment.
Run `docker compose --env-file "$CFG" -p vimaru_102137_wsl up -d --build --wait` from the repository root.
Use `vimaru_102137_win` on Windows with its own environment file and port group.
Open the configured frontend port on `127.0.0.1` and check `/api/health` on both API ports.
The backend seeds its project-specific JSON volume on first mount.
