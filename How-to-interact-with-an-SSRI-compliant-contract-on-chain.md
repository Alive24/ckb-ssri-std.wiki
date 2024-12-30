## Key Points
- **How SSRI Works (TLDR)**: Interaction with SSRI on chain is essentially done through calling an SSRI server through HTTP requests with the correct payload, and it would:
  - Obtain the latest contract binary by the `OutPoint` provided;
  - Execute the binary locally in `ckb-vm` with additional arguments;
  - Provide services for `syscalls` in the contract in the SSRI convention;
  - Provide additional SSRI-only `syscalls` which allows obtaining information on the chain required for the operation;
  - Return the response with serialized desired data;
- **What you need to make SSRI Call**:
  - A running instance of  `ssri-server` (locally or remotely)
  - The live `OutPoint` of the contract code (ideally deployed with TypeID so you can get it programmatically by findCellWithType)
  - The identifier (e.g. `UDT.symbol`) of the SSRI function to call.
  - The types of the SSRI function arguments and reponse.
  - The running level context required for the call (Code, Script, Cell, Transaction) which should be labelled in the contract.
  - @ccc/ssri is preferred but you can call through raw HTTP requests if you can handle serialization and deserialization properly.

## Running `ssri-server`
- Clone https://github.com/Alive24/ssri-server
- Run the following command:
```shell
RUST_LOG=ssri_server=debug cargo run
```

## Making an SSRI Call with `@ccc/ssri`:
- Run the demo in [`@ccc/ssri` Demo](https://github.com/Alive24/ccc/tree/master/packages/demo): Interactive demo modules in `React` to make SSRI calls; enter `SSRI` by the navigator or use http://localhost:3000/connected/SSRI;
- Open the demo source code at https://github.com/Alive24/ccc/blob/master/packages/demo/src/app/connected/(tools)/SSRI/page.tsx to see how an SSRI call is assembled in `@ccc/ssri` and converted to a raw HTTP POST call to the `ssri-server`;


## Full Walkthrough with Example: `UDT.symbol` and `UDT.transfer`





## References
> [`[EN/CN] Script-Sourced Rich Information - 来源于 Script 的富信息`](https://talk.nervos.org/t/en-cn-script-sourced-rich-information-script/8256): General introduction to SSRI.
>
> [`pausable-udt`](https://github.com/Alive24/pausable-udt): The first fully SSRI compliant and production ready contract that exemplifies all use cases that SSRI protocool covers.
>
> [`@ccc/ssri` Demo](https://github.com/Alive24/ccc/tree/master/packages/demo): Interactive demo modules in `React` to make SSRI calls
>
> [`ssri-server`](https://github.com/ckb-devrel/ssri-server): Server for calling SSRI methods.
>
> [`ckb_ssri_sdk`](https://github.com/Alive24/ckb_ssri_sdk) : Toolkit to help developers build SSRI-Compliant smart contracts on CKB by providing public Module Traits which would receive first party infrastructure support across the ecosystem, such as CKB Explorer, JoyID wallet, etc, and useful utility functions and macros to simplify the experience of building SSRI-Compliant contract.
>
> [`ckb_ssri_cli`](https://github.com/Alive24/ckb_ssri_cli): Command Line Interface for general users, moderators, and devs to interact with SSRI-Compliant Contracts deployed on CKB Network. Also exemplifies how to interact with SSRI compliant contract in Node.js.
>
> [`ssri-test`](https://github.com/Hanssen0/ssri-test): First prototype of SSRI-Compliant contract.