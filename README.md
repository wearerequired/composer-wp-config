# composer-wp-config

[![Latest Stable Version](https://poser.pugx.org/wearerequired/composer-wp-config/v/stable)](https://packagist.org/packages/wearerequired/composer-wp-config)
[![Latest Unstable Version](https://poser.pugx.org/wearerequired/composer-wp-config/v/unstable)](https://packagist.org/packages/wearerequired/composer-wp-config)

A plugin for Composer to create the WordPress configuration file which automagically defines constants from a .env file. Also includes path of Composer's autoloader in wp-config.php.

## Installation

Via Composer

```
composer require johnpbloch/wordpress wearerequired/composer-wp-config
```

Copy [`.env.example`](res/.env.example) and save it as `.env`. By default the variables are searched in a `.env` file in the same directory as `wp-config.php` .

### List of required variables

* `_HTTP_HOST` (Used when `$_SERVER['SERVER_NAME']` is not set, like WP-CLI.)
* `DB_NAME`
* `DB_USER`
* `DB_PASSWORD`
* `AUTH_KEY`
* `SECURE_AUTH_KEY`
* `LOGGED_IN_KEY`
* `NONCE_KEY`
* `AUTH_SALT`
* `SECURE_AUTH_SALT`
* `LOGGED_IN_SALT`
* `NONCE_SALT`

### List of optional variables

* `_HTTPS` (Used when `$_SERVER['SERVER_NAME']` is not set, like WP-CLI. Defaults to `true`, set it to `false` to build `WP_HOME` with `http://`.)
* `TRUSTED_PROXIES` (Comma-separated IP addresses or CIDR ranges of reverse proxies, see [Reverse proxies](#reverse-proxies).)

See also the list of [default constants](#default-constants).

### Customize path to .env file

You can override the path(s) with the following extra in your `composer.json`:

```json
{
    "extra": {
        "wp-config-env-paths": [
            "../",
            "../configs"
        ]
    }
}
```

Note that the path must be relative to the `wp-config.php` file. Run `composer build-wp-config` to rebuild the `wp-config.php` file.

### Reverse proxies

`X-Forwarded-For` and `X-Forwarded-Proto` are only evaluated when the request comes from a proxy listed in `TRUSTED_PROXIES`. Then `$_SERVER['REMOTE_ADDR']` is set to the rightmost address in `X-Forwarded-For` that is not a trusted proxy itself, and `$_SERVER['HTTPS']` is set to `on` for `X-Forwarded-Proto: https`.

```
TRUSTED_PROXIES=10.0.0.0/8,2001:db8::/32
```

Without `TRUSTED_PROXIES` the headers are ignored, as any client can send them. Sites behind a load balancer, CDN or container proxy must set it, otherwise WordPress only sees the IP address of the proxy and, if the proxy terminates TLS, builds `WP_HOME` with `http://`.

## Features

* Creates `wp-config.php` one level above the WordPress installation.
* The `wp-config.php` includes the path to Composer's autoloader.
* Searches for `.env` file with the help of [PHP dotenv](https://github.com/vlucas/phpdotenv).
* Defines all variables as constants unless a constant is already set.
* Defines reasonable default values for database, object cache, debug, URL, and path constants.
* Use `{{DIR}}` as placeholder in variable values to get it replaced with `__DIR__` of `wp-config.php`.
* Supports `URL_DEVELOPMENT`, `URL_STAGING`, and `URL_PRODUCTION` for [WordPress Stage Switcher](https://github.com/roots/wp-stage-switcher). Requires at least v2.1.
* Supports loading `wp-config-prepend.php` before and `wp-config-append.php` after the default config as part of `wp-config.php`.
* Loads the WordPress plugin API early so actions and filters can be used.

## Default Constants

If the following variables are not defined they will be assigned a default value:

| Variable name | Default value |
|--------------------|------------------------------------|
| `WP_ENV` | `'development'` |
| `WP_ENVIRONMENT_TYPE` | Value of `WP_ENV` |
| `QM_DISABLED` | `true` |
| `SAVEQUERIES` | `false` |
| `WP_DEBUG` | `false` |
| `WP_DISABLE_FATAL_ERROR_HANDLER` | Value of `WP_DEBUG` |
| `WP_DEBUG_LOG` | `false` |
| `WP_DEBUG_DISPLAY` | `false` |
| `SCRIPT_DEBUG` | `false` |
| `DISALLOW_FILE_MODS` | `true` |
| `DB_HOST` | `'localhost'` |
| `DB_CHARSET` | `'utf8'` |
| `DB_COLLATE` | `''` |
| `$table_prefix` | `'wp_'` |
| `WP_CACHE_KEY_SALT` | Value of `WP_ENV` |
| `WP_HOME` | Based on `$_SERVER['SERVER_NAME']`/`_HTTP_HOST` and `$_SERVER['HTTPS']`/`_HTTPS` |
| `WP_SITEURL` |  Value of `WP_HOME` |
| `WP_CONTENT_FOLDER_NAME` | `'content'` |
| `WP_CONTENT_DIR` | `__DIR__ . '/' . WP_CONTENT_FOLDER_NAME` |
| `WP_CONTENT_URL` | `WP_HOME . '/' . WP_CONTENT_FOLDER_NAME` |

## Planned Features

* Allow to change required variables via `composer.json`.
* Allow to change variables not used as a constant via `composer.json`.
* Let us know what you think is missing…

<br>

[![a required open source product - let's get in touch](https://media.required.com/images/open-source-banner.png)](https://required.com/en/lets-get-in-touch/)
