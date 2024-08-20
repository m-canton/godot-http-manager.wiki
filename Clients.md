A `SceneManagerClient` is a resource type where you defines a host to resquest.

The [restful_api.tres](https://github.com/m-canton/godot-http-manager/blob/main/addons/http_manager/test/restful_api/restful_api.tres) file is an example.

## Data

`SceneManagerClientData` indicates a subpath to store client data in a `client.ini` file. It is relative to `HTTPManagerClient.get_clients_dir()`. You can set this resource in `data` property.

If a client route has auth enabled, it can store the data here. **Work in progress:** It stores cache file references.

## Constraints

To add contraints you must add a set in `constraint_sets` since the inspector. You can add different constraint set and set active index with `constraint_current_set`. If you want to activate the first set, then you set index `0`.

Within a set, there is a `constraints` property to add different constraints.

### Constraint types

- `SceneManagerConstraintRequest` has `requests` and `seconds` properties to indicate how many requests for that number of seconds. You can add multiple times this constraint because there are APIs where a maximum number of requests per second and another maximum per minute are indicated.

    Also you can add different methods to handle constraints for these.