The FluentExpect API begins after an expect with a core set of selectors and modifiers. They are listed, here.

## with

Begin talking about properties, e.g., `.with.properties`, `.with.elements`, etc. Passes along any negation.

## without

A far-prettier alias for `.not.with`. You're welcome.

## to

Begin talking about whole entities (as opposed to properties). E.g., `.to.equal`, `.to.match`, `.to.satisfy`, etc. Passes along any negation.

## that

A contextual alias for `to`. Available only when narrowing the scope is possible/meaningful.

### Example:

```typescript
Expect(val).to.have(p => p.prop).that
```

## not

Negates subsequent context, e.g., `Expect(val).not.to.equal(3)`.

## maybe

Facilitates parameterized testing (e.g., `@TestCase`).

### Example:
```typescript
Expect(lambda).maybe(ok).to.throw()
```

## and

A no-op that helps grammatically beautify.

## lastContextualValue

Unwraps the contextual value from the Expect framework, and returns it. Useful mainly for debugging.

```typescript
let propVal = Expect(val).to.have(p => p.prop).lastContextualValue;
```