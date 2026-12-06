# Composite Pattern Example

A small TypeScript example of the **Composite** design pattern. It uses a game-inventory theme: a sword is a simple item and a chest holds other items. The repository has two versions of the same scenario so you can compare them:

- `itens.ts`: a naive version **without** the pattern.
- `itens_composite.ts`: the same scenario rebuilt **with** the Composite pattern.

Each script serializes a list of objects to a JSON file.

> Identifiers, output messages and data in the code are in Portuguese (for example, `Espada` = sword, `Bau` = chest, `salvar` = save, `itens` = items).

## What is the Composite pattern?

Composite is a structural design pattern. It lets you compose objects into tree structures and then work with those structures as if they were individual objects.

It has two basic kinds of elements that share a common interface:

- **Leaves**: simple elements with no children. In this code, items such as a sword.
- **Containers (composites)**: complex elements that can hold leaves and other containers. In this code, chests.

Because a container can hold both leaves and other containers, you can build a recursive, nested, tree-like structure and handle every node the same way.

## How this example models it

### Without the pattern: `itens.ts`

- `Espada` (sword) is a plain class with `nome` (name) and `dano` (damage).
- `Bau` (chest) has a `nome` and an `itens: any[]` array, plus `adicionarItem(item: any)`.
- There is no shared interface. Items are typed as `any`, and a plain object literal (a healing potion) is added to the chest.
- The whole array is passed straight to `JSON.stringify`, so the output has no information about what type each object is.

### With the pattern: `itens_composite.ts`

| Role | Type | Notes |
| --- | --- | --- |
| Component | `interface Item` | Declares `salvar(): any` (save/serialize). |
| Leaf | `class Espada implements Item` | `salvar()` returns `{ tipo: "Espada", nome, dano }`. |
| Composite | `class Bau implements Item` | Holds `itens: Item[]`, has `adicionarItem(item: Item)`, and its `salvar()` calls `salvar()` on each child to serialize the subtree recursively. |
| Ad-hoc leaf | object literal | A potion is added as `{ salvar: () => ({ tipo: "Poção", ... }) }`, which shows that anything satisfying the `Item` interface can join the tree. |

The client code treats every object the same way. It calls `objetos.map((objeto) => objeto.salvar())` without checking whether an object is a sword or a chest.

```mermaid
classDiagram
    class Item {
        <<interface>>
        +salvar() any
    }
    class Espada {
        +nome: string
        +dano: number
        +salvar()
    }
    class Bau {
        +nome: string
        +itens: Item[]
        +adicionarItem(item: Item)
        +salvar()
    }
    Item <|.. Espada
    Item <|.. Bau
    Bau o--> "*" Item : itens
```

## Tech stack

- **TypeScript** (`typescript` ^5.7.2), compiled to CommonJS / ES2016 (see `tsconfig.json`, strict mode enabled)
- **Node.js**, using the built-in `fs` module to write the JSON files
- `ts-node` (^10.9.2) and `@types/node` as dev dependencies

`package.json` also lists `prompt-sync` and `@types/prompt-sync` as dependencies, but no source file uses them.

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) and npm

### Install

```bash
git clone https://github.com/JoaoOLMdev/Composite-pattern-example.git
cd Composite-pattern-example
npm install
```

### Run

`package.json` defines no npm scripts. Use one of the options below.

Run the TypeScript sources directly with `ts-node`:

```bash
npx ts-node itens.ts            # version without the pattern  -> writes objetos.json
npx ts-node itens_composite.ts  # Composite version             -> writes objetos_composite.json
```

Or compile with `tsc` and run the generated JavaScript. `tsconfig.json` sets no `outDir`, so the `.js` files are written next to the `.ts` files:

```bash
npx tsc
node itens.js
node itens_composite.js
```

Compiled `.js` files are already committed, so `node itens.js` and `node itens_composite.js` also work without compiling.

Both scripts print `Objetos salvos com sucesso!` ("Objects saved successfully!") when they finish.

## Example output

Both scenarios build the same objects: a "Espada de Fogo" (Fire Sword, damage 50) and a "Bau do Tesouro" (Treasure Chest) containing an "Espada de Gelo" (Ice Sword, damage 40) and a "Poção de Cura" (Healing Potion).

**Without the pattern** (`objetos.json`): the objects are dumped as they are, with no type information:

```json
[
  { "nome": "Espada de Fogo", "dano": 50 },
  {
    "nome": "Bau do Tesouro",
    "itens": [
      { "nome": "Espada de Gelo", "dano": 40 },
      { "nome": "Poção de Cura", "raridade": "Comum" }
    ]
  }
]
```

**With the Composite pattern** (`objetos_composite.json`): each node serializes itself and adds a `tipo` (type) field, and the chest serializes its children recursively:

```json
[
  { "tipo": "Espada", "nome": "Espada de Fogo", "dano": 50 },
  {
    "tipo": "Bau",
    "nome": "Bau do Tesouro",
    "itens": [
      { "tipo": "Espada", "nome": "Espada de Gelo", "dano": 40 },
      { "tipo": "Poção", "nome": "Poção de Cura", "raridade": "Comum" }
    ]
  }
]
```

The real files use 2-space indentation with one property per line. They are condensed here for readability.

## Project structure

```
.
├── itens.ts                 # Scenario without the Composite pattern
├── itens.js                 # Compiled output of itens.ts
├── itens_composite.ts       # Scenario using the Composite pattern
├── itens_composite.js       # Compiled output of itens_composite.ts
├── objetos.json             # Output of itens.ts
├── objetos_composite.json   # Output of itens_composite.ts
├── package.json
├── package-lock.json
└── tsconfig.json
```

## Advantages

- **Working with complex trees is easier.** Polymorphism and recursion do the work. In this example, `Bau.salvar()` serializes any amount of nesting without special cases.
- **Open/Closed Principle.** You can add new element types without breaking existing code that works with the object tree. The potion literal in `itens_composite.ts` shows this: any object with a `salvar()` method fits in.

## Disadvantages

- It can be hard to design a common interface for classes whose behavior differs a lot. Sometimes you have to make the component interface so general that it becomes hard to understand.

## Conclusion

The Composite pattern works well when objects can contain other objects in a tree. It is also fairly rigid, because it is designed specifically for tree structures. Its uses are narrow, but it solves the problem it was built for very well.

## Video

A video walkthrough of this example is available here:
https://drive.google.com/file/d/1n_JuY4R1WssbNnVlzTSqMZybW7CBv_tf/view?usp=drive_link
