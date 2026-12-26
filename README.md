# Mehdi Babaloui

**Software Engineer · .NET, Distributed Systems & Infrastructure**

I’ve spent 4+ years building backend systems in C# and .NET for retail, financial services, and secure file transfer. I’m particularly interested in what happens when a message arrives twice, a connection drops, or a workload outgrows its original design.

[Portfolio](https://themehdi.tech) · [LinkedIn](https://www.linkedin.com/in/mahdi-babalui-554009260/)

## Selected engineering projects

| Project | Engineering decision | Evidence |
| --- | --- | --- |
| [CpuTick](https://github.com/mahdimrm/CpuTick) | Measure when parallelism pays off. In one run, a sequential loop won below 1,000. Below 100,000, worker-local counters finished about six times faster. | [Prime benchmarks](https://github.com/mahdimrm/CpuTick/blob/master/results/Prime.md) · [EF Core results](https://github.com/mahdimrm/CpuTick/blob/master/results/Query.md) |
| [Reliable Messaging](https://github.com/mahdimrm/dotnet-reliable-messaging) | Commit each order with its outbox event in PostgreSQL. Deduplicate deliveries so a RabbitMQ retry can’t count the same sale twice. | [Outage drill](https://github.com/mahdimrm/dotnet-reliable-messaging/blob/main/verify.sh) · [Delivery tests](https://github.com/mahdimrm/dotnet-reliable-messaging/blob/main/tests/Orders.Tests/DeliveryTests.cs) |
| [Resumable Video Transfer](https://github.com/mahdimrm/resumable-file-transfer) | Use tus to resume video uploads from the server’s last stored offset. Serve the completed source with HTTP range requests for seeking. | [Restart test](https://github.com/mahdimrm/resumable-file-transfer/blob/main/scripts/tus-resume.mjs) · [Browser tests](https://github.com/mahdimrm/resumable-file-transfer/blob/main/tests/browser/ingest.spec.mjs) |
| [MinimalApi](https://github.com/mahdimrm/MinimalApi) | Separate command and query handlers while keeping one SQL Server database. Test the HTTP contract for invalid input and missing records. | [Integration tests](https://github.com/mahdimrm/MinimalApi/blob/master/Tests/MinimalApi.Tests/TodoApiTests.cs) |

## Professional experience

- **Secure systems.** I built access controls for file transfers between organizations, handled files larger than 1 GB, and integrated ZeroPi hardware to control USB transfers.
- **Financial services.** I worked on an installment sales platform that used RabbitMQ for payment messages, gRPC for service calls, and Redis for caching.
- **Retail invoicing.** I built invoice management features, connected them to point-of-sale terminals, and automated deployments with GitLab CI/CD.

## Infrastructure, networking & DevSecOps

I package .NET services with Docker, deploy them on Kubernetes, and automate tests and builds with GitHub Actions and GitLab CI/CD. In [the messaging project](https://github.com/mahdimrm/dotnet-reliable-messaging/blob/main/compose.yaml), only the API port is published to localhost. PostgreSQL and RabbitMQ stay on the Compose network, and the API runs as a non-root user.

I work with HTTP APIs, gRPC over HTTP/2, and AMQP messaging. I’m also familiar with WireGuard for secure tunnels.
