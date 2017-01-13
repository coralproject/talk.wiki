Configuration loading is designed to work by sourcing options from the running commands environment following the [12 Factor App Manifesto](https://12factor.net/).

In order to provide flexibility in development environments, the talk cli can read configuration from a file.

We have provided a convenience script for development `npm run dev-start` which simplifies this process by loading environment variables from a file named `.env` in the present working directory.

### Usage

You may also [load the configuration from any specific file](https://github.com/coralproject/talk/blob/20f90572f58c24c99fafb35afb8ca8460ab31bcd/bin/cli#L17) by using the `-c, --config` flags on any cli action:

```./bin/cli -c [configuration file path] --jobs```