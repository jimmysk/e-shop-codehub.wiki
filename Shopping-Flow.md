[Shopping Flow](https://mermaidjs.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiZ3JhcGggVERcbkEoKFVzZXIpKSAtLT4gQihWaWV3IENhdGVnb3JpZXMgYW5kIFByb2R1Y3RzKVxuQiAtLT4gQ3tBZGQvUmVtb3ZlIFByb2R1Y3RzIFRvIENhcnR9XG5DIC0tPnxDb250aW51ZSBTaG9wcGluZ3wgQlxuQyAtLT58Q2hlY2sgT3V0fCBFe0lzIFVzZXIgTG9nZ2VkIEluP31cbkUgLS0-IHxZZXN8IEYoUHJvY2VlZCB0byBjaGVjayBvdXQpXG5FIC0tPiB8Tm98IEcoTG9naW4pXG5GIC0tPiBIKENoZWNrIE91dClcbkcgLS0-IHwgU3VjY2VzcyB8IEgoQ2hlY2sgT3V0KVxuRyAtLT4gfCBGYWlsZWQgfCBFKElzIFVzZXIgTG9nZ2VkIEluPylcbkggLS0-IEkoTW92ZSBDYXJ0IHRvIE9yZGVyICYgT3JkZXIgSXRlbXMpXG5JIC0tPiBKKChQcm9jZXNzIEVuZCkpXG4iLCJtZXJtYWlkIjp7InRoZW1lIjoiZGVmYXVsdCJ9fQ)

```
graph TD
A((User)) --> B(View Categories and Products)
B --> C{Add/Remove Products To Cart}
C -->|Continue Shopping| B
C -->|Check Out| E{Is User Logged In?}
E --> |Yes| F(Proceed to check out)
E --> |No| G(Login)
F --> H(Check Out)
G --> | Success | H(Check Out)
G --> | Failed | E(Is User Logged In?)
H --> I(Move Cart to Order & Order Items)
I --> J((Process End))
```