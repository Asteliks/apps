# Monica

[Monica](https://www.monicahq.com/) is a personal relationship manager for keeping track of friends and family.

Set the App URL to the address used to access Monica, create the first account promptly, and then disable new signups in the app configuration. The HTTP service does not provide TLS; use a trusted HTTPS reverse proxy before exposing it to the internet. Configure SMTP through additional environment variables to enable email reminders and password resets. See the [upstream configuration](https://github.com/monicahq/monica/blob/v4.1.2/.env.example) for available options.

Back up both the database and Monica data storage, including its OAuth keys, together with the App Key and Hash Salt. Changing or losing the App Key can make encrypted data unreadable. Database passwords are set when the database is first created; changing them in the form does not change existing database credentials.

For host-path storage, ensure the Monica data is writable by UID/GID 33 and the database directory by UID/GID 999. The default synchronous queue does not require a worker; if you configure a different queue driver, a separate worker must also be provided.
