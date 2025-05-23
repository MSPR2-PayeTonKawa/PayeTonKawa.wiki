```mermaid
graph TD
    %% Centre
    subgraph Center [CI/CD + Message Broker]
        CICD(CI/CD)
        MB(Message Broker)
    end

    %% Product Container
    subgraph ProductContainer [Product Container]
        ProductFront([API Doc - Product])
        ProductAPI(Product API)
        ProductDB[(Product DB)]
        ProductFront --> ProductAPI
        ProductAPI --> ProductDB
    end

    %% Order Container
    subgraph OrderContainer [Order Container]
        OrderFront([API Doc - Order])
        OrderAPI(Order API)
        OrderDB[(Order DB)]
        OrderFront --> OrderAPI
        OrderAPI --> OrderDB
    end

    %% Customer Container
    subgraph CustomerContainer [Customer Container]
        CustomerFront([API Doc - Customer])
        CustomerAPI(Customer API)
        CustomerDB[(Customer DB)]
        CustomerFront --> CustomerAPI
        CustomerAPI --> CustomerDB
    end

    %% Connexions CI/CD
    CICD --> ProductAPI
    CICD --> OrderAPI
    CICD --> CustomerAPI

    %% Connexions Message Broker
    MB <--> ProductAPI
    MB <--> OrderAPI
    MB <--> CustomerAPI

```