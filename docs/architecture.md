# Architecture Overview

This project separates concerns into distinct layers so core business rules stay independent from framework details:

- **Domain / Business Rules:** Entities, validations, and core policies with no framework coupling.
- **Application / Services:** Use cases orchestrating domain rules and workflows.
- **Infrastructure / Adapters:** Database repositories, HTTP controllers, authentication providers, and external APIs.
