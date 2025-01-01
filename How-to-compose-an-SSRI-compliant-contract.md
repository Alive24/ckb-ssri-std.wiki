## Key Points
- **Public Module Traits**: By implementing public traits defined in [`ckb_ssri_sdk::public_modules_traits`](https://docs.rs/ckb_ssri_sdk/0.1.1/ckb_ssri_sdk/public_module_traits/index.html) such as `UDT`, you will be able to receive first class infrastructure support in the system.
- **Optional Implementation**: All SSRI methods are optional and you can simply return `Err(SSRIError::SSRIMethodsNotImplemented)` if you don't want to implement any method within the traits.
- **Customized Traits**: By defining your own traits, you can declare a set of SSRI interfaces and allow other developers to interact with your SSRI compliant contract with great flexibity. 
- **Fallback vs SSRI Path Routing**: By `should_fallback()`, SSRI calls are identified and redirected to the matching SSRI functions.
- **Serialization and Deserialization**: At the moment, we would be doing serialization and deserialization manually in the entry macro `ssri_methods!` but in the future it would be automatic.
- **Best Experience with `@ckb-ccc/ssri` and `@ckb-ccc/udt`**: First class SDK like `@ckb-ccc/udt` provides all-rounded approaches to interact with SSRI compliant contracts and even beyond without the necessity to handle detailed procedures such as (de)serialization and RPC calling. Alternatively, you can also build your own SDK for your own smart contracts by extending `ssri.Contract` (In the future, automatic code generation of corresponding SDK during `ckb-script-template` scaffolding and compilation with `build.rs` would be available).

## Tips
- [`pausable-udt`](https://github.com/ckb-devrel/pausable-udt) is a real production level contract (instead of a pseudo-project) that is fully SSRI compliant and production ready which exemplifies all use cases that SSRI protocool covers and the recommended way to organize your code.
- Use fallback function before your SSRI logics or you might risk overhead.
- Response of the SSRI call should be returned by `write` at the end of the whole contract:
```rust
let pipe = pipe()?;
write(pipe.1, &res)?;
Ok(())
```

## Full Walkthrough with Example: `UDT.symbol` and `UDT.transfer`
### Preparation
- Create your contract with [`ckb-script-templates`](https://github.com/cryptape/ckb-script-templates)
- Add [`ckb_ssri_sdk`](https://docs.rs/ckb_ssri_sdk/0.1.1/ckb_ssri_sdk/) to dependencies.
```toml
[dependencies]
ckb_ssri_sdk = "0.1.0"
```
