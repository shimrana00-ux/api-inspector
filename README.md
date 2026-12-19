# API Inspector

Two tools in one page for working with HTTP APIs:

1. **Inspect** - paste a raw HTTP response (status line, headers, body) or just
   a JSON body, and get the status badge, a clean header table, and the body
   pretty-printed with syntax highlighting. Body size, shape, and header count
   are summarized up top.
2. **Mock** - generate a realistic fake response for testing: pick a status
   code (200 through 500, including 429 with a `Retry-After` header and 301
   with a `Location`), a body type (user, list, order, error, empty), and a
   simulated delay. IDs and timestamps are fresh on every generation, so mocks
   behave like a real endpoint in demos and fixtures.

Copy the whole mock response, copy just the body JSON, or download the body as
a file.

## Privacy

Parsing happens entirely in the browser. Pasted responses - auth headers and
all - never leave your machine. The last thing you inspected is kept in local
storage so a refresh doesn't lose it.

## Use

Open `index.html`. No build, no network calls.

## License

MIT - [LICENSE](LICENSE)
