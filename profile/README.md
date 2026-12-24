# Nova

Nova is a web framework for Erlang, Elixir and LFE. Routing, plugins, sessions, websockets and pub/sub on Cowboy, and your app stays a plain OTP application with its own supervision tree and releases.

```erlang
%% ~/.config/rebar3/rebar.config
{plugins, [rebar3_nova]}.
```

```sh
rebar3 new nova my_app
cd my_app && rebar3 nova serve
```

| Project | What it does |
| --- | --- |
| [nova](https://github.com/novaframework/nova) | The framework |
| [rebar3_nova](https://github.com/novaframework/rebar3_nova) | Scaffold apps, generate controllers and tests, list routes, serve with reload |
| [nova_auth](https://github.com/novaframework/nova_auth) | Password auth, sessions, claims and route policies |
| [nova_auth_oidc](https://github.com/novaframework/nova_auth_oidc) | OpenID Connect login and JWT bearer validation |
| [nova_test](https://github.com/novaframework/nova_test) | HTTP and WebSocket clients for your tests |
| [nova_resilience](https://github.com/novaframework/nova_resilience) | Health probes, circuit breakers, graceful shutdown |
| [nova_json_schemas](https://github.com/novaframework/nova_json_schemas) | Validate request bodies against JSON Schema |
| [opentelemetry_nova](https://github.com/novaframework/opentelemetry_nova) | Tracing and metrics |

Nova pairs with [Kura](https://github.com/Taure/kura) for the database and [Shigoto](https://github.com/Taure/shigoto) for background jobs.

[Docs](https://hexdocs.pm/nova) · [Book](https://novaframework.github.io/nova-book/) · [Erlang Slack](https://erlef.org/slack-invite/erlanger)
