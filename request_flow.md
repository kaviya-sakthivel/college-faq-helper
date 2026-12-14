
# Figure 7 – One Web Request

```mermaid
flowchart LR
    A["Browser<br/>asks for /"] --> B["Flask<br/>finds the route"]
    B --> C["Function<br/>builds the page"]
    C --> D["Browser<br/>shows it"]
```
