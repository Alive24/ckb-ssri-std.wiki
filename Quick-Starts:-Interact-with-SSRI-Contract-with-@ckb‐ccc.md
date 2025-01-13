> The following guide uses UDT and Pausable UDT as example and assume you're using the playground environment which provides the signer. Your signer would be different based on your project setup.

## Example 1: Prepare and Setup a UDT instance

1. Create or setup your project with CCC (see guide [here](https://docs.ckbccc.com/index.html#md:quick-start-with-create-ccc-app-recommended))

2. Setup your Rust environment (see guide [here](https://rustup.rs/)), and then clone and run your local [ckb-devrel/ssri-server](https://github.com/ckb-devrel/ssri-server)

```shell
git clone https://github.com/ckb-devrel/ssri-server.git
cd ssri-server
RUST_LOG=ssri_server=debug cargo run
# By default, the server will listen on port 9090 but you can configure it at config.toml
```

3. Prepare the `OutPoint` of your SSRI-compliant UDT script.

```ts
import { ccc } from "@ckb-ccc/ccc";
import { signer } from "@ckb-ccc/playground";
// Note: Your signer would be different based on your project setup.

const pudtOutPoint = {
  txHash: "0x0249cf2465fb69a350ddabbbe59bc0795ea1e2a21066aabb5126c92acdebf6e4",
  index: 0,
};
```

If your UDT script is deployed with Type ID, the following way would allow you to get the `OutPoint` programmatically even if the script gets upgraded:

```ts
const findCellResult = await signer.client
  .findCells({
    script: {
      // TypeID Code Hash. Don't change
      codeHash:
        "0x00000000000000000000000000000000000000000000000000545950455f4944",
      hashType: "type",
      // TypeID args. Change it to the args of the Type ID script of your UDT
      args: "0x738072698a31dab785b1b464e0a0aa06d2c8ab5dd52ea8a36a759cbf83301977",
    },
    scriptType: "type",
    scriptSearchMode: "exact",
  })
  .next();
const pudtOutPoint: ccc.OutPointLike = {
  txHash: (findCellResult.value as ccc.Cell).outPoint.txHash,
  index: (findCellResult.value as ccc.Cell).outPoint.index,
};
```

4. Prepare the Type script object of your UDT. You can provide the code hash yourself by copying from the explorer, or get it programmatically from the `OutPoint` of your UDT script.

```ts
const pudtCodeCell = await signer.client.getCell(pudtOutPoint);
const pudtContractCellType = pudtCodeCell?.cellOutput.type;
if (!pudtContractCellType) {
  throw new Error("pudt contract cell type not found");
}
const ownerScript = (await signer.getRecommendedAddressObj()).script;
const pudtType = ccc.Script.from({
  codeHash: pudtContractCellType?.hash(),
  hashType: "type",
  args: ownerScript.hash(),
});
```

5. You have everything ready, now you can create an instance of your UDT and interact with it.

```ts
const executor = new ccc.ssri.ExecutorJsonRpc("http://localhost:9090");
const pudt = new ccc.udt.Udt(pudtOutPoint, pudtType, { executor });
const pudtName = await pudt.name();
const pudtSymbol = await pudt.symbol();
const pudtDecimals = await pudt.decimals();
const pudtIcon = await pudt.icon();
console.log(pudtName, pudtSymbol, pudtDecimals, pudtIcon);
console.log(pudtName);
// {"res":"PUDT with external pauseable data cell","cellDeps":[]}
console.log(pudtSymbol);
// {"res":"PUDT","cellDeps":[]}
console.log(pudtDecimals);
// {"res":6,"cellDeps":[]}
console.log(pudtIcon);
// {"res":"data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDgiIGhlaWdodD0iNDgiIHZpZXdCb3g9IjAgMCA0OCA0OCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPGNpcmNsZSBjeD0iMjQiIGN5PSIyNCIgcj0iMjQ ......


```

The same script might have implemented multiple SSRI traits or sub-traits at the same time, but you can instantiate the same script arbitrarily with different traits as long as the script implemented the traits you want.

```ts
const pudt = new ccc.udt.UdtPausable(pudtOutPoint, pudtType, { executor });
const pudtEnumeratePaused = await pudt.enumeratePaused();
console.log(pudtEnumeratePaused);
// {"res":["0xb5202efa0f2d250af66f0f571e4b8be8b272572663707a052907f8760112fe35","0xa320a09489791af2e5e1fe84927eda84f71afcbd2c7a65cb419464fe46e75085"],"cellDeps":[{"txHash":"0x98c37eabc1672c4a0a30c0bb284ed49308f0cb58b0d8791f44cca168c973e7da","index":"0"}]}
```

## Example 2: Generate and Send a Transaction through SSRI

1. Some of the methods allows you to generate a transaction object directly while taking care of most of the details for you. You just need to follow the guidance of the docs provided via your IDE.

```ts
const receiverA =
  "ckt1qzda0cr08m85hc8jlnfp3zer7xulejywt49kt2rr0vthywaa50xwsq2jk6pyw9vlnfakx7vp4t5lxg0lzvvsp3c5adflu";

const { script: lockA } = await ccc.Address.fromString(
  receiverA,
  signer.client
);

const pudtMintTx = (await pudt.mint(signer, [
  {
    to: lockA,
    amount: 1000000000000000000,
  },
])).res;
```

Many of these methods also allow you to pass in a previous `ccc.TransactionLike` object as the second argument, which allows you for example to mint multiple UDT cells in a single transaction.

```ts
const receiverB =
  "ckt1qzda0cr08m85hc8jlnfp3zer7xulejywt49kt2rr0vthywaa50xwsqflz4emgssc6nqj4yv3nfv2sca7g9dzhscgmg28x";
const { script: lockB } = await ccc.Address.fromString(
  receiverB,
  signer.client
);
const combinedMintTx = (await pudt.mint(
  signer,
  [
    {
      to: lockB,
      amount: 2000000000000000000,
    },
  ],
  pudtMintTx.res
)).res;
```

2. You only need to complete the inputs of the transaction just like processing any other transactions with CCC.

```ts
await combinedMintTx.completeFeeBy(signer);
// Note: You need to connect your wallet for this.
const combinedMintTxHash = await signer.sendTransaction(combinedMintTx);

console.log(combinedMintTxHash);
// 0x134ea745ef72ec83fd9ca389721290f22a49ec6a86be6a8b7c39b2b3f2875b1e
```
