```mermaid 
erDiagram
    CUSTOMER {
        int id PK
        string name
        string username
        string firstName
        string lastName
        date createdAt
        object address
        object profile
        object company
    }
    
    ADDRESS {
        string postalCode
        string city
    }
    
    PROFILE {
        string firstName
        string lastName
    }
    
    COMPANY {
        string companyName
    }
    
    PRODUCT {
        int id PK
        string name
        date createdAt
        object details
        int stock
    }
    
    PRODUCT_DETAILS {
        string price
        string description
        string color
    }
    
    ORDER {
        int id PK
        int customerId FK
        date createdAt
    }
    
    ORDER_PRODUCT {
        int id PK
        int orderId FK
        int productId FK
        string name
        object details
        int stock
        date createdAt
    }
    
    MESSAGE {
        int id PK
        string type
        string content
        date createdAt
        string sourceService
        string targetService
        string status
    }
    
    CUSTOMER ||--o{ ORDER : places
    CUSTOMER ||--|| ADDRESS : has
    CUSTOMER ||--|| PROFILE : has
    CUSTOMER ||--|| COMPANY : has
    
    ORDER ||--o{ ORDER_PRODUCT : contains
    PRODUCT ||--o{ ORDER_PRODUCT : appears_in
    
    PRODUCT ||--|| PRODUCT_DETAILS : has
    
    CUSTOMER }|--o{ MESSAGE : "generates/receives"
    PRODUCT }|--o{ MESSAGE : "generates/receives"
    ORDER }|--o{ MESSAGE : "generates/receives"
```