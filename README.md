# Console Text Editor

A text editor that runs entirely in the console, written in C++. Built around a layered document model and a hand-rolled string class rather than the STL `std::string`.

## Structure

The document is organized as a hierarchy:

```
document → chapter → section → paragraph → line → characters
```

Supporting classes:

- **`myString`** — a custom string implementation
- **`Document`** — top-level container with editing operations
- **`mode`** — editor modes/state

## Features

- Insert and delete characters at a cursor position (`insertAt`, `deleteAt`)
- Insert and delete whole lines
- Navigate by line index and column
- Load and save to a text file

## Build & run

- **Visual Studio:** open `Text Editor.sln` and run.
- **Command line:**
  ```bash
  g++ -std=c++17 *.cpp -o editor
  ./editor
  ```
