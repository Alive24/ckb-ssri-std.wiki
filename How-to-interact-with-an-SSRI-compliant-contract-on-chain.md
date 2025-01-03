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
  - `@ckb-ccc/ssri` and `@ckb-ccc/udt` would provide much better experience but you can call through raw HTTP requests if you can handle serialization and deserialization properly. Refer to [`ckb_ssri_cli`](https://github.com/Alive24/ckb_ssri_cli) as it does not rely on `@ckb-ccc/ssri` or `@ckb-ccc/udt` if you have to do so.

## Running `ssri-server`
- Clone https://github.com/Alive24/ssri-server
- Run the following command:
```shell
RUST_LOG=ssri_server=debug cargo run
```

## Making an SSRI Call with `@ccc-ckb/ssri` and `@ccc-ckb/udt`:
- Run the demo in [`@ckb-ccc/demo`](https://github.com/Alive24/ccc/tree/master/packages/demo): Interactive demo modules in `React` to make SSRI calls; enter `SSRI` by the navigator or use http://localhost:3000/connected/SSRI;
- Open the demo source code at https://github.com/Alive24/ccc/blob/master/packages/demo/src/app/connected/(tools)/SSRI/page.tsx to see how an SSRI call is assembled in `@ckb-ccc/udt` which is based on `@ckb-ccc/ssri` and converted to a raw HTTP POST call to the `ssri-server`;
- At the moment, `UDT` and `UDTPausable` from `@ckb-ccc/udt` are fully supported through SSRI. If you are using `UDT` only, please import directly:
```ts
import { udt } from "@ckb-ccc/udt";
```
In the future, there will be built in TypeScript generation directly based on the Rust contract on compilation.

## Full Walkthrough `@ccc-ckb/udt` with of Example:
**Please Do Look into the Demo in [`@ckb-ccc/demo`](https://github.com/Alive24/ccc/tree/master/packages/demo)**

- To instantialize a `UDT` contract compliant with SSRI, you need to set up the SSRI server first, and also specify the OutPoint of the contract code. You can also directly instantialize a `UDTPausable` in the same way.
```ts
import { udt } from "@ckb-ccc/udt";

const { signer } = useApp();
const contractOutPointTx: ccc.Hex = "0x4e2e832e0b1e7b5994681b621b00c1e65f577ee4b440ef95fa07db9bb3d50269";
const contractOutPointIndex = 0;
const SSRIServerURL:string = "http://localhost:9090"

const testSSRIServer = new ssri.Server(signer.client, SSRIServerURL);
const testOutPoint = {
  txHash: contractOutPointTx,
  index: parseInt(contractOutPointIndex)
;

const udtContract = new udt.UDT(testSSRIServer, testOutPoint);
const udtPausableContract = new udt.UDTPausable(testSSRIServer, testOutPoint);
```
Alternatively, you can instantialize and `UDT` contract even if it's an `xUDT` contract by using `udt.UDT.fallbackToXudt` as constructor. However, this only works for `UDT` contract.
```ts
import { udt } from "@ckb-ccc/udt";
import { ccc } from "@ckb-ccc/ccc";

const { signer } = useApp();
const xudtTypeScript = await ccc.Script.fromKnownScript(
  signer.client,
  ccc.KnownScript.XUdt,
  "0xf8f94a13dfe1b87c10312fb9678ab5276eefbe1e0b2c62b4841b1f393494eff2",
); 

// Or you can instantialize your own Type Script if it is compatible with sUDT or xUDT behaviors.
const fallbackScript = {
  codeHash: xudtTypeScript.codeHash,
  hashType: xudtTypeScript.hashType as ccc.HashType,
  args: xudtTypeScript.args
} as ccc.Script;

const fallbackName: string = "SEAL for testing UDT";
const fallbackSymbol: string = "SEAL";
const fallbackDecimals: string = "6"

// TODO: When ckb-udt-indexer becomes available, providing fallbackScript would automatically retrieve name, symbol, and decimals.
const xudtFallbackContract = udt.UDT.fallbackToXudt(
  signer.client,
  fallbackScript,
  fallbackName,
  fallbackSymbol,
  BigInt(fallbackDecimals),
)
```
- The demo uses dynamic calling for you to try all different methods, and you can simply call a `UDT` method directly like this
```ts
const { signer } = useApp();

const udtSymbol = await udtContract.symbol();
const pauseList = await udtPausableContract.enumeratePased();

const userAddress = await signer.getRecommendedAddress();
const balanceOfUser = await xudtFallbackContract.balanceOf(userAddress);
```
- However, some of the methods would require running level context higher than the default `Code` level. As smart contracts can customize the required running level for each function arbitrarily, you shall obtain such requirement in either the TypeScript bindings (for example, in `@ckb-ssri/udt`, you will see tags including `Script`, `Cell`, `Transaction` in the documentation. For instance, `UDT.transfer` is like this:
```ts
  /**
   * Transfers UDT to specified addresses.
   * @param {ccc.Transaction | undefined} [tx] - Transfer on the basis of an existing transaction to achieve combined actions. If not provided, a new transaction will be created.
   * @param {ccc.Script} toLockArray - The array of lock scripts for the recipients.
   * @param {number[]} toAmountArray - The array of amounts to be transferred.
   * @param {ssri.CallParams} [params] - The parameters for the call.
   * @returns {Promise<{ tx: Transaction }>} The transaction result.
   * @tag Script - This method requires a script level call. The script is the target Type Script for the UDT.
   * @tag Mutation - This method represents a mutation of the onchain state and will return a transaction to be sent.
   * @tag Fallback - Supports xUDT fallback behavior when initialized with fallbackToXudt.
   */
  async transfer(
    tx: ccc.Transaction | undefined,
    toLockArray: ccc.Script[],
    toAmountArray: number[],
    params?: ssri.CallParams,
  ): Promise<ccc.Transaction>
```
... or from the source code of the smart contract
```rust
// #[ssri_method(level = "script", transaction = true)]
    fn transfer(
        tx: Option<Transaction>,
        to_lock_vec: Vec<Script>,
        to_amount_vec: Vec<u128>,
    ) -> Result<Transaction, Error>
```
To meet the required running level, you can provide the additional info in the last and optional argument `params` of each SSRI call.
- Some of the methods can return a half-built transaction that simplifies the experience of building one as it would automatically fill in key infos like additional `CellDeps` besides the contract code. After that, you only need to take care of the input.
```ts
const receiver = await signer.getRecommendedAddress();
// The sender script for change
const { script: changeLock } = await signer.getRecommendedAddressObj();
// Parse the receiver script from an address
const { script: receiverLock } = await ccc.Address.fromString(receiver, signer.client);

const usdiScript = {
  codeHash: "0xcc9dc33ef234e14bc788c43a4848556a5fb16401a04662fc55db9bb201987037",
  hashType: ccc.HashType.type,
  args: "0x71fd1985b2971a9903e4d8ed0d59e6710166985217ca0681437883837b86162f"
} as ccc.Script;

const codeCellDep : CellDepLike = {
  outPoint: {
    txHash: "0x4e2e832e0b1e7b5994681b621b00c1e65f577ee4b440ef95fa07db9bb3d50269",
    index: 0,
  },
  depType: 'code',
}

const transferTx = await udtContract.transfer([receiverLock], [100], { script: 
  {
    code_hash: usdiScript.codeHash,
    hash_type: usdiScript.hashType,
    args: usdiScript.args,
  } as ssri.Script
})

await transferTx.completeInputsByUdt(signer, usdiScript)
const balanceDiff =
  (await transferTx.getInputsUdtBalance(signer.client, usdiScript)) -
  transferTx.getOutputsUdtBalance(usdiScript);
if (balanceDiff > ccc.Zero) {
  cccTransferTx.addOutput(
    {
      lock: changeLock,
      type: usdiScript,
     },
     ccc.numLeToBytes(balanceDiff, 16),
  )
}
await transferTx.addCellDeps(codeCellDep)
await transferTx.completeInputsByCapacity(signer)
await transferTx.completeFeeBy(signer)
const transferTxHash = await signer.sendTransaction(transferTx)
```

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