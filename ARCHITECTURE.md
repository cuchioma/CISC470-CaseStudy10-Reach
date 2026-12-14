# CISC 470 – Case Study 10: Reach Architecture

```text
User / Student Browser
  | GET / (form and recent examples)
  | POST / (hostname or IP)
  v
Express Application (server.js)
  |-- Input validation (DNS hostname / IP syntax)
  |-- execFile("ping", arguments) - no shell
  |-- Formats ping reply / no-reply result
  |-- GET /health
  v
HTML Response
  |
  v
Browser displays host, status, and ping output

public/          Static stylesheet
recent[]         Two fixed example checks in server.js
desk.txt         Original private desk note; excluded from patched repository
Database         None
```

Reach receives a hostname or IP from the browser. Express validates the input, then starts the operating-system `ping` process through `execFile`, passing the host as a separate argument rather than building a shell command. The callback formats the process output as an up/down result and returns the page. The recent examples are hard-coded in memory; no database is used.
