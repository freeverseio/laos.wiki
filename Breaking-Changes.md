# List of breaking changes

### v4.0.0 -> vX.x.x (due on Tuesday Nov 21)

1. Change of pattern in Evochain ([full speficification](https://github.com/freeverseio/laos/issues/149))
    * Previously, all methods and events were done to the same `precompileAddress = 0x0000000000000000000000000000000000000403`).
    * Now, there will only be 1 method (and the corresponding event) at `precompileAddress`: `createCollection`.
    * Now, instead of returning `uint64 collectionId`, it will return `address collectionAddress`. If you were parsing events, the new event includes this new type.
    * Now, the rest of methods and events will be available at the newly created `collectionAddress`.

Summary:
```
BEFORE:
1. 0x0000000000000000000000000000000000000403.createCollection(owner) ===> get collectionId
2. 0x0000000000000000000000000000000000000403.mintWithExternalURI(collectionId, slot, ....)

NOW:
1. 0x0000000000000000000000000000000000000403.createCollection(owner) ===> get collectionAddress
2. collectionAddress.mintWithExternalURI(slot, ....)
```

* To create collections => interact with the `0x...403` contract, use this [new ABI](https://github.com/freeverseio/laos/blob/main/ownership-chain/precompile/evolution-collection-factory/contracts/EvolutionCollectionFactory.sol)

* To mint & evolve => interact with the newly created contracts, use this [new ABI](https://github.com/freeverseio/laos/blob/main/ownership-chain/precompile/evolution-collection/contracts/EvolutionCollection.sol)


2. The order of some of the input arguments in those methods, as well as in the emitted events has changed. This also implies that the signature (topic0) of some events may have changed. Check the [full spec](https://github.com/freeverseio/laos/issues/149) to verify the methods your DApp was using. Note as well that some arguments of the events that were not indexed before are indexed now.

3. The Universal Location format will be fully specified, most likely, during Nov 17th. Find it here: [Universal Location Format Spec](https://github.com/freeverseio/laos/issues/177)


