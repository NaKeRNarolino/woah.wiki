# Generators
Generators are implementations of `PackGenerator`. `Woah`, by default, provides the `WoahBedrockGenerator`, a default bedrock schema generator.
However, you are not limited to that, as you can implement the trait to create custom generators.
<br>
The trait features all the stages of code generation, with relevant data (e.g. `build_items` gives you the registered items list.).
`build_prepare` is also there to setup the project structure in it.
As you could realize, generators are also responsible for IO operations (designed that way, as other schemas you might want to generate might not follow the bedrock structure).
<br>
All the methods also provide the `Target` they are called for, which you can use(`target.path()`) to figure out where to call your IO operations.
### Using custom generators
Implement the `generators` function of your `PackImplementation`.

```rust
fn generators(&self) -> Vec<Arc<dyn PackGenerator>> {
    vec![
        WoahBedrockGenerator.generator(), // if you don't implement this method, it defaults to only this default generator
        YourCoolCustomGenerator.generator()
    ]
}
```