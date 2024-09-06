# Introduction

# Groups

`HTTPManagerAPIGroup` allows to split requests. You can create a subfolder in routes directory which contains:
- `HTTPManagerRoute` resources,
- `api.gd` script that extends `HTTPManagerAPIGroup`.

After you add this line in your main `api.gd`:

```gdscript
var posts := preload("routes/posts/api.gd").new()
```

Then editor autocompletes methods when you use `_api.posts.`.