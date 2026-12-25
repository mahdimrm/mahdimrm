# Mehdi Babaloui

**Software Engineer · .NET, Distributed Systems & Infrastructure**

I have 4+ years of experience building backend systems in C# and .NET. My work spans retail invoicing, financial services, and secure file transfer, from designing APIs to deploying and operating containerized services.

[Portfolio](https://themehdi.tech) · [LinkedIn](https://www.linkedin.com/in/mehdi-babalui-554009260/)

## Public code

**[CpuTick · .NET performance lab](https://github.com/mahdimrm/CpuTick)**

I use BenchmarkDotNet to measure where a change pays off. In [one prime-counting experiment](https://github.com/mahdimrm/CpuTick/blob/master/results/Prime.md), a sequential loop won at 1,000, while parallel workers with local counters were about six times faster at 100,000. The lab also covers memory allocations, async concurrency, and [EF Core query strategies](https://github.com/mahdimrm/CpuTick/blob/master/results/Query.md).

**[MinimalApi · ASP.NET Core](https://github.com/mahdimrm/MinimalApi)**

I separated commands and queries while keeping a single database. The [HTTP tests](https://github.com/mahdimrm/MinimalApi/blob/master/Tests/MinimalApi.Tests/TodoApiTests.cs) verify what clients receive when validation fails, records are missing, or a write changes the read model.

## Selected work

- **Secure systems.** I built access controls for file transfers between organizations, worked with files larger than 1 GB, and integrated ZeroPi hardware to control USB transfers.
- **Resumable video uploads.** I implemented [tus](https://tus.io/protocols/resumable-upload) in ASP.NET Core and tested recovery after a server restart. This is the same upload protocol [Cloudflare Stream](https://developers.cloudflare.com/stream/uploading-videos/resumable-uploads/) uses for large video files.
- **Financial services.** I worked on an installment sales platform that used RabbitMQ for payment processing, gRPC for direct service calls, and Redis for caching.
- **Retail invoicing.** I built invoice management features, connected them to point-of-sale terminals, and automated deployments with GitLab CI/CD.

## Infrastructure, networking & DevSecOps

- **Containerization.** I packaged .NET services with Docker to keep development and test environments consistent and deployed services on Kubernetes.
- **Network protocols.** I work with HTTP APIs, gRPC over HTTP/2, and AMQP messaging with RabbitMQ. I’m also familiar with WireGuard for secure network tunnels.
- **DevSecOps.** I use GitHub Actions and GitLab CI/CD to automate tests, builds, and deployments. I keep credentials outside source control, run containers as non-root users, and limit which services expose ports.
