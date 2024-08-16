# Introduction

You use `HTTPManagerRequest.start()` to start a request. Alternatively, you can use `HTTPManagerRequest.oauth2()` to create a local oauth 2.0 redirect that allows the data to be captured. When you call `HTTPOAuth2.start()`, it internally uses `OS.shell_open()` to open the URL in your browser and listen to the port specified in the `oauth2()` method.

# Authorization Code Grant with PKCE

`HTTPOAuth2.pcke_codes()` generates random verifier and challenge codes to use them in an API authorization.

```gdscript
const PORT := 8120 # Choose a free port.
const PCKE_METHOD := HTTPOAuth2.PCKEMethod.PLAIN

var _client_id := "XXX"
var _client_secret := "YYY"
var _codes := HTTPOAuth2.pcke_codes(128, PCKE_METHOD)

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
		code_challenge = _pcke_codes.get(HTTPOAuth2.PCKECode.CHALLENGE, ""),
		code_challenge_method = HTTPOAuth2.pcke_method_to_string(PCKE_METHOD)
	}).oauth2(PORT).set_redirect_html(doc.text).start(_on_auth)


func _on_auth(response: HTTPManagerResponse) -> void:
	var data = response.parse()
	
	var code # Get authorization code from 'data' string
	
	_auth_token(code).start(_on_auth_token)


func _auth_token(code: String) -> HTTPManagerRequest:
	var route: HTTPManagerRoute = load("res://path/to/route/auth_token.tres")
	return route.create_request().set_urlencoded_body({
		grant_type = "authorization_code",
		code = code,
		code_verifier = _pcke_codes.get(HTTPOAuth2.PCKECode.CHALLENGE),
	}).set_basic_auth(_client_id, _client_secret)


func _on_auth_token(response: HTTPManagerResponse) -> void:
	if not response.successful:
		push_error("Request error.")
		return
	
	var data = response.parse()
	
	# Save the tokens from 'data' (access_token and refresh_token)
```