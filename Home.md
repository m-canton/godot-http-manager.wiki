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