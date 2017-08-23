# Errors

This page lists commonly encountered exceptions, their detailed descriptions and possible solutions.

## TypeMappingException

### Ambiguous member type

If the mapping process encounters a field or a method of a type that is:
* missing generic type parameters (e.g. `List` instead of `List<Item>`)
* an unbounded wildcard type (e.g. `List<?>`)
* an unresolved type variable (e.g. `List<T>` where `T` is unresolvable)
a `TypeMappingException` will be thrown by default.

**Example:**

```java
public class ItemHolder<T> {

    public T[] getItems() {...}

    public List getItemNames() {...}
}

GraphQLSchema schema = new GraphQLSchemaGenerator()
                .withOperationsFromSingleton(new ItemHolder<Book>()) //no explicit singleton type provided
                .generate();
```

1. In this case, the `items` field is impossible to map because the type of `T` (`Book` in the example) is lost due to [type erasure](http://www.baeldung.com/java-type-erasure) before the mapper can get a hold of it.  
To solve this, provide the type explicitly when registering an instance:

```java
//using TypeToken
schemaGenerator.withOperationsFromSingleton(new ItemHolder<Book>(), new TypeToken<ItemHolder<Book>>(){}.getType())
```
or

```java
//dynamically constructing the type
schemaGenerator.withOperationsFromSingleton(new ItemHolder<Book>(), TypeFactory.parameterizedClass(ItemHolder.class, Book.class))
```

The first approach uses the [THC pattern](http://gafter.blogspot.nl/2006/12/super-type-tokens.html) to provide a type literal.  
The second approach can be used when the type has to be [constructed dynamically](https://github.com/leangen/geantyref#creating-types-dynamically-using-typefactory).

If the type should also contain annotations e.g. `ItemHolder<@GraphQLNonNull Book>`, a similar technique can be used:

```java
//HAS TO BE DECLARED AT THE TOP LEVEL AND NOT INLINE DUE TO A BUG IN JDK8:
//https://stackoverflow.com/questions/39952812/why-annotation-on-generic-type-argument-is-not-visible-for-nested-type
private static final AnnotatedType beanType = new TypeToken<ItemHolder<@GraphQLNonNull Book>>(){}.getAnnotatedType();
//using TypeToken
schemaGenerator.withOperationsFromSingleton(new ItemHolder<Book>(), beanType)
```
`AnnotatedType`s can also be constructed dynamically using [`TypeFactory`](https://github.com/leangen/geantyref#creating-annotated-types-dynamically-using-typefactory).

2. To treat all missing argument as `Object` or apply custom type transformation logic, supply a `TypeTransformer`:

```java
schemaGenerator
    .withResolverBuilders(
        new AnnotatedResolverBuilder()
            .withTypeTransformer(new DefaultTypeTransformer(true, true))) //replace ambiguous filed and method types
```

### Ambiguous method parameter type
To disable this check and treat all missing types as `Object`, use:

```java
TypeTransformer transformer = new DefaultTypeTransformer(true, true);
schemaGenerator
    .withResolverBuilders(
        new AnnotatedResolverBuilder()
            .withTypeTransformer(transformer) //replace ambiguous filed and method types, as above
            .withResolverArgumentBuilder(new AnnotatedArgumentBuilder(transformer))) //replace ambiguous method parameter types
```
This configures the `DefaultTypeTransformer` to treat all raw types and unresolvable type variables as `Object` (and `Object` type is by default mapped to a complex scalar).

### Operation with multiple resolver methods with different types

If an operation has multiple resolver methods with different return types, a `TypeMappingException` is thrown by default as this situation usually arises out of accidental misconfiguration rather than intention.

**Example:**

```java
@GraphQLQuery(name = "numbers")
public ArrayList<Long> getLongs(String paramOne) {...}

@GraphQLQuery(name = "numbers")
public LinkedList<Double> getDoubles(String paramTwo) {...}
```
In this example, both methods resolve the same query, `numbers`, but they return different types.

If this is intentional, GraphQL SPQR can be configured to automatically infer the most specific common super type and use that for mapping. For the example above, the inferred type would be `AbstractList<Number>`. This is disabled by default because it can lead to surprising results if used unconsciously.

**Solution:**

To enable type inference, call e.g.

```java
GraphQLSchemaGenerator#withOperationBuilder(new DefaultOperationBuilder(DefaultOperationBuilder.TypeInference.LIMITED));
```

when generating the schema. This will still result in an exception if the detected types have no common ancestors except `Object`, `Cloneable`, `Serializable`, `Comparable` or `Annotation`.  
To allow unrelated types and treat them as `Object`, use `TypeInference.UNLIMITED` instead.

### Dynamic proxies

Spring and other frameworks implement their features by wrapping POJOs into dynamically generated proxies. When a proxied instance is inspected via reflection, the acquired information is likely to be misleading e.g. their class usually belongs to the default (nameless) package, unlike the original class. For this reason it is necessary to provide the correct type explicitly when registering such beans with the schema generator.

**Solution:**

Use the two (or three) argument version of `withOperationsFromSingleton` to provide the type explicitly:

```java
schemaGenerator.withOperationsFromSingleton(bookServiceBean, BookService.class)
```

or, if the type is generic (and/or requires annotations), use `TypeToken` or `TypeFactory`:

```java
schemaGenerator.withOperationsFromSingleton(genericServiceBean, new TypeToken<GenericService<Book>>(){}.getType())
```

### Generic top-level singletons

When an instance used in `withOperationsFromSingleton` is of a generic type e.g. `GenericService<Book>`, the full type must be provided explicitly, because in most cases the generic type information can not be extracted via reflection.

**Solution:**

Use the two (or three) argument version of `withOperationsFromSingleton` to provide the type explicitly:

```java
schemaGenerator.withOperationsFromSingleton(bookServiceBean, BookService.class)
```

or, if the type is generic (and/or requires annotations), use `TypeToken` or `TypeFactory`:

```java
schemaGenerator.withOperationsFromSingleton(genericServiceBean, new TypeToken<GenericService<Book>>(){}.getType())
```