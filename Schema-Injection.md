# Schema Injection
To provide typings for components, `sJSON` and `Woah` provide schema injection.

```rust
use woah::item::components::v1_20_0::DisplayName;

@Item {
    id = "some:id";
    components = sjson! {
        :@DisplayName {
            value = "hi".to_string()
        },
        // can be mixed with raw sJSON too
        custom:component {
            // ...
        }
    };
}
```
Even though this is a feature, it is experimental and the schemas are auto-generated.
It is still recommended to use raw `sjson!`, even if you lose just a bit of typing.