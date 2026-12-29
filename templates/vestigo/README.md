# Vestigo

[Vestigo](https://github.com/cmgfender/playtracker) is a self-hosted game tracker. It keeps play time, sessions and achievements from Steam, Xbox, PlayStation, Nintendo and more in one place.

## Deployment

1. Set `VESTIGO_PASSWORD` and your time zone, such as `Europe/London`, in the `.env` file.
2. Deploy the stack and open `http://<your-host>:7720`.
3. Sign in with the password, then connect your accounts under Settings.

All data is in the `vestigo-data` volume. Behind an HTTPS reverse proxy, also add `VESTIGO_SECURE_COOKIE=true` and `VESTIGO_TRUST_PROXY=true` to the service's environment.
