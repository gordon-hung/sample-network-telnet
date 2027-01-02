# sample-network-telnet

[![Build & Test](https://github.com/gordon-hung/sample-network-telnet/actions/workflows/build.yml/badge.svg)](https://github.com/gordon-hung/sample-network-telnet/actions/workflows/build.yml) [![Ask DeepWiki](https://img.shields.io/badge/Ask-DeepWiki-blue)](https://deepwiki.com/gordon-hung/sample-network-telnet) [![codecov](https://codecov.io/gh/gordon-hung/sample-network-telnet/graph/badge.svg)](https://codecov.io/gh/gordon-hung/sample-network-telnet) [![Quality gate status](https://sonarcloud.io/api/project_badges/measure?project=gordon-hung_sample-network-telnet&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=gordon-hung_sample-network-telnet) [![OSV-Scanner](https://github.com/gordon-hung/sample-network-telnet/actions/workflows/osv-scanner.yml/badge.svg)](https://github.com/gordon-hung/sample-network-telnet/actions/workflows/osv-scanner.yml)

**English** | [繁體中文](README.zh-TW.md)

An ASP.NET Core Web API that works like `telnet <host> <port>` used as a port check: it resolves a domain with DNS and tries to open a TCP connection to the given port, then reports whether the connection succeeded.

`telnet` communicates with a computer running a telnet server. It is also commonly used to check whether a TCP port on a remote host is reachable.

```sh
telnet [/a] [/e <escapechar>] [/f <filename>] [/l <username>] [/t {vt100 | vt52 | ansi | vtnt}] [<host> [<port>]] [/?]
telnet google.com 443
```

## Tech stack

- .NET 11 / ASP.NET Core Web API
- `System.Net.Sockets.TcpClient` and DnsClient (`ILookupClient`)
- Swagger UI (Swashbuckle)
- xUnit and NSubstitute

## Project structure

| Project | Responsibility |
|---|---|
| `SampleTelnet` | Web API. `TelnetController` resolves the domain and connects to the port, waiting up to 15 seconds. `Services/ITcpConnection` wraps `TcpClient` (implemented by `TcpConnection`) so the controller can be tested. |
| `SampleTelnet.UnitTest` | Unit tests for the controllers and for `TcpConnection` (connects to a local `TcpListener`). |

## API

| Method | Route | Description |
|---|---|---|
| GET | `/api/telnet/{domain}?queryType=A&port=443` | Returns a message saying whether the connection succeeded (`連線成功`), timed out (`逾時連線`) or failed (`連線失敗`). `{domain}` may be a host name or an IP address. |
| GET | `/api/info` | Machine name, host name, host IP, environment, OS version and processor count. |
| GET | `/healthz` | Health check. |

## Getting started

Prerequisite: [.NET 11 SDK](https://dotnet.microsoft.com/download).

```bash
dotnet restore
dotnet build
dotnet test
dotnet run --project SampleTelnet
```

Open `/swagger` to try the API, or use `SampleTelnet/SampleTelnet.http`.

## For AI agents

See [AGENTS.md](AGENTS.md) for repository conventions and commands.
