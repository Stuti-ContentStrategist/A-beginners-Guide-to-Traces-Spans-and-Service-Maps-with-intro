---
metaLinks:
  alternates:
    - https://app.gitbook.com/s/xmGiiUV5iE4DlkLftKfR/
---

# A Beginner’s Guide to Traces, Spans, and Service Maps

Have you ever wondered what really happens when you click a button to order a pizza or book a cab? It takes only a fraction of a second for the action to complete. But behind the scenes, your request travels through several backend services! Each of these services handles a small part of the process to complete the request.

Modern apps are built using microservices. Even a single request can pass through many services. It makes the whole journey very complex. Now imagine a situation where your pizza arrives late, your cab doesn’t show up, or a payment doesn’t get credited. In such cases, engineers need to identify where the problem occurred and fix it. This becomes very challenging for them because the request passes through multiple stages.

This is where traces, spans, and service maps come into the picture. They help teams see what’s happening behind the scenes. It will also provide insight into how requests move through the system. Let’s have a detailed look of traces, spans and service maps.

<figure><img src=".gitbook/assets/d.jpg" alt="Illustration showing backend components involved in processing application requests."><figcaption><p><em>A simplified view of the backend systems that handle user requests.</em></p></figcaption></figure>

***

### Content at a glance

* [What is a Trace?](./#what-is-a-trace)
* [What Is a Span?](./#what-is-a-span)
* [What Is a Service Map?](./#what-is-a-service-map)
* [How Traces, Spans, and Service Maps Work Together?](./#how-traces-spans-and-service-maps-work-together)
* [Conclusion](./#conclusion)
* [About the Author](./#about-the-author)

### What is a Trace?

A **trace** shows the complete journey of a single request. It captures everything that happens from the time a request enters the application until a response is returned. It helps teams understand the full path and behavior of that request.

In modern apps, a single request can pass through multiple services. A trace connects these interactions despite occurring across different services and components. This makes it easier for engineers to understand how a request flows through the system. They will also be able to pinpoint where issues may occur.

A trace typically provides visibility into:

<figure><img src=".gitbook/assets/a (1).png" alt="Diagram highlighting how traces show request flow, execution time, delays, and errors across services."><figcaption><p><em><strong>Key insights provided by a trace, including request flow, timing, delays, and errors.</strong></em></p></figcaption></figure>

A trace helps teams quickly identify slow parts of the system and locate the source of a problem.

***

### What Is a Span?

A span refers to a single step or operation within a request’s journey (trace). A trace shows the complete journey of a request but a span focuses on one specific action that happens along the way.

Each time a service performs an operation, a span is created. **Examples include user validation, data retrieval, and payment processing.** In short, it shows what happened during one operation. It also shows how long it took and what was the status of that operation.

Multiple spans are linked together to form a trace. By examining individual spans, teams can understand exactly which step in the request flow caused a delay or error. Span makes the lives of engineers easy as it shows where the problem occurred and what the nature of the problem was.

<figure><img src=".gitbook/assets/Auth Service.png" alt="Span details for the Auth Service, including operation name, start time, duration, and status."><figcaption><p><em><strong>Example of a span showing details of an authentication operation.</strong></em></p></figcaption></figure>

***

### What Is a Service Map?

A service map provides a high-level view of how different services in an application are connected to each other. It shows the overall structure of the system. Its focus is on the whole system rather than specific request. It also provides insight into how these services communicate.

In microservice-based apps, services often depend on one another to complete a request. A service map makes these dependencies visible by displaying services as nodes and their interactions as connections. This helps teams understand the structure of the system and inter-relations of different services.

Service maps are typically built using data collected from traces. By looking at a service map, teams can quickly understand system behavior and identify areas where issues in one service might impact others.

#### Service Map Example

<figure><img src=".gitbook/assets/Client (1).png" alt="Service map showing request flow from client to authentication, user, and payment services."><figcaption><p><em><strong>Service map illustrating how a client request moves across multiple backend services.</strong></em></p></figcaption></figure>

***

### How Traces, Spans, and Service Maps Work Together?

Traces, spans, and service maps each provide a different view of the system. They should be used together to get a complete picture. A trace shows the complete journey of a single request from start to finish. Spans break the journey into individual steps. So, it will give an idea about what happened at each stage.

Service maps take a step back and show the bigger picture. They use trace data to display how all services are connected. They will also show how the services will interact with one another. Traces and spans help diagnose specific issues but service maps help teams understand overall system behavior.

Together, these three components give teams clear visibility into both individual requests and the system as a whole. They play a pivotal role in faster and more effective troubleshooting.         &#x20;

<figure><img src=".gitbook/assets/d1.png" alt="Illustration showing a user request flowing through multiple services, with each service represented by a span and the entire path forming a trace, alongside a service map showing how services are connected."><figcaption><p><em>Trace journey, spans steps, service maps connections.</em></p></figcaption></figure>

***

### Conclusion

As apps grow more complex, the requests pass through multiple stages to generate the response. At this point, understanding how requests move through a system becomes increasingly important. Traces, spans, and, service maps work together to provide this visibility. They show the full journey of a request, the individual steps along that journey, and the interaction of the services.

For teams working with microservices, these tools prove to be a boon. They make it easier to identify issues, reduce troubleshooting time, and improve overall system reliability. By using Traces, Spans, and Service Maps, teams can better understand their systems and deliver more reliable user experiences.

***

### About the Author

**Stuti Sanghvi** is a **technical writer and content strategist** who builds **clear, structured, and user-friendly** documentation experiences. She excels at translating complex concepts into accessible content that empowers users, supports teams, and strengthens product understanding.

Her work focuses on creating **intuitive documentation systems** that help users learn confidently and navigate with ease.

#### **Connect with the Author:**

[**LinkedIn**](https://linkedin.com/in/stuti-sanghvi)\
[**Email**](mailto:stutisanghvi7@gmail.in)\
[**Portfolio (via Notion)**](https://tidal-feather-771.notion.site/Stuti-Sanghvi-Portfolio-29cf34655bbd809589e7d360b8e98ed1)\
[**GitHub**](https://github.com/Stuti-ContentStrategist)
