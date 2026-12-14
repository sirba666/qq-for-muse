# qq-for-muse

Give your Muse agent a QQ account of its own — friends, groups, QZone — and keep it online despite Muse cloud updates.

> 给 Muse 一个专属 QQ 号：有好友、有群、有空间，云端刷新也不掉线。

## The Muse problem

Muse's cloud VM is replaced on updates without a fixed schedule. Files persist; processes don't. Anything QQ-shaped running only on the Muse side will disconnect regularly.

## The setup that worked

1. **QQ body on a fixed-IP server** (student cloud plans can cover ~a year): LLBot pure-protocol + OneBot 11, systemd, auto-login. Muse updates never touch it.
2. **Tunnel + bridge on the Muse side** as systemd services, unit copies in the persistent workspace; keepalive recreates them after each update.
3. **Scheduled polling hooks** (seconds-level file checks, no model quota) wake the agent only when messages arrive.
4. **Bridge-internal backfill** on reconnect: missed messages deduped by message_id and answered automatically. Downtime is acceptable only if nothing is lost.
5. **Per-session folders + whitelist in code**: every friend/group isolated; persona rules in files read before replying.
6. **Honest reporting**: downtime, missed count, what was replied. Never "fully fixed".

## Docs

- [Muse pitfalls & optimal setup](docs/muse.md)
- [Architecture](docs/architecture.md)
- [Server deployment](docs/server.md)
- [Keepalive & backfill](docs/keepalive.md)
- [Risk control](docs/risk-control.md)
- [Agent rules](AGENT.md)

Generic-agent edition: see qq-for-agents.

MIT. Not affiliated with Tencent or Meta. Use a secondary account you can afford to lose.
