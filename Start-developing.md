# Start developing
To start developing with Woah, first create a `struct` for the add-on and implement the `PackImplementation` trait. Implement the `metadata` and `targets` methods. Also call `Woah::pack` in the main function.
<br>
> Woah is an edition-agnostic edition, and even though it's default API focuses on Bedrock, the Bedrock schemas can be generated into any custom formats, with custom generators. That'll be covered later.
> > Because of that, the metadata specifically has a `bedrock_specific` field, because it's only a requirement from the default `WoahBedrockGenerator`.

Below, the `woah!` procedural macro is used. It features a small DSL for initializing data. More on that in the `Woah Macro` file.
```rust
struct Addon;

impl PackImplementation for Addon {
    fn initialize(&self, events: &core::PackProcessingEvents) {
        // we'll look at it later   
    }

    fn metadata(&self) -> PackMetadata {
        woah! {
            @PackMetadata {
                name = "WoahTest";
                version = (1, 0, 0);
                author = "NaKeR";
                description = "Smth";
                additional = @AdditionalMetadata {
                    bedrock_specific = @BedrockSpecificMetadata {
                        min_engine_version = (1, 26, 40);
                        script_modules = vec![
                            @ScriptModule {
                                // you can also use strings for this!
                                name = ScriptModuleName::Server;
                                version = (2, 8, 0);
                                // you can also use `SemVer::new_beta()` for beta versions
                            },
                            @ScriptModule {
                                name = ScriptModuleName::Ui;
                                version = (2, 1, 0);
                            }
                        ];
                    };
                };
            }
        }
    }

    fn targets(&self) -> Vec<Arc<dyn BuildTarget>> {
        vec![
            // this is a bedrock target, built for generating bedrock BP/RP formats
            BedrockTarget::local("./woah/test").target()
        ]
    }
}

// now we'll wrap it all!
fn main() {
    Woah::pack(Addon);
}
```

Running this already will build an empty pack at the target's build path.

# Add an item!
Remember the initialize method we left empty? That's where all the registering happens.
Let's now implement it.
<br>
An important part are pack processing events. To register an Item, we should subscribe to the `item_registration` event from `PackProcessingEvents`, provided by the initialize method.
```rust
fn initialize(&self, events: &core::PackProcessingEvents) {
    events.item_registration.subscribe(|reg| {
        reg.register_item(
            woah! {
                @Item {
                    id = ("woah", "test"); // "woah:test" works too!
                    components = sjson! { // this is the format the components are defined!
                        minecraft:display_name = $name
                        minecraft:icon {
                            default = "icon:id"
                        }
                    };
                }
            }
        )
    });
    
    events.client_item_registration.subscribe(|reg| {
        let mut sprite = Sprite::read("./textures/item.png");
        // assuming you have a textures folder of course
        reg.register_texture(
            ItemTexture::new(
                "icon:id".into(),
                sprite
            )
        )
    });
}
```
The component format here is called **sJSON** and is provided by (my other) library `eo`. You can learn more about the sJSON format on the `eo` wiki.
So, calling this with the previously existing code will result in an item file being generated in `BP/items`, as well as the sprite being put into the pack.