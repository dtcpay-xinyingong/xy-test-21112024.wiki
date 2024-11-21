```mermaid
sequenceDiagram
    participant User
    participant Server
    participant Database
    User ->> Server: Request
    Server ->> Database: Query
    Database -->> Server: Response
    Server -->> User: Response
```
