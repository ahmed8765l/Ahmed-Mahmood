# Deploying `blake4-agent` to Render

Quick steps to run the agent on Render so it remains available when your PC is off.

1) Create a Render account and connect your GitHub repo.

2) Add a new **Web Service** and select:
- Environment: `Docker`
- Branch: `main` (or your branch)
- Dockerfile Path: `Dockerfile`
- Start Command: `python agent.py start`
- Plan: `Free` (or choose a paid plan if needed)

3) Add required environment variables (Render -> Service -> Environment):
- `LIVEKIT_URL` — e.g. `wss://...`
- `LIVEKIT_API_KEY`
- `LIVEKIT_API_SECRET`
- `AGENT_NAME` — optional name for the agent

Do NOT commit secret values into the repository. Use Render's dashboard or the Render CLI to set secrets.

4) Deploy: Render will build the Docker image and start the service. Check logs in the Render dashboard.

5) Verify: Ensure the agent registers and shows logs similar to:
```
INFO … livekit.agents     HTTP server listening on :50824
INFO … livekit.agents     registered worker  {"agent_name": "", "id": "..."}
```

Optional: use a persistent volume (for downloaded models) — choose a paid plan and enable a volume in Render service settings.
