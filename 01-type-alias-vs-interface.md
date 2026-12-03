# Type Alias vs Interface in TypeScript

## Introduction

When I started learning TypeScript, I found that both `type` and `interface` are used to define object structures. At first, they looked almost the same to me. However, they have some differences that are important to understand.

## Detailed Explanation with Code Examples

An Interface is mainly used to describe the structure of an object. It tells us what properties an object should have.

```ts
interface Student {
    name: string;
    age: number;
}

const student: Student = {
    name: "Alamin",
    age: 21
};
```

A Type Alias can also define an object structure. But it can do more than that. We can use it for strings, numbers, unions, and intersections.

```ts
type Student = {
    name: string;
    age: number;
};

type ID = string | number;
```

One important difference is that Interfaces support declaration merging. This means we can declare the same Interface more than once, and TypeScript combines them. Type Aliases do not support this feature.

We can also extend an Interface using `extends`, while Type Aliases can combine types using the `&` operator.

## Conclusion

Both Type Alias and Interface are useful in TypeScript. I would use Interface when working with object structures, especially when they may need to be extended. I would use Type Alias when I need unions, intersections, or other custom types. Understanding both makes writing TypeScript code easier.
