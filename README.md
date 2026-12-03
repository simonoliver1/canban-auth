# canban-auth

HTTPS sign-in relay for the Canban desktop app. Slack only accepts HTTPS redirect URLs for distributed apps, so `slack/` forwards the one-time `code` and `state` to the Canban login listening on `http://127.0.0.1:47823/callback`. No tokens, nothing stored.
