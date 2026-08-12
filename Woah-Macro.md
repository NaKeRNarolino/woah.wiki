# `woah!`
`woah!` is the macro used to initialize structs. It's powered by the builder pattern, so you can use it like that if you want. Here's a side-by-side bellow.
```rust
// macroless
Block::builder()
    .id("custom:block_id")
    .format_version((1, 26, 0))
    .components(sjson! {})
    .build().unwrap()

// with the macro
woah! {
    @Block {
        id = "custom:block_id";
        format_version = (1, 26, 0);
        components = sjson! {};
    }
}
```
The syntax is pretty simple, all the elements are of type `Into<T>` so implicit conversions are present. Structs are denoted with the `@` operator, it can also be used recursively like this.
```rust
woah! {
    @Entity {
        id = "cool:entity";
        components = sjson! {};
        properties = vec![
            @EntityProperty {
                id = "a:b";
                client_sync = true;
                property = @EntityEnumProperty {
                    values = map vec!["a", "b", "c"];
                    default = "a";
                }
            }
        ];
    //...
    }
}
```
This also shows the special `map` keyword, which applies `Into<T>::into` to elements of an iterator.