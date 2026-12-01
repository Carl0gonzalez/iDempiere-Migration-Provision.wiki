# Reverse proxy and HTTPS

On the destination proxy host, have the web administrator configure Nginx with the correct server name and certificate chain, HTTPS termination, upstream app port, original Host and forwarded scheme headers. Apply WebSocket upgrade handling where the specific iDempiere and ZK release requires it. Keep application administration and OSGi consoles on restricted interfaces.

As a sudo-capable operator on the proxy host run `sudo nginx -t` before a controlled configuration reload. As a workstation user, test login, redirects, session cookies, live updates and logoff through HTTPS. Continuous HTTP login reloads can indicate Secure cookies or a mismatched scheme, path, proxy header or backend configuration. Compare against direct HTTPS and browser diagnostics before changing settings. [iDempiere server push notes](https://github.com/idempiere/idempiere.github.io/blob/main/docs/migration-notes/v13/technical-notes.md)
