# Prefer official APIs over browser clicks

Use this when a repeating task would otherwise mean clicking through a website.

## Do

- Check for an official API, a documented CLI, or a signed-in connector first.
- If a key is required, create it in the vendor's own dashboard and store it off-chat (a vault or a machine environment variable). Never paste secrets into a transcript.
- Use the official path for reads and for any automation the vendor supports.
- Fall back to browser or desktop clicking only when no sanctioned API or connector exists.

## Do not

- Capture network requests in order to copy cookies, bearer tokens, or "the same auth" from a signed-in browser.
- Replay session cookies against a site as if they were an API.
- Invent unofficial endpoints, or scrape an authenticated app and call that an API.

The point is to save usage, stay inside the vendor's rules, and keep credentials out of chat.
