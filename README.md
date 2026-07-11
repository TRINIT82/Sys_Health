# 🖥️ RPi Sys Health — n8n Telegram Monitoring & Auto-Shutdown

A self-hosted, Telegram-driven system health dashboard and thermal safety net for a Raspberry Pi 5 homelab, built entirely in [n8n](https://n8n.io).

No dashboards to open, no SSH sessions to remember — the Pi reports on itself, and protects itself, straight into a Telegram chat.

---

## Why

Running a homelab (n8n, Docker, Cloudflare Tunnel, Tailscale) on a Raspberry Pi 5 means the only "ops team" is you, usually checking in from a phone. This project turns routine `ssh pi "some command"` habits into a proper interface:

- **On-demand status** via Telegram bot commands
- **Scheduled thermal monitoring** with a graduated response (alert → grace period → recheck → shutdown only if still critical)
- **Global error alerting** for any other n8n workflow running on the same instance

Built as a hands-on exploration of n8n as an automation backbone before applying it to a larger thesis project (an n8n-based technical support ticketing system).

---

## Workflows

### 1. `Sys_Health` — On-demand status via Telegram

A Telegram bot listens for commands and routes them through a `Switch` node to the matching shell command over SSH, then replies with the raw output.

| Command   | What it runs                          | Returns                                  |
|-----------|----------------------------------------|-------------------------------------------|
| `/stats`  | `vcgencmd` + `free` + `df`             | Temp, RAM usage, disk usage               |
| `/fban`   | `fail2ban-client status sshd`          | Jail status, ban count, banned IP list    |
| `/tails`  | `tailscale status`                     | Tailnet peers and connection status       |
| `/ufw`    | `ufw status numbered`                  | Active firewall rules                     |
| `/uptime` | `uptime`                               | Load average and uptime                   |

```
Telegram Trigger → Switch (5 rules) → Execute Command (SSH) → Telegram (reply)
```

### 2. Thermal Watchdog — scheduled, self-healing safety check

Runs hourly. If SoC temperature exceeds a threshold (default **70°C**), it doesn't shut down immediately — it warns first, gives you a window to react, and only escalates if the problem persists.

```
Schedule Trigger (hourly)
  → Read temp (vcgencmd)
  → If temp > 70°C
      → 🔥 Telegram alert ("shutdown in 3 min unless you act")
      → Wait 3 minutes
      → Re-read temp
      → If temp STILL > 70°C
          → Telegram: shutdown notice → sudo shutdown now
        else
          → Telegram: "temperature back to normal, no action taken"
```

This avoids the failure mode of a blind timer shutting the Pi down even if the actual danger has already passed (e.g. you noticed and improved airflow).

### 3. `Error Trigger` — global failure alerting

Attached at the n8n instance level. Any workflow that errors out sends a Telegram message with the error message, the workflow name, and retry count — so failures never go unnoticed.

```
Error Trigger → Telegram (error report)
```

---

## Stack

- **n8n** (self-hosted, Docker) — orchestration
- **SSH node** — remote command execution on the Pi
- **Telegram Bot API** — both trigger (incoming commands) and notification channel
- **Raspberry Pi 5** — `vcgencmd`, `fail2ban`, `ufw`, `tailscale`, standard Linux tooling

---

## Setup

1. Import the workflow JSON(s) from this repo into your n8n instance.
2. Every node with `"REPLACE_ME"` needs a credential re-linked in the n8n editor:
   - **SSH Password** credential → your Pi's SSH login
   - **Telegram API** credential → your bot token (create via [@BotFather](https://t.me/BotFather))
3. Replace `"YOUR_CHAT_ID"` in every Telegram node with your own chat ID (get it from [@userinfobot](https://t.me/userinfobot) or the bot's incoming update payload).
4. Adjust the temperature threshold in the `If` nodes if 70°C isn't the right ceiling for your setup/case.
5. Activate the workflows.

> Credentials, webhook IDs, and instance ID are stripped from the exported JSON in this repo — n8n regenerates/re-links these on import, they aren't meant to be portable between instances anyway.

---

## Notes / Known Limitations

- The shutdown path is a one-shot safety measure: once `sudo shutdown now` fires, the Pi is off, and nothing in n8n can bring it back — recovery is physical (power cycle / smart plug).
- Commands run under whatever privileges the SSH credential has; `fail2ban-client`, `ufw`, and `shutdown` require passwordless `sudo` for the relevant commands, or the workflow will stall waiting on a password prompt.
- No RBAC on the Telegram Trigger side beyond a hardcoded `chatId` check being implicit (only your chat gets replies) — fine for single-user personal use, not meant for multi-user deployment as-is.

---

## License

Personal project, MIT — use, fork, adapt for your own homelab.
