Welcome to the Google Cloud Datastore InverisfyJs. 

Use the sidebar on the right. If you're not sure what to look at, why not take a look at the Getting Started?

## Installing

You can install `inversify-datastore` using npm:

```sh
npm install inversify inversify-datastore reflect-metadata --save
```

## The Basics

### Step 1: Decorate your repository

To use a class as a "repository" for your node app, simply add the `@repository` decorator to the class. 

```ts
import { entity, id, repository } from 'datastore-inversify';

@entity('UserKind')
class User {
    @id
    id: string;
    name: string;
}

@repository(User)
class UserRepository<User> extends BaseRepository<User> {
}
```

### Step 2: Configure container

Configure the inversify container in your composition root as usual.

```ts
import { Container } from 'inversify';

// set up container
let container = new Container();

// set up datastore
let datastore = new Datastore();

// set up bindings
container.bind<Datastore>(Datastore).toConstantValue(datastore);

// Bind your repositories
container.bind<UserRepository>(UserRepository).toSelf();

// Bind your components
container.bind<FooService>('FooService').to(FooService);

@injectable()
class FooService {

    repository: UserRepository;

    constructor(@inject(UserRepository) repository: UserRepository){
        this.repository = repository;
    }
}
```