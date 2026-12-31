# Release notes

<!-- do not remove -->

## 0.0.13

### Bug Fixes

- Allow MCP tools to take an argument called name ([#16](https://github.com/AnswerDotAI/mcpmini/pull/16)), thanks to [@jph00](https://github.com/jph00)


## 0.0.12

### Bug Fixes

- Accept empty HTTP 202 responses without decoding JSON ([#15](https://github.com/AnswerDotAI/mcpmini/pull/15)), thanks to [@jph00](https://github.com/jph00)


## 0.0.11

### Bug Fixes

- Close failed MCP connections and handle clients that disconnect over stdio ([#14](https://github.com/AnswerDotAI/mcpmini/pull/14)), thanks to [@jph00](https://github.com/jph00)


## 0.0.10

### Bug Fixes

- Recognize event streams regardless of Content-Type capitalization ([#13](https://github.com/AnswerDotAI/mcpmini/pull/13)), thanks to [@jph00](https://github.com/jph00)


## 0.0.9

### Bug Fixes

- Reject malformed bearer credentials and invalid transports cleanly ([#12](https://github.com/AnswerDotAI/mcpmini/pull/12)), thanks to [@jph00](https://github.com/jph00)


## 0.0.8

### Bug Fixes

- Accept JSON-RPC messages up to 16 MiB over stdio ([#11](https://github.com/AnswerDotAI/mcpmini/pull/11)), thanks to [@jph00](https://github.com/jph00)


## 0.0.7

### Bug Fixes

- Parse all SSE line endings ([#10](https://github.com/AnswerDotAI/mcpmini/pull/10)), thanks to [@jph00](https://github.com/jph00)


## 0.0.6

### New Features

- Add Unix domain socket support and client kwargs forwarding to HTTPTransport ([#9](https://github.com/AnswerDotAI/mcpmini/pull/9)), thanks to [@jph00](https://github.com/jph00)


## 0.0.5

### New Features

- HTTPTransport: extract `_request_headers` and make delete return the response, clearing the session id on success or 404 ([#8](https://github.com/AnswerDotAI/mcpmini/issues/8))


## 0.0.4

### New Features

- Add HTTPTransport.delete, ending the server-side MCP session ([#7](https://github.com/AnswerDotAI/mcpmini/pull/7)), thanks to [@jph00](https://github.com/jph00)

### Bugs Squashed

- Update CLI flags for fastcore.script hyphenation ([#5](https://github.com/AnswerDotAI/mcpmini/pull/5)), thanks to [@jph00](https://github.com/jph00)


## 0.0.3

### New Features

- Add server-initiated elicitation over stdio: MCPServer.elicit, request correlation in `serve_stdio`, and `on_request` in StdioTransport ([#4](https://github.com/AnswerDotAI/mcpmini/issues/4))


## 0.0.2

### New Features

- init release
