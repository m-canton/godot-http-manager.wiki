# Introduction

You use `HTTPManagerRequest.start()` to start a request. Alternatively, you can use `HTTPManagerRequest.oauth2()` to create a local oauth 2.0 redirect that allows the data to be captured. When you call `OAuth2.start()`, it internally uses `OS.shell_open()` to open the URL in your browser and listen to the port specified in the `oauth2()` method.

# Authorization Code Grant with PKCE

`OAuth2PKCE.generate_codes()` generates random code verifier and code challenge to use them in API authorization.

```gdscript
const PORT := 8120 # Choose a free port.
const PKCE_METHOD := OAuth2PKCE.Method.PLAIN

var _client_id := "XXX"
var _client_secret := "YYY"
var _codes := OAuth2PKCE.generate_codes(128, PKCE_METHOD)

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
		code_challenge = _pcke_codes["code_challenge"],
		code_challenge_method = OAuth2PKCE.method_to_string(PKCE_METHOD)
	}).oauth2(PORT).set_redirect_html(doc.text).start(_on_auth)


func _on_auth(response: HTTPManagerResponse) -> void:
	var data = response.parse()
	
	var code # Get authorization code from 'data' string
	
	_auth_token(code).start(_on_auth_token)


func _auth_token(code: String) -> HTTPManagerRequest:
	var route: HTTPManagerRoute = load("res://path/to/route/auth_token.tres")
	return route.create_request().set_body({
		grant_type = "authorization_code",
		code = code,
		code_verifier = _pcke_codes["code_verifier"],
	}, MIME.Type.URL_ENCODED).set_basic_auth(_client_id, _client_secret)


func _on_auth_token(response: HTTPManagerResponse) -> void:
	if not response.successful:
		push_error("Request error.")
		return
	
	var data = response.parse()
	
	# Save the tokens from 'data' (access_token and refresh_token)
```