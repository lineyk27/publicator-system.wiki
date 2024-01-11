# Architecture

Architecture is implemented as monolith client-server architecture.

![image](https://github.com/lineyk27/publicator-system/assets/46594958/3d3214b6-9eed-4807-85b6-5d3dd4e13187)
Server side has such structure:
- Infrastructure - program realization for db access:
    - Configurations
    - Entities
    - Interfaces
    - Migrations
    - Seed
- ApplicationCore - program realization of main logic
    - Contracts
    - DTO
    - Exceptions
    - Helpers
    - Services
- Presentation - program realization for api interactions
    - Controllers
    - Handlers
    - Helpers
    - RequestModels
    - ResponseModels
- Client side of application has such structure:
    - Actions
    - API
    - Components
    - Reducers