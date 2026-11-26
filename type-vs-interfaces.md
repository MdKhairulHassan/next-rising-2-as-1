# Type Aliases vs Interfaces in TypeScript: Key Differences and When to Use Them

## Introduction

TypeScript provides two common ways to define custom types: `type` aliases and
`interface`. Both help developers describe object structures and improve type
safety. Although they appear similar, they have important differences in
flexibility, extensibility, and functionality.

## Detailed Explanation

**1. Defining Object Structures**

Both `type` and `interface` can define object properties.

```ts
interface User {
  name: string;
  age: number;
}

type Product = {
  name: string;
  price: number;
};
```

For basic object definitions, both work similarly.

**2. Declaration Merging**

Interfaces support declaration merging, meaning multiple declarations with the
same name are automatically combined.

```ts
interface User {
  name: string;
}

interface User {
  email: string;
}
```

Now, `User` contains both `name` and `email`. However, type aliases cannot be
declared multiple times with the same name.

**3. Union and Intersection Types**

Type aliases support union and intersection types, making them more flexible for
complex type definitions.

```ts
type Status = 'success' | 'error';

type Admin = User & {
  role: string;
};
```

Interfaces cannot directly represent union types, but they can extend other
interfaces.

**4. Extensibility**

Interfaces use the `extends` keyword, whereas type aliases commonly use
intersection (`&`) to combine existing structures.

```ts
interface Admin extends User {
  role: string;
}
```

## Conclusion

Choose `interface` when defining object structures, reusable contracts, and
extensible APIs. Choose `type` when working with unions, intersections,
primitives, tuples, or complex type compositions. Both are useful, and the best
choice depends on your application's requirements and coding conventions.
