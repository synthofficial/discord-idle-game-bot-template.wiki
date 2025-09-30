To create a database model, you can copy the example code below:

```
model User {
    userId String @id @unique
    level Int @default(1)
    experience Int @default(0)
    money Int @default(1000)

    @@map("users") //This is how the table will be named.

}
```

If you want to keep it clean, you can create a "schema" folder, and create a file per model.

Example:

```
├── src/
├── prisma/
│   ├── schema/
│   │   └── user.prisma
│   │   └── guild.prisma
│   │   └── tools.prisma
...
```
