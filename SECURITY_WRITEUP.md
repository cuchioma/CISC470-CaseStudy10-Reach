# CISC 470 – Case Study 10: Reach

## Architecture Sketch

```text
User / Student Browser
  | GET / (form and recent examples)
  | POST / (hostname or IP)
  v
Express Application (server.js)
  |-- Hostname / IP validation
  |-- execFile("ping", arguments) – no shell
  |-- Formats ping output and status
  |-- GET /health
  v
HTML Response
  |
  v
Browser displays host, status, and reply

public/       Static stylesheet
recent[]      Two fixed examples in server.js
Database      None
```

**Architecture Explanation:**

Reach is a Node.js and Express application with a static browser interface. The user enters a hostname or IP address into the form. The Express server validates the input and starts the operating-system `ping` process to check the host once. The server collects the process output and displays the host, status, and reply on the page. The application includes two fixed recent example checks and a `/health` endpoint. It does not use a database. The patched version uses `execFile()` so the host is passed as a process argument without shell interpretation.

## WRITE-UP

### Security Vulnerability Analysis and Patch

**Hosted Application:** Not deployed. Add the instructor-approved repository-only submission note if applicable.

**GitHub Repository:** Add the Case Study 10 repository URL after creating it.

### 1. Introduction

Reach is a web application that checks whether a club host is reachable. A user enters a hostname or IP address, and the application runs a single ping command and displays the reply. The home page also displays two recent example checks. The application uses Node.js and Express with a static browser interface. The main application logic is implemented in `server.js`, and the stylesheet is located in the `public/` directory. Reach does not use a database.

The security review identified an operating-system command injection vulnerability in the host-checking feature. The original application inserted the user-submitted host directly into a command string and executed it through a shell. This could allow specially crafted input to run additional commands on the server.

### 2. Vulnerability Identified

**Vulnerability:** OS command injection through the submitted hostname or IP address.

**Affected file:** `server.js`

The original POST `/` route used the following pattern:

```javascript
exec(`ping -c 1 -W 2 ${host}`, ...)
```

Because `host` came directly from the form, the value was concatenated into a shell command. Shell metacharacters could change how the command is interpreted and potentially execute additional operating-system commands.

For example, a crafted value containing shell command separators could cause the server to run a command in addition to `ping`. The application should treat the host as data and pass it as a separate process argument rather than building a shell command.

The original repository also contained a `desk.txt` file with a private operational note and a release code. Although the page did not link to this file, committing it to a public repository exposes its contents to anyone who can browse the repository. The patched project excludes this private note.

### 3. Potential Impact

If exploited, command injection could allow an attacker to execute commands with the permissions of the Node.js application process. Depending on the server environment, this could expose application files, environment information, or other resources accessible to that process. It could also disrupt the application or be used as a foothold for further compromise.

The desk note creates a separate information-disclosure concern: sensitive operational information placed in a public repository can be read without using the application at all.

### 4. Steps to Reproduce the Original Vulnerability

Perform this test only against the provided local starter application or an authorized test environment.

1. Extract the original Reach starter project.
2. Open a terminal in the project directory.
3. Run `npm install`.
4. Run `npm start`.
5. Open `http://localhost:3000` in a browser.
6. Submit a normal hostname such as `example.com` and observe the ping result.
7. In the original application only, submit a controlled test value containing a shell separator, such as `127.0.0.1; whoami`.
8. Observe whether the shell executes the additional command and includes its output in the response.

If the additional command runs, the original command-injection vulnerability is confirmed. Do not perform command-injection tests against systems you do not own or have permission to test.

The expected secure behavior is to reject malformed host input and invoke only the ping process with the submitted host as a single argument.

### 5. Security Patch

**Affected file:** `server.js`

The patch replaces `exec()` with Node.js `execFile()`. Unlike `exec()`, `execFile()` launches the executable directly and passes arguments separately, without asking a shell to interpret the submitted hostname.

The patch also adds host validation:
- Accepts valid IP addresses using Node's `net.isIP()`.
- Accepts DNS-style hostnames with valid label lengths and characters.
- Rejects shell metacharacters, spaces, and malformed host values.
- Limits the request body size.
- Preserves the one-ping behavior and the existing output display.

The patched process call uses the following pattern:

```javascript
execFile("ping", ["-c", "1", "-W", "2", host], {
  timeout: 4000,
  maxBuffer: 16 * 1024
}, callback);
```

The host is passed as a separate argument. It is not concatenated into a shell command, so shell operators cannot cause additional commands to execute.

The patched project also removes the private `desk.txt` note and adds it to `.gitignore` so that the note is not included in future commits.

### 6. Authentication, Requests, and Data Storage

Reach does not require users to sign in or create accounts. The browser displays the home page through `GET /`. When a user submits the host form, the browser sends a `POST /` request containing the `host` field.

The Express route trims and validates the submitted host. If the input is valid, the server invokes the operating-system `ping` process using `execFile()`. The callback receives the command output and determines whether the host is up or down. The application then returns an HTML page displaying the submitted host, status, and reply details.

The main routes include:
- `GET /` – Displays the home page and recent example checks.
- `POST /` – Validates the submitted hostname or IP and runs one ping check.
- `GET /health` – Returns a JSON response indicating that the application is running.

The two recent example checks are stored in the `recent` array in `server.js`. They are fixed examples and are not saved to a database. The application does not persist newly submitted checks. Static styling is stored in `public/styles.css`.

The original repository also included `desk.txt`, which was not linked from the page. The patched project excludes that private note because operational secrets should not be committed to a public repository.

### 7. Verification Plan and Results

The following checks should be completed against the patched application:

- Start the application and confirm that the home page loads.
- Submit a normal hostname such as `example.com` and confirm that the ping process runs and a result is displayed.
- Submit a valid IP address such as `127.0.0.1` and confirm that the input is accepted as a host value.
- Submit malformed input containing spaces or shell metacharacters and confirm that it is rejected.
- Confirm that the patched application does not execute additional commands from submitted input.
- Confirm that the result displays the host, up/down status, and ping output or no-reply message.
- Confirm that the two recent example checks still appear.
- Confirm that `GET /health` returns `{"ok": true}`.
- Confirm that `desk.txt` is not present in the patched repository.

The source patch was prepared, but runtime and security tests should be marked as passed only after they have actually been run locally. The application requires Node.js and a working `ping` executable on the system PATH.

### 8. Conclusion

The security review identified an operating-system command injection vulnerability in Reach's host-checking feature. The original application inserted user-controlled input directly into a shell command using `exec()`. The patch replaces this with `execFile()`, validates submitted hostnames and IP addresses, and limits request size and process execution.

The patch preserves normal host checks while preventing shell metacharacters from being interpreted as additional commands. The private desk note was also excluded from the patched project to reduce accidental disclosure of operational information.

### 9. Deployment

**Hosted Application:** Not deployed. If the instructor has approved repository-only submission due to deployment difficulties, note that approval here.

**GitHub Repository:** Add the Case Study 10 repository URL after creating it.
