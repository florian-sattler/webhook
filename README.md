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
  uses: florian-sattler/webhook@v1.0.0
  with:
    url: https://example.com/
```

Advanced example:

```yaml
- name: Webhook
  uses: florian-sattler/webhook@v1.0.0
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
    username: user
    password: pass
    skip_verify: true
    debug: true
```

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
