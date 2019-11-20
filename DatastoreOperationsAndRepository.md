In order to abstract the Cloud Datastore operation the `inversify-datastore` provides some interfaces and wrapper classes to communicate it.

## Repositories

Mapping repositories to access your Cloud Datastore entities is very easy.

```ts
import { repository } from 'datastore-inversify';

@repository(User)
class UserRepository<User> extends BaseRepository<User> {
}
```

A `BaseRepository` implements all methods from `interfaces.CrudRepository<T>`:

```ts
export interface CrudRepository<T> {

    /**
     * Check if the given ID belongs to an entity in Cloud Datastore.
     * @param id the id of the entity.
     * @param ns the optional namespace for this operation.
     */
    exists(id: any, ns?: Namespaced): Promise<boolean>;

    /**
     * Check if the given queryRequest returns any result in Cloud Datastore.
     * @param queryRequest
     */
    exists(queryRequest?: QueryRequest): Promise<boolean>;

    /**
     * Get an entity based on a id.
     * @param id the id of the entity.
     * @param ns the optional namespace for this operation.
     */
    findById(id: any, ns?: Namespaced): Promise<T>;

    /**
     * Finds objects by using a Cloud Datastore query.
     * @param queryRequest
     */
    findAll(queryRequest?: QueryRequest): Promise<T[]>;

    /**
     *
     * @param ids
     * @param ns the optional namespace for this operation.
     */
    findAllById(ids: any[], ns?: Namespaced): Promise<T[]>;

    /**
     * Saves an instance of an object to Cloud Datastore.
     * @param t nstance the instance to save.
     * @param ns the optional namespace for this operation.
     */
    save(t: T, ns?: Namespaced): Promise<T>;

    /**
     * Saves multiple instances of objects to Cloud Datastore.
     * @param ts entities the objects to save.
     * @param ns
     */
    saveAll(ts: T[], ns?: Namespaced): Promise<T[]>;

    /**
     *  Delete an entity from Cloud Datastore.
     * @param t
     * @param ns the optional namespace for this operation.
     */
    remove(t: T, ns?: Namespaced): Promise<boolean>;

    /**
     * Delete an entity from Cloud Datastore.
     * @param id the id of the entity.
     * @param ns the optional namespace for this operation.
     */
    remove(id: any, ns?: Namespaced): Promise<boolean>;

    /**
     * Delete multiple entities from Cloud Datastore.
     * @param t
     * @param ns the optional namespace for this operation.
     */
    removeAll(t: T[], ns?: Namespaced): Promise<boolean>;

    /**
     * Delete multiple IDs from Cloud Datastore.
     * @param id the id of the entity.
     * @param ns the optional namespace for this operation.
     */
    removeAll(id: any[], ns?: Namespaced): Promise<boolean>;
  }
```

## Namespaced

`Namespaced` is the class that allows your operation be multi namespace, and all methods from `CrudRepository` already have it as an optional parameter, and also the `QueryRequest` extends that class.

## QueryRequest

`QueryRequest` is the basic object wrapping the query options and it can be used to elaborate some simple queries.

```ts
const req = new QueryRequest()
    .withNamespace(namespace)
    .withFilter(Filter.create(myProperty, Operator.EQUAL, myValue))
    .withFilter(Filter.create(myProperty, Operator.GREATER_THAN, myValue))
    .withFilter(Filter.create(myProperty, Operator.GREATER_THAN_OR_EQUAL, myValue))
    .withFilter(Filter.create(myProperty, Operator.LESS_THAN, myValue))
    .withFilter(Filter.create(myProperty, Operator.LESS_THAN_OR_EQUAL, myValue))
    .withFilter(Filter.create(myProperty, Operator.HAS_ANCESTOR, myValue))
    .withStart(startToken)
    .withOrder(Order.create(myProperty, true))
    .withLimit(limit);
```




