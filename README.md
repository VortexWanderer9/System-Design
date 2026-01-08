

## 📌 What is System Design?

**System design** is about creating **high-level architectures** for applications that can handle millions of users and scale efficiently. It’s not just about writing code; it’s about thinking through how different parts of the system work together and can grow over time.

---

## 🛠️ Basic Concepts to Understand Before Jumping into Complex Designs

### 1. **GET Requests and Basic API Design**

In any system, **HTTP requests** are the basic way that the frontend communicates with the backend.

* **GET Request**: Retrieve data from the server.

  * Example: Requesting a list of blog posts from `/api/posts`.

### How It Works:

1. **Client (Browser or App)**: Sends a request to a server.
2. **Server**: Processes the request and returns data.
3. **Response**: Usually in **JSON** format.

```json
{
  "posts": [
    {"id": 1, "title": "My First Post", "author": "John Doe"},
    {"id": 2, "title": "Learning System Design", "author": "Jane Smith"}
  ]
}
```

---

## 🌐 2. **Load Balancing**

### What is Load Balancing?

Load balancing is used to distribute traffic evenly across multiple servers to ensure no single server becomes overwhelmed.

### Why It's Important:

* **Prevents server overloads**
* **Improves availability**
* **Ensures better response time** by balancing the load across multiple servers.

### How it works:

* The **Load Balancer** sits between the **clients** (users) and the **backend servers** (where the logic runs).
* When a request comes in, the load balancer decides which server to send the request to based on factors like current load, availability, etc.

### Types of Load Balancing:

1. **Round Robin**: Distributes requests evenly to all servers.
2. **Least Connections**: Sends traffic to the server with the least number of active connections.
3. **IP Hashing**: Sends requests from the same user (IP) to the same server for consistency.

### Example of Load Balancer in Action:

```plaintext
    Client Requests
        ↓
+-----------------------+
|    Load Balancer      | 
|   (Round Robin)       |
+-----------------------+
     /        |         \
   Server 1  Server 2  Server 3
```

---

## ⚡ 3. **Caching**

### What is Caching?

Caching is a way to **store frequently accessed data** in a fast-access memory to reduce the load on your main database and improve the **speed** of your system.

### Why It's Important:

* **Improves performance** by reducing the time it takes to fetch data.
* **Reduces database load** by serving data from the cache instead of querying the database every time.
* **Speeds up response times** for users.

### Types of Caching:

1. **In-Memory Caching**:

   * Uses memory (RAM) to store data.
   * **Redis** and **Memcached** are popular tools.
   * Example: Cache user profile data to avoid querying the database every time.

2. **Browser Caching**:

   * The browser stores static assets (images, stylesheets) so it doesn't have to download them every time.

3. **Content Delivery Network (CDN)**:

   * Distributes cached content across servers around the world to bring content closer to users, improving speed.

### Example of Caching Workflow:

1. **User requests**: Data for a post.
2. **Cache Check**: The system first checks if the data is in the cache.
3. **Cache Hit**: If the data is in the cache, it is returned directly, saving time.
4. **Cache Miss**: If the data isn't in the cache, the system queries the database and then stores the result in the cache for future use.

```plaintext
       +---------------+
       |  Load Balancer |
       +---------------+
             |
   +-----------------+
   |   Cache (Redis) |
   +-----------------+
             |
   +-----------------+
   |  Backend Server |
   +-----------------+
             |
   +-----------------+
   |  Database (SQL) |
   +-----------------+
```

---

## 🧩 4. **Horizontal vs Vertical Scaling**

### What is Scaling?

Scaling refers to the ability of a system to handle **increasing traffic** by adding resources (hardware, servers, etc.).

* **Horizontal Scaling** (Scaling Out): Adding more servers to the system to handle more traffic.
* **Vertical Scaling** (Scaling Up): Adding more power (CPU, RAM) to existing servers.

### Why It’s Important:

* Horizontal scaling improves **fault tolerance** and **availability**.
* Vertical scaling is useful when you want to **maximize the power** of a server.

---

## ⚡ 5. **Database Sharding**

### What is Sharding?

Sharding is a technique where you split your database into **smaller, more manageable pieces** (shards), each of which is hosted on a separate server.

### Why It’s Important:

* **Increases capacity** by distributing the data across multiple servers.
* Helps the system handle **more traffic**.
* Prevents a single database from being overwhelmed with requests.

---

## 💻 6. **Microservices vs Monolithic Architecture**

### Monolithic Architecture:

* A single, large application where everything is tightly integrated (frontend, backend, database).
* Simpler to start with, but **harder to scale** and **manage** as it grows.

### Microservices Architecture:

* Breaks down the application into smaller, independent services that each do one thing.
* **Easier to scale**, more **fault-tolerant**, and easier to **maintain**.

### When to Use:

* **Monolithic**: For small to medium-sized applications.
* **Microservices**: For large, complex, scalable systems.

---

## 💡 7. **Fault Tolerance & High Availability**

### What is Fault Tolerance?

Fault tolerance is the ability of a system to continue **operating** even when parts of it fail.

### Why It's Important:

* **Prevents downtime**: Users can still interact with the system even if one or more components fail.
* Achieved by techniques like **replication**, **redundancy**, and **load balancing**.

### What is High Availability?

High availability ensures that the system is always **up and running** with minimal downtime.

* **Multiple instances** of servers ensure that if one goes down, another can take over.

---

## 🔐 8. **Security Considerations**

### Authentication vs Authorization:

* **Authentication**: Verifying who the user is (using tokens, passwords).
* **Authorization**: Verifying what actions a user can perform (admin, user, guest).

### Security Measures:

* **Data Encryption**: Use SSL/TLS for secure communication.
* **Rate Limiting**: Prevent DDoS attacks by limiting the number of requests.
* **Input Validation**: Prevent SQL injection and other malicious attacks.

---

## 🧪 9. **Testing and Monitoring**

### Why Test?

Testing ensures that your system works **correctly**, **scales** well, and remains **stable** under high traffic.

* **Unit Testing**: Test individual components.
* **Integration Testing**: Ensure components work together.
* **Load Testing**: Simulate real-world traffic to check how the system performs.

### Monitoring Tools:

* **Prometheus**: For tracking system metrics.
* **Grafana**: For visualizing performance data.
* **Datadog/New Relic**: For application monitoring and alerting.

---

## 📚 Conclusion

System design is a mix of art and science. It’s about **making decisions** that impact the system's **performance**, **scalability**, and **reliability**.

### We covered:

1. **Basic Concepts** like GET Requests
2. **Load Balancing** for scaling traffic
3. **Caching** for performance
4. **Scaling** through horizontal and vertical approaches
5. **Sharding** to distribute database load
6. **Architecture** (Monolithic vs Microservices)
7. **Fault Tolerance & High Availability** to ensure uptime
8. **Security** measures for protection
9. **Testing & Monitoring** for maintenance
10. $$ just a tech

