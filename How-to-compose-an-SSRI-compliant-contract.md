## Key Points
- By `should_fallback()`, SSRI calls are identified and redirected to the matching SSRI functions.
- At the moment, we would be doing serialization and deserialization manually in the entry macro `ssri_methods!` but in the future it would be automatic.
- Response of the SSRI call should be returned by `write`:
```rust
let pipe = pipe()?;
write(pipe.1, &res)?;
Ok(())
```

## Full Walkthrough with Example: `UDT.symbol` and `UDT.transfer`
### Preparation
- Create your contract with [ckb-script-templates](https://github.com/cryptape/ckb-script-templates)
