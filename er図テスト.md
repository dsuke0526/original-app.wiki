```mermaid
erDiagram

users {
  string name
  string email
  integer age
}

book {
  string name
  string title
}
````

クラス図
```mermaid
classDiagram

users <|-- book: cool
```