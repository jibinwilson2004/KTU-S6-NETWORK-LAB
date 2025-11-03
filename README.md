# CSL332 Networking Lab (KTU S6)

This repository contains programs and notes for the KTU CSL332 Networking Lab (S6), prepared by Jibin Wilson (S7 CSE). It includes socket programming (TCP/UDP), sliding window protocols, simple application protocols (SMTP/FTP), and routing algorithms (Distance Vector, Link State), along with supporting notes.

## Repository Structure

- `Socket-Programming/`
  - `TCP/` — Simple TCP echo-like client and server
  - `UDP/` — Simple UDP echo-like client and server
- `Sliding-Window-Protocols/`
  - `Stop-N-Wait/` — Stop & Wait ARQ demo (client/server)
  - `Go-back-N/` — Go-Back-N ARQ demo
  - `Selective-Repeat/` — Selective Repeat ARQ demo
- `Time-Server-Application/` — Concurrent time server (UDP) and client
- `SMTP/` — Minimal SMTP-style client/server demo (for learning flow)
- `File Transfer Protocol/` — Minimal FTP-style client/server demo
- `Distance-Vector-Routing/` — Basic Distance Vector routing (C)
- `Link-State-Routing/` — Dijkstra’s shortest path (Link State)
- `Notes/`, `Expirement-Notes/` — Lab notes and reference PDFs
- `Networking_Commands.md` — Common networking commands for lab

## Prerequisites

- Linux or WSL on Windows (recommended) with GCC/Clang
- For native Windows: use MSYS2/MinGW or compile inside WSL
- Basic terminal usage; paths with spaces must be quoted

## Build Instructions (Linux/WSL)

```bash
# TCP
gcc Socket-Programming/TCP/server.c -o tcp_server
gcc Socket-Programming/TCP/client.c -o tcp_client

# UDP
gcc Socket-Programming/UDP/server.c -o udp_server
gcc Socket-Programming/UDP/client.c -o udp_client

# Sliding Window (examples)
gcc Sliding-Window-Protocols/Stop-N-Wait/server.c -o snw_server
gcc Sliding-Window-Protocols/Stop-N-Wait/client.c -o snw_client

# SMTP / FTP demos
gcc SMTP/server.c -o smtp_server
gcc SMTP/client.c -o smtp_client
gcc "File Transfer Protocol/server.c" -o ftp_server
gcc "File Transfer Protocol/client.c" -o ftp_client

# Routing
gcc Distance-Vector-Routing/dvr.c -o dvr
gcc Link-State-Routing/link.c -o link_ls
```

## Running Programs

Start the server in one terminal, then the client in another.

```bash
./tcp_server &    # or ./udp_server &
./tcp_client      # or ./udp_client
```

For sliding window demos, run the corresponding server/client binaries similarly.

## Notes and Tips

- Educational examples are simplified for lab learning; not production-ready
- If you see errors with header includes on some environments, add `-Wall -Wextra` to see warnings and fix missing headers if any
- Use quotes when compiling files under `File Transfer Protocol` due to spaces
- Some examples assume localhost and fixed ports; change in source if needed

## Author

- Name: Jibin Wilson
- Program: S7 CSE

## License

This repository aggregates educational code for coursework. If you reuse, please provide attribution to the author and the original lab context.