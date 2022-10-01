```mermaid
erDiagram

 model{
}
admin{
}
 Like {
string article
string user
stirng timestamp 
}

Article {
string title
string text
string timestamp
}
```

```mermaid
classDiagram
model <|-- Like: 
model <|-- Article: 
admin <|-- Like: 
admin <|-- Article: 