# Start developing
To start developing with Woah, first create a `struct` for the add-on and implement the `AddonStartupPoint` trait. Implement the `metadata` and `build_path` methods. Also call `Woah::addon` in the main function.

```rust
struct Addon;

impl AddonStartupPoint for Addon {
    fn initialize(&self, events: &core::AddonRegistrationEvents) {
        /* we'll leave this empty for now */
    }

        fn metadata(&self) -> AddonMetadata {
            AddonMetadata::new(
                "Woah!!!", // Name
                SemVer::new(1, 0, 0), // Add-on version
                "NaKeR", // Author
                "Empty description.", // Description
                SemVer::new(1, 21, 80), // Min. Engine Version
                vec![ // Script modules
                    ScriptModule::new(
                        "@minecraft/server", // Module name
                        SemVer::new_beta(2, 0, 0) // Module version
                    ),
                    ScriptModule::new(
                        "@minecraft/server-ui",
                        SemVer::new_beta(2, 0, 0)
                    )
                ]
            )
        }

        fn build_path(&self) -> PathBuf {
            PathBuf::from("./woah/test/")
        }
    }

    fn main() {
        Woah::addon(Addon);
    }
```

Running this already will build an empty pack at `build_path`.

# Adding items
Remember the initialize method we left empty? That's where all the registering happens.
Let's now implement it.
<br>
An important part are Registration events. To register an Item, we should subscribe to the `item_registration` event from `AddonRegistrationEvents`, provided by the initialize method.
```rust
fn initialize(&self, events: &core::AddonRegistrationEvents) {
    events.item_registration.subscribe(|reg| { // for all the listeners it provides the ItemRegistry
        reg.register_item(
		    Item::new( // Well provide a new Item instance
                        ("x", "test").into(), // Item identifier, can also be built using Identifier::new
                        sjson! { // The components, more about them below
                            minecraft:damage {
                                value = 7
                            },
                            minecraft:display_name {
                                value = "Test of sJSON as a primary component writing method"
                            },
                            minecraft:icon = "item_icon"
                        }
                    )
		 );
    })
}
```
Here you can see that the components are provided in a weird format. The format here is called **sJSON** and is provided by (my other) library `eo`. You can learn more about the sJSON format on the `eo` wiki.
So, calling this with the previously existing code will result in an item file being generated in BP/items/