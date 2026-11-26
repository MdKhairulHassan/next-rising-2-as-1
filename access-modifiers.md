# Access Modifiers in TypeScript OOP: Public, Private, Protected, and Readonly Explained

## Introduction

Access modifiers are important features of Object-Oriented Programming (OOP) in
TypeScript. They control how class properties and methods can be accessed or
modified. TypeScript provides four commonly used modifiers: `public`, `private`,
`protected`, and `readonly`. Understanding them helps developers write secure,
organized, and maintainable code.

## Detailed Explanation

**1. Public Modifier**

The `public` modifier allows properties and methods to be accessed from
anywhere, including inside and outside the class. It is the default access
modifier in TypeScript.

```ts
class User {
  public name = 'John';
}

const user = new User();
console.log(user.name); // John
```

**2. Private Modifier**

The `private` modifier restricts access to a property or method within its
declaring class. It cannot be accessed directly from outside the class or its
subclasses.

```ts
class Account {
  private balance = 5000;
}
```

**3. Protected Modifier**

The `protected` modifier allows access within the declaring class and its
subclasses, but not from external objects.

```ts
class Person {
  protected age = 25;
}

class Employee extends Person {
  showAge() {
    console.log(this.age);
  }
}
```

**4. Readonly Modifier**

The `readonly` modifier allows a property to be assigned only during declaration
or inside the constructor. After initialization, its value cannot be reassigned.

```ts
class Product {
  readonly id: number;

  constructor(id: number) {
    this.id = id;
  }
}
```

## Conclusion

Access modifiers help control data visibility and protect class properties from
unauthorized access. Use `public` for accessible members, `private` for internal
implementation, `protected` for inheritance-based access, and `readonly` for
values that should not be reassigned after initialization. Choosing the
appropriate modifier improves encapsulation, maintainability, and overall code
quality.
