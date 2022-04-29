# About

- This document is used to describe the expected behavior of the whole system 
- Diagram visualization is inspired by the **C4 model** 

# System Context

- ![system context](./diagrams/system_context.png)

# Containers & Components

- ![High level components](./diagrams/component_high_level.png)

- ![Detailed components](./diagrams/component_detailed.png)

## Explanation 

### Order Request Service

### Price Display Service

### User Service

- Each user should have:
  - Unique id 
  - Money amount
- User service should support:
  - Basic authentication
  - Get money for user
  - Decrement money amount
- Recommended storage is `Redis`

### Matching Engine

### Event Log Service

### Directory Service
