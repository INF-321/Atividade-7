# Atividade 7 — Rumbl

Requisitos: Elixir, Phoenix e PostgreSQL (usuário `postgres`, senha `postgres`).

```bash
cd rumbl
mix setup
mix phx.server
```

- Usuários: http://localhost:4000/users
- Vídeos: http://localhost:4000/videos

Teste da validação no IEx (`iex -S mix`):

```elixir
alias Rumbl.Accounts
alias Rumbl.Accounts.User
Accounts.change_user(%User{}, %{name: "Test", username: "user@invalid!"})
```
