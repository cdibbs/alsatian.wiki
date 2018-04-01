The Fluent API for entities provides a language for describing whole entities. In other words, where [property assertions][props] deal with an entity's specific properties, entity assertions talk about the whole entity, itself. This page describes the available methods.

**Note:** contextual aliases (e.g., .that.[alias]) exist for each method, but functionally, the methods are the same. The aliases exist to make the API's grammar a little easier on the eyes. 😃 

## .to.equal

Compares the contextual entity with an expected entity. By default, the comparison is shallow and strictly equal (===).

```typescript
equal(expected: T, eqType: EqType = EqType.strictly): FluentMatcherCore<T, TParent>
```

### Example

```typescript
Expect(returnVal).to.equal(3.14);
Expect(viewModel).to.have(p => p.prop).that.equals(3.14);
```

A number of aliases exist for readability.

```
strictlyEqual(expected: T): FluentMatcherCore<T, TParent>;
looselyEqual(expected: T): FluentMatcherCore<T, TParent>;
deeplyEqual(
        expected: T,
        eqType: EqType.strictly | EqType.loosely = EqType.strictly
    ): FluentMatcherCore<T, TParent>;
deepStrictlyEqual(expected: T): FluentMatcherCore<T, TParent>;
deepLooselyEqual(expected: T): FluentMatcherCore<T, TParent>;
```
### Comparison types

EqType can be one of `deepStrictly`, `deepLoosely`, `loosely`, `strictly`.

## .to.beDefined

```typescript
beDefined(): FluentMatcherCore<T, TParent>;
```

## .to.match

```typescript
match(matcher: RegExp): FluentMatcherCore<string, TParent>
```

## .to.throw

```typescript
throw(): FluentMatcherCore<Error, TParent>;
throw<TError extends Error>(errorType?: {
        new(...args: Array<any>): TError;
    }): FluentMatcherCore<TError, TParent>;
```

## .to.satisfy

```typescript
satisfy(
        predicate: (t: T) => boolean
    ): FluentMatcherCore<T, TParent>;
```

## .to.beInstanceOf

```typescript
beInstanceOf(expectedType: {
        new(): any;
    }): FluentMatcherCore<T, TParent>
```

## .to.have

Existence-checks the selected property and narrows the fluent context to its value.

```typescript
have<R>(selector: (t: T) => R): FluentMatcherCore<R, T>;
```

### Example

```typescript
Expect(myModel).to.have(p => p.prop).that.equals(42);
```

[props]: property-assertions "Property assertions wiki page"