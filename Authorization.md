# OAuth 2.0

You use `HTTPManagerRequest.start()` to start a request. Alternatively, you can use `HTTPManagerRequest.oauth2()` to create a local OAuth 2.0 redirect server that captures the data. When you call `OAuth2.start()`, it internally uses `OS.shell_open()` to open the URL in your browser and listen to the port specified in the `oauth2()` method.

```gdscript
func auth(scopes: PackedStringArray) -> Error:
	var route: HTTPManagerRoute = load("res://addons/google_identity/http/routes/auth.tres")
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

```gdscript
const PORT := 8120 # Choose a free port.

var _client_id := "XXX"
var _client_secret := "YYY"
var _pkce := OAuth2.generate_pkce(128, OAuth2PKCE.Method.PLAIN)

func auth() -> Error:
	var doc := HTMLDocument.new()
	doc.add_doctype().start_html({
		lang = "en",
	}) \
		.start_head() \
			.add_meta({ charset = "UTF-8" }) \
		.close_tag() \
		.start_body() \
			.start_p() \
				.add_text("Hello world!") \
			.close_tag() \
		.close_tag() \
	.close_tag()
	
	var route: HTTPManagerRoute = load("res://path/to/route/auth.tres")
	return route.create_request({
		response_type = "code",
		client_id = _client_id,
		code_challenge = _pkce.code_challenge,
		code_challenge_method = _pkce.get_method_string(),
	}).oauth2(PORT).set_redirect_html(doc.text).start(_on_auth)


func _on_auth(response: HTTPManagerResponse) -> void:
	var data = response.parse()
	
	var code # Get authorization code from 'data' string
	
	_auth_token(code).start(_on_auth_token)


func _auth_token(code: String) -> HTTPManagerRequest:
	var route: HTTPManagerRoute = load("res://path/to/route/auth_token.tres")
	return route.create_request({}, {
		grant_type = "authorization_code",
		code = code,
		code_verifier = _pcke.code_verifier,
	}, MIME.Type.URL_ENCODED).set_basic_auth(_client_id, _client_secret)


func _on_auth_token(response: HTTPManagerResponse) -> void:
	if not response.successful:
		push_error("Request error.")
		return
	
	var data = response.parse()
	
	# Save the tokens from 'data' (access_token and refresh_token)
```