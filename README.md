# moment-spotify

OAuth redirect bridge for a custom BeoSound Moment app.

Spotify requires an HTTPS redirect URI. This static page receives `?code&state`
from Spotify on your phone and forwards it to the Moment on your local network
(`http://<private-ip>:8765/spotify/callback`). It only forwards to private LAN
addresses, stores nothing, and runs entirely in the browser. The code is useless
without the PKCE verifier, which never leaves the Moment.
