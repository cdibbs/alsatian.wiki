## `.toHave`
Recursively asserts over the expected object's properties.

The following example demonstrates several ways of making these assertions.

```typescript
  Expect(viewModel).toHave({
    username: /exampleuser\d+/,
    email: e => Expect(e).toMatch(/\w+\@example.com/),
    academicInfo: {
      gpa: g => g > 3.5,
      type: "Graduate Student"
    }
  });
```

## `.toHaveAll`

Like `.toHave`, except that it requires (at compile time) all properties to be specified, not only a subset. Failure to do so will result in compile-time errors. This helps ensure that your tests stay up-to-date with any model changes.