Build your API requests using resources!

There are two main resources to create:
- [SceneManagerClient:](/m-canton/godot-http-manager/wiki/Clients) One for each host (domain, IP, different ports).
- [SceneManagerRoute:](/m-canton/godot-http-manager/wiki/Routes) One for each client endpoint (`/posts` with `GET` method, `/posts/{id}` with `POST` method).

When you have these resources, you can start to request using the following code:

```gdscript
const A_ROUTE := preload("res://path/to/route.tres") # SceneManagerRoute resource

SceneManagerRequest.create_from_route(A_ROUTE).start({

}).completed.connect(_on_request_completed)

func _on_request_completed(response: SceneManagerResponse) -> void:
    var data = response.parse()
    print(data)
```

`start` method from `SceneManagerRequest` has an optional param that sets the url params with a `Dictionary`. It supports `null`, `bool`, `int`, `float`, `String` and `Array` values. Do not use nested `Array`.