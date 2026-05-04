# NRBaekSu

Discord voice-channel residency bot for staying in a configured voice channel.

The bot stores its target voice channel in `/data/baeksu.json` inside the container. The example Compose stack uses a Docker named volume, so the host directory layout does not matter.

## Required Environment

- `BAEKSU_DISCORD_TOKEN`: Discord bot token.
- `CONFIG_FILE`: Path to runtime config. Default in Compose: `/data/baeksu.json`.

## Optional Environment

- `BAEKSU_DAVE_LOG_LEVEL`: `Warning` by default. Use `Info` or `Verbose` only when debugging DAVE/MLS noise.
- `BAEKSU_AUDIO_HARD_RECOVERY`: `0` by default. Set to `1` only when you want audio websocket failures to force a leave/rejoin even if Discord voice state still says the bot is in the target channel.

## Portainer / Docker Compose

Use `docker-compose.example.yml` as the Portainer stack template:

```yaml
services:
  baeksu:
    build: .
    restart: unless-stopped
    environment:
      BAEKSU_DISCORD_TOKEN: ${BAEKSU_DISCORD_TOKEN}
      CONFIG_FILE: /data/baeksu.json
      BAEKSU_DAVE_LOG_LEVEL: ${BAEKSU_DAVE_LOG_LEVEL:-Warning}
      BAEKSU_AUDIO_HARD_RECOVERY: ${BAEKSU_AUDIO_HARD_RECOVERY:-0}
    volumes:
      - baeksu-data:/data

volumes:
  baeksu-data:
```

Add `BAEKSU_DISCORD_TOKEN` in Portainer environment variables or stack variables. Do not commit real tokens.

## Commands

- `/vcjoin`: Save and join the caller's current voice channel.
- `/vcleave`: Clear the saved voice channel and leave.
- `/vcrejoin`: Rejoin the saved channel.
- `/vcstatus`: Show saved/current voice channel state.

## Migration Notes

Do not run the same bot token on two hosts at the same time. Stop the old `baeksu` container before starting this stack on Oracle A1.
