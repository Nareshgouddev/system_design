# system_design
# Low Level Design (LLD) Notes

## 1. The Difference Between DSA and LLD

- **DSA (Data Structures and Algorithms):** DSA focuses on solving isolated problems using specific algorithms. For example, searching an array is an isolated problem solved by Binary Search, and finding the shortest path on a map can be solved using Dijkstra's algorithm.
- **LLD (Low Level Design):** LLD is the process of building a complete, structured application around these DSA solutions.

> **Analogy:** If DSA is the brain of an application, LLD is the skeleton.

## 2. Object-Oriented Approach vs. Algorithmic Approach

Illustrated using a ride-booking app example ("Quick Ride") to show how an LLD expert thinks differently than a DSA expert.

- A developer who only knows DSA will immediately jump to finding algorithms — such as mapping the city as a graph to find routes, or using a Min-Heap (Priority Queue) to find the closest rider to a user.
- An LLD expert will first identify the objects or entities in the system — such as `User`, `Rider`, `Location`, `Notifications`, and `Payment`. They design the architecture, figure out how these objects interact, and address data security before writing any algorithms.

## 3. The Three Core Pillars of LLD

When building the low-level architecture of an application, a developer must focus on three primary principles:

1. **Scalability** — Writing code in a way that allows the application to sustain and handle millions of users seamlessly without breaking.
2. **Maintainability** — Code must be structured so that adding new features is easy and does not introduce bugs into older features. The code should also be easily debuggable.
3. **Reusability** — Code should follow a plug-and-play model and avoid being "tightly coupled" to a single application. For example, notification systems, payment gateways, or delivery-mapping algorithms should be built so they can easily be extracted and reused in a different app (like reusing Uber's mapping logic for a food delivery app like Zomato).

## 4. What is NOT LLD (LLD vs. HLD)

To fully understand LLD, it is important to know what it does not cover — this falls under **High Level Design (HLD)**.

- LLD focuses on the **internal structure of the code** (objects, classes, interactions).
- HLD focuses on the **broader system architecture**, which includes:
  - Choosing the application's tech stack (e.g., Java Spring Boot).
  - Deciding which database to use (e.g., SQL, NoSQL, or a hybrid model).
  - Managing server scaling to handle bulk traffic after deployment.
  - Cost optimization to ensure you are not paying for unnecessary cloud servers when user traffic drops.
