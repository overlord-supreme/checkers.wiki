


# Component Diagram


## In Mermaid
- This is not currently supported: [Component Diagram #1462](https://github.com/mermaid-js/mermaid/issues/1462)
- PlantUML *does* support this: [Component Diagram](https://plantuml.com/component-diagram)


## [Test](https://plantuml.com/component-diagram)

### Basic Source Code
```mermaid
@startuml
customer - [Customer]
dataAccess - [Customer]

order - [Order]
dataAccess - [Order]

a - [Persistence]
b - [Persistence]

accessControl - [Security]
encryption - [Security]

[OnlineShopping] ..> customer
[OnlineShopping] ..> order

[Customer] -> a
[Order] -> a

[Customer] -> accessControl
[Order] -> accessControl
@enduml
```

### Bad Rendering
![Bad Component Diagram!](bad-component-diagram.png)

### What it Should Look Like
![Good Component Diagram!](https://wcs.smartdraw.com/component-diagram/img/component-diagram-basic.jpg?bn=1510011169)



