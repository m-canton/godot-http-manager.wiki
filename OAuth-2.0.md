# Introduction

You use `HTTPManagerRequest.start()` to start a request. Alternatively, you can use `HTTPManagerRequest.oauth2()` to create a local oauth 2.0 redirect that allows the data to be captured. When you call `HTTPOAuth2.start` it internally uses `OS.open_shell()` to open the URL in your browser and listens to the port specified in the `oauth2()` method.

# Authorization Code Grant
 with PKCE

`HTTPOAuth2.pcke_codes()` generates random verifier and challenge codes to use them in the API authorization.