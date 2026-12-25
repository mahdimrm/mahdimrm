# Mehdi Babaloui

**Software Engineer · .NET, Distributed Systems & Infrastructure**

I have 4+ years of experience building backend systems in C# and .NET. My work spans retail invoicing, financial services, and secure file transfer, from designing APIs to deploying and operating containerized services.

[Portfolio](https://themehdi.tech) · [LinkedIn](https://www.linkedin.com/in/mehdi-babalui-554009260/)

## Selected work

- **Secure systems.** I built access controls for file transfers between organizations, worked with files larger than 1 GB, and integrated ZeroPi hardware to control USB transfers.
- **Financial services.** I worked on an installment sales platform that used RabbitMQ for payment processing, gRPC for direct service calls, and Redis for caching.
- **Retail invoicing.** I built invoice management features, connected them to point-of-sale terminals, and automated deployments with GitLab CI/CD.

## Infrastructure, networking & DevSecOps

- **Containerization.** I packaged .NET services with Docker to keep development and test environments consistent and deployed services on Kubernetes.
- **Network protocols.** I work with HTTP APIs, gRPC over HTTP/2, and AMQP messaging with RabbitMQ. I’m also familiar with WireGuard for secure network tunnels.
- **DevSecOps.** I use GitHub Actions and GitLab CI/CD to automate tests, builds, and deployments. I keep credentials outside source control, run containers as non-root users, and limit which services expose ports.

## Public code

[MinimalApi](https://github.com/mahdimrm/MinimalApi) shows how I separate reads and writes in ASP.NET Core. The [architecture notes](https://github.com/mahdimrm/MinimalApi#why-use-cqrs-for-a-todo-list) explain when that separation is worth the extra code. The [integration tests](https://github.com/mahdimrm/MinimalApi/blob/master/Tests/MinimalApi.Tests/TodoApiTests.cs) cover validation, missing records, and how writes appear in the read model.
