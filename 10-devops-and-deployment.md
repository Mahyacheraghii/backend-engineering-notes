# DevOps & Deployment

DevOps combines practices and tools that help teams develop, deliver, operate, and maintain software reliably. Deployment is the process of releasing an application into an environment where users can access it.

## Linux

Linux is an operating system widely used for backend servers.

Why Linux?
- Lightweight and stable.
- Well suited to running server applications.
- Provides many tools for server administration.
- Supports system management through the command line.

## Docker

Docker is a platform for containerization. It packages an application and its required dependencies and configuration into a containerized environment.

Example: An application may run with a specific Node.js version on a developer's machine but fail on a server with a different version. Docker helps provide a consistent runtime environment.

Key terms:
- **Image:** A template used to create containers.
- **Container:** A running instance of an image.
- **Dockerfile:** Defines the instructions for building an image.
- **Docker Compose:** Defines and runs multi-container applications.

An image is the template; a container is a running instance created from it.

## CI/CD

CI/CD automates parts of the software integration, testing, and delivery process.

- **Continuous Integration (CI):** Frequently integrates code changes and runs automated checks, such as tests and builds.
- **Continuous Delivery:** Keeps validated changes ready for release, while the production release may require human approval.
- **Continuous Deployment:** Automatically releases changes that pass the required checks to production.

Example workflow after a developer pushes code to GitHub:
1. Automated tests run.
2. If the tests pass, the application is built.
3. The application may be deployed automatically.

Common tools: GitHub Actions, Jenkins, GitLab CI/CD.

## Cloud Services

Cloud Computing provides computing resources, such as servers, databases, and storage, over the internet. Teams can use these resources without purchasing and managing all the underlying physical infrastructure themselves.

Major providers:
- AWS (Amazon Web Services).
- Microsoft Azure.
- GCP (Google Cloud Platform).

## Nginx

Nginx is a web server that can also function as a reverse proxy and load balancer.

### Reverse Proxy

A reverse proxy receives client requests and forwards them to internal servers or services.

Example:
1. A user sends a request to `shop.com`.
2. Nginx receives the request.
3. Nginx routes a request for `/products` to the backend running on port `3000`.
4. The backend processes the request and returns a response to Nginx.
5. Nginx sends the response to the client.

The client communicates with Nginx rather than directly addressing the internal backend server.

Why use a reverse proxy?
- **Security:** The backend can be kept off direct public access, with traffic routed through Nginx.
- **Routing:** Requests can be directed to different services, such as User Service on port `3000`, Product Service on port `4000`, and Payment Service on port `5000`.
- **SSL/TLS Termination:** Nginx can handle HTTPS connections and forward requests to backend services.
- **Load Balancing:** Nginx can distribute requests across multiple backend instances.

### Other Nginx Uses

- **Web Server:** Serves static files such as HTML, CSS, JavaScript, images, and fonts. For example, it can serve the build output of a React application.
- **Reverse Proxy:** Forwards incoming requests to backend services.
- **Load Balancer:** Distributes traffic across multiple backend instances.
- **SSL/TLS Termination:** Handles HTTPS at the proxy layer so each backend does not need to manage the public TLS connection separately.
- **Caching:** Can cache selected responses to reduce repeated requests to backend services.

### Forward Proxy vs. Reverse Proxy

- **Forward Proxy:** Acts on behalf of clients. For example, an organization may use one to manage employees' internet access.
- **Reverse Proxy:** Acts on behalf of servers. For example, Nginx receives user requests and forwards them to backend services.

## Environment Configuration

Applications need configuration values that may differ between development, testing, and production environments.

Keeping configuration outside the source code allows these values to change without modifying the application itself.

Examples:
- Database URL.
- API keys.
- Port.
- JWT secret.
- Application environment.

These values are commonly provided through environment variables.

Example `.env` file:

```env
PORT=3000
DATABASE_URL=postgresql://localhost:5432/mydb
JWT_SECRET=my-secret-key
NODE_ENV=production
```

In Node.js:

```js
const port = process.env.PORT;
```

Do not commit real secrets to version control.

## Logging

Logging records events that occur while an application runs.

Examples:
- A user signs in.
- An API request is received.
- A payment fails.
- A database connection is lost.

Logs help developers understand system behavior and investigate problems.

| Level | Purpose |
|---|---|
| `DEBUG` | Detailed information for debugging. |
| `INFO` | Normal application events. |
| `WARN` | Potential problems that may need attention. |
| `ERROR` | Failures that have occurred. |

Common tools: Winston, Pino.

## Monitoring

Monitoring continuously tracks the health and performance of an application and its infrastructure.

Examples:
- CPU and RAM usage.
- Server availability.
- API response times.
- Error rates.

**Logging vs. Monitoring:**
- **Logging** records events and their details.
- **Monitoring** tracks system health and performance over time.

Common tools: Prometheus, Grafana, Datadog.

## Deployment

Deployment is the process of releasing and running an application in an environment where users can access it.

A basic deployment workflow:
1. Prepare the server.
2. Install dependencies or prepare the Docker environment.
3. Configure environment variables.
4. Connect the application to the database.
5. Start the application.
6. Configure the domain and HTTPS.
7. Verify that the application is working correctly.
