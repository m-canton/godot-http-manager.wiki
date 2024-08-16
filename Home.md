# Introduction

Build your API requests using resources!

There are two main resources to create:
- [SceneManagerClient:](/m-canton/godot-http-manager/wiki/Clients) One for each host (domain, IP, different ports).
- [SceneManagerRoute:](/m-canton/godot-http-manager/wiki/Routes) One for each client URI (`/posts` with `GET` method, `/posts/{id}` with `POST` method).

When you have these resources, you can start to request using the following code:

```gdscript
const A_ROUTE := preload("res://path/to/route.tres") # SceneManagerRoute resource

func _start_request() -> void:
    A_ROUTE.create_request({
        a_url_param = "value"
    }).start([func(response): print(response.parse())])
```

- `HTTPManagerRoute.create_request()` param are the url params as `Dictionary`. It supports `null`, `bool`, `int`, `float`, `String` and `Array` values. Do not use nested `Array`.
- `SceneManagerRequest.start()` method has an optional param to set listeners (complete, success, failure).

# Project Tips

I recommend following these guidelines:
- Do not edit the `addons/http_manager` folder. Things will disappear when you want to update the plugin.
- In the folder where you store your scenes and scripts, which can be called `src`, add the directory `addons/http_manager`. For each different API, create a subfolder here where you add:
    - `HTTPManagerClient` resource. Sometimes you want to store multiple clients due to API versions: `/v1`, `/v2`
    - `routes` subfolder that contains all the `HTTPManagerRoute`s for this client.

# Body

While `HTTPManagerRequest` has the `set_body()` method to add the body to a request, there are the `set_urlencoded_body` and `set_json_body` variants to speed up the process.

```gdscript
request.set_urlencoded_body({
    a_body_param = "hello",
    other_param = 3,
})

request.set_body("a text", MIME.Type.TEXT)
```

**Remark:** `request.set_body({ param = data }, MIME.Type.URL_ENCODED)` only set the MIME type. `set_urlencoded_body` uses a client parser.

# Listeners

`SceneManagerRequest.start()` has an optional argument to pass listeners (callables with `HTTPManagerResponse` argument) for complete, success and failure.

```gdscript
# On complete. Handle success with 'HTTPManagerResponse.successful'.
request.start(_on_complete)

# Success and failure independents.
request.start([_on_success, _on_failure])

# Use a Dictionary instead.
request.start({
    HTTPManagerRequest.Listener.COMPLETE: _on_complete,
    HTTPManagerRequest.Listener.SUCCESS: _on_success,
    HTTPManagerRequest.Listener.FAILURE: _on_failure,
})
```