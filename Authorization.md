# OAuth 2.0

You can use `HTTPManagerRequest.oauth2()` to create a local OAuth 2.0 redirect server that captures the data. When you call `OAuth2.start()`, it internally uses `OS.shell_open()` to open the URL in your browser and listen requests to the redirect URI.

```gdscript
func auth() -> Error:
	var route: HTTPManagerRoute = load("res://path/to/route/auth.tres")
	return route.create_request({
		a_url_query_param = "hello",
	}).oauth2().start_with_server({
		on_complete = _on_auth_completed, # On complete listener (Callable with response param)
		timeout = 60.0, # Default value, you can omit
	})
```

## State

You can add a random `state` url param using `OAuth2.set_state()` chain method. You can set length with optional param (default value is `100`).

## PKCE

`OAuth2.set_pkce()` is a chain method to add PKCE code verifier and code challenge in the URL. It supports `"plain"` and `"S256"` methods.

`OAuth2PKCE.generate_codes()` generates random code verifier and code challenge to use them in API authorization.