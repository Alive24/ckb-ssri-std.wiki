## Key Points
- **Public Module Traits**: By implementing public traits defined in [`ckb_ssri_sdk::public_modules_traits`](https://docs.rs/ckb_ssri_sdk/0.1.1/ckb_ssri_sdk/public_module_traits/index.html) such as `UDT`, you will be able to receive first class infrastructure support in the system.
- **Optional Implementation**: All SSRI methods are optional and you can simply return `Err(SSRIError::SSRIMethodsNotImplemented)` if you don't want to implement any method within the traits.
- **Customized Traits**: By defining your own traits, you can declare a set of SSRI interfaces and allow other developers to interact with your SSRI compliant contract with great flexibity. 
- **Fallback vs SSRI Path Routing**: By `should_fallback()`, SSRI calls are identified and redirected to the matching SSRI functions.
- **Serialization and Deserialization**: At the moment, we would be doing serialization and deserialization manually in the entry macro `ssri_methods!` but in the future it would be automatic.
- **Transaction/Data Validations and Generations/Calculations All in the Contract**: No need to implement assembling and calculation logics repeatedly in your dApps: they can be done both in the contract more efficiently and reliably.
- **Best Experience with `@ckb-ccc/ssri` and `@ckb-ccc/udt`**: First class SDK like `@ckb-ccc/udt` provides all-rounded approaches to interact with SSRI compliant contracts and even beyond without the necessity to handle detailed procedures such as (de)serialization and RPC calling. Alternatively, you can also build your own SDK for your own smart contracts by extending `ssri.Contract` (In the future, automatic code generation of corresponding SDK during `ckb-script-template` scaffolding and compilation with `build.rs` would be available).

## Tips
- [`pausable-udt`](https://github.com/ckb-devrel/pausable-udt) is a real production level contract (instead of a pseudo-project) that is fully SSRI compliant and production ready which exemplifies all use cases that SSRI protocool covers and the recommended way to organize your code.
- Response of the SSRI call should be returned by `write` at the end of the whole contract:
```rust
let pipe = pipe()?;
write(pipe.1, &res)?;
Ok(())
```

## Full Walkthrough with Example: [`pausable-udt`](https://github.com/ckb-devrel/pausable-udt)
### Preparation
- Create your contract with [`ckb-script-templates`](https://github.com/cryptape/ckb-script-templates)
- Add [`ckb_ssri_sdk`](https://docs.rs/ckb_ssri_sdk/0.1.1/ckb_ssri_sdk/) to dependencies.
```toml
[dependencies]
ckb_ssri_sdk = "0.1.0"
```
### Code Organization and Routing
- [`pausable-udt`](https://github.com/ckb-devrel/pausable-udt) provides an example of how to organize your code as you comply with SSRI; you might want to further adjust them, but the key in organizing for SSRI compliant contract is:
  - Main function should act as an controller function for both regular transacation validation logics and SSRI modules; see in [`contracts/pausable-udt/src/main.rs`](https://github.com/ckb-devrel/pausable-udt/blob/master/contracts/pausable-udt/src/main.rs).
  - You put your contract validation logics in a singleton fallback function which import functions specifically designed for verifications (e.g., [`UDT.verify_mint`](https://github.com/ckb-devrel/pausable-udt/blob/d0ba395f9d212cb6abbb121aaf6b40ebb978e261/contracts/pausable-udt/src/fallback.rs#L34C5-L34C39)).
- As being SSRI-compliant, one contract can implement arbitrary combinations of module traits (either public ones or customized ones), we would need a singleton struct to represent the SSRI-compliant contract. See in [`contracts/pausable-udt/src/modules.rs`](https://github.com/ckb-devrel/pausable-udt/blob/master/contracts/pausable-udt/src/modules.rs)
- Organize all the errors within a singleton of error Enum would help you properly indicate where the problem is. See in [`contracts/pausable-udt/src/error.rs`](https://github.com/ckb-devrel/pausable-udt/blob/master/contracts/pausable-udt/src/error.rs)

### SSRI Implmentations
- For each method in a trait as we expose them for SSRI calls, there are several attributes that determines how they should be called and what to expect, including:
  - `level: "code" | "script" | "cell" | "transaction"`: The required running level context for each method; authors can adjust the level for each function based on their own way of implementation;
  - `transaction: bool`: Whether this function would return a transaction object that caller can build a transaction upon. In most cases if chainning/bundling transactions is recommended, it should accept an `tx: Option<Transaction>` as the first argument.
- By default, each method in a trait would be parsed as `"code"` level and not returning transaction if no method attribute is specified. You can specify by using macro like `#[ssri_method(level = "script", transaction = true)]`.
  - NOTE: At the moment, this way of specification is only for documentation; as `ckb_ssri_sdk` develops, it would be parsed automatically in generating `Node.js` bindings.
- By default, methods with a name starting with `"verify_"` and `"internal_"` would not be exposed automatically.
### Syscalls
- Almost all `syscalls` are available in the SSRI modules if the required running level is satisfied in the context (though the `index` and `Source` is predefined as in [[EN/CN] Script-Sourced Rich Information - 来源于 Script 的富信息](https://talk.nervos.org/t/en-cn-script-sourced-rich-information-script/8256)).
- In SSRI-VM, additional `syscall` are available which would provide much more capability; see in [`ckb_ssri_sdk::utils::high_level`](https://docs.rs/ckb_ssri_sdk/0.1.1/ckb_ssri_sdk/utils/high_level/index.html) and [`ssri-server/src/ssri_vm.rs`](https://github.com/Alive24/ssri-server/blob/master/src/ssri_vm.rs)

