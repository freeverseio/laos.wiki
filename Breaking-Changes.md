# List of breaking changes

### v4.0.0 -> vX.x.x (due on Tuesday Nov 21)

* Change of pattern in Evochain ([full speficification](https://github.com/freeverseio/laos/issues/149))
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
