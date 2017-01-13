In order to provide flexibility in development environments, the talk cli can read configuration from an `.env` file.

The .env configuration option is recommended for development only, as it creates artifacts containing secrets.

### Usage

Running the server in dev mode [will load configuration from `.env`](https://github.com/coralproject/talk/blob/20f90572f58c24c99fafb35afb8ca8460ab31bcd/package.json#L8)

```npm run dev-start```

You may also [specify the file](https://github.com/coralproject/talk/blob/20f90572f58c24c99fafb35afb8ca8460ab31bcd/bin/cli#L17) from which to load config using the `-c or --config` options:

```./bin/cli -c .custom_env serve --jobs```



### Example

```
TALK_REDIS_URL=redis://127.0.0.1:6379/coral_talk
TALK_SESSION_SECRET=unique-secret-string
TALK_ROOT_URL=http://localhost:3000

TALK_FACEBOOK_APP_ID=
TALK_FACEBOOK_APP_SECRET=

TALK_SMTP_EMAIL=
TALK_SMTP_USERNAME=
TALK_SMTP_PASSWORD=
TALK_SMTP_HOST=
TALK_SMTP_PORT=

```