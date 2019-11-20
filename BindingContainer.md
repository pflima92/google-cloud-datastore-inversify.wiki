Configure the inversify container in your composition root as usual.

Then, you will need an instance of `Datastore` to bind. 

```ts
import { Container } from 'inversify';
import { TYPES } from 'inversify-datastore';

// set up container
let container = new Container();

// set up datastore
let datastore = new Datastore();

// set up bindings
container.bind(TYPES.Datastore).toConstantValue(datastore);

// Bind your repositories...
container.bind<UserRepository>(UserRepository).toSelf();
```

> **Attention**: Do not forget to bind your datastore with the binding `TYPES.Datastore` from the roor `inversify-datastore`.
