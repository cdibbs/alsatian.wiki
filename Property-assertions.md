## `.with.properties`
Ensures the expected object contains the provided subset of properties with their corresponding value assertions.

The following example illustrates several ways of making these assertions.

```typescript
  Expect(viewModel)
    .with.properties({
      username: /exampleuser\d+/,
      email: e => Expect(e).to.match(/\w+\@example.com/),
      academicInfo: {
        gpa: g => g > 3.5,
        type: "Graduate Student"
      }
    });
```

## Negation

`Expect(value).not.with.properties` will verify that each of the property assertions does not hold.

## `.with.allProperties`

The `allProperties` method functions much like `properties` except that it requires all properties to be specified, not only a subset. Failure to do so will result in compile-time errors. This helps ensure that your tests stay up-to-date with any model changes.