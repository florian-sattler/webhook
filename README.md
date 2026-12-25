# Webhook

This repository provides a simple webhook github action based on `curl`.

> [!NOTE]  
> This action fails if the HTTP status code is greater than or equal to 400.

> [!WARNING]
> This action currently only supports Linux - pull requests to add support for other operating systems are welcome!

## Usage

Simple example:

```yaml
- name: Webhook
  uses: florian-sattler/webhook@v2
  with:
    url: https://example.com/
```

Advanced example:

```yaml
- name: Webhook
  uses: florian-sattler/webhook@v2
  with:
    url: https://api.example.com:3000/path/to/endpoint
    method: POST
    content: '{"message": "Hello World"}'
    contentType: application/json
    extra_header_1: "X-Custom-Header-1: Custom Value 1"
    extra_header_2: "X-Custom-Header-2: Custom Value 2"
    extra_header_3: "X-Custom-Header-3: Custom Value 3"
    extra_header_4: "X-Custom-Header-4: Custom Value 4"
    extra_header_5: "X-Custom-Header-5: Custom Value 5"
    username: ${{ secrets.WEBHOOK_USERNAME }}
    password: ${{ secrets.WEBHOOK_PASSWORD }}
```

On Gitea instances that do not resolve short action names to GitHub, use the full URL:

```yaml
- name: Webhook
  uses: https://github.com/florian-sattler/webhook@v2
  with:
    url: https://example.com/
```

Requests time out after 60 seconds, or after 10 seconds if no connection can be established.

## Upgrading from v1

- Inputs are sent exactly as written. Remove any extra shell escaping, such as `\"` in JSON content.
- `content: "@file"` no longer sends the contents of the file. It sends the literal text.

## Arguments

### `url` (_required_)

The URL to send the webhook to.

### `method` (_optional_)

The HTTP method to use.

Default: `POST`

### `content` (_optional_)

The content to send. By default, the content is empty.

### `contentType` (_optional_)

The content type to send.

Default: `application/json`

### `username` (_optional_)

The username to use for basic authentication.

### `password` (_optional_)

The password to use for basic authentication.

### `skip_verify` (_optional_)

Skip SSL verification if set to `true`.

### `extra_header_1` (_optional_)

Extra header 1 to send.

### `extra_header_2` (_optional_)

Extra header 2 to send.

### `extra_header_3` (_optional_)

Extra header 3 to send.

### `extra_header_4` (_optional_)

Extra header 4 to send.

### `extra_header_5` (_optional_)

Extra header 5 to send.

### `debug` (_optional_)

Enable debug mode if set to `true`.

> [!WARNING]
> Debug mode prints the request headers to the job log, including credentials. Basic authentication is only base64 encoded and may not be masked.
