# Chapter 5, Topics 3 and 4: Configuration, Secrets, Cloud Run, and GCP

Simple words. GCP products change often, so anything that may have changed is marked **(verify)**. Check the current Google Cloud docs before you rely on a limit or setting name.

---

## Topic 3: Environment configuration and secrets

### Config vs secrets

- **Config:** settings that change between environments but aren't sensitive (log level, API base URL, feature flags).
- **Secrets:** anything that gives access if stolen (database password, JWT signing key, API keys).

### Rules that keep you safe

1. **Keep config out of the code.** Read it from environment variables. The **same image** should run in staging and production, with different config.
2. **Never commit secrets.** Keep `.env` in `.gitignore`. Commit a `.env.example` with fake values so others know what is needed.
3. **Validate config when the app starts, and fail fast.** If a required value is missing, crash on boot with a clear message, not on the first request at 2 am.
4. **Never put secrets in a Docker image,** in a build argument, in logs, or in error messages.
5. **Use a secret manager,** not plain text, for real secrets. On GCP that is **Secret Manager**.
6. **Rotate secrets.** Have a plan to change a leaked key quickly. Secrets that have never been changed since the first deploy are a risk.
7. **Different secrets per environment.** A staging leak should not expose production.
8. **If a secret was ever committed to Git, treat it as leaked.** Change it. Deleting the file later does not remove it from history.

### How Cloud Run gets secrets

Cloud Run can pass Secret Manager values to your container as **environment variables** or as **mounted files** **(verify current options)**.
- Secrets are read when an instance starts. After you rotate a secret, existing instances may keep the old value until they are replaced **(verify how your version setting behaves)**.
- Pinning to a specific secret version is more predictable than always taking "latest", but it means you must update the reference when you rotate.
- The service needs permission to read each secret (see IAM below).

---

## Topic 4: Cloud Run and GCP

### What Cloud Run is

Cloud Run runs your **container** without you managing servers. It starts instances when requests arrive, and scales down when traffic stops. Google's front end handles HTTPS on port 443 and forwards plain requests to your container. Your container must listen on the port given by the `PORT` environment variable (8080 by default).

That explains your earlier question: port 80 or 8080 inside, HTTPS on 443 outside. Your app never handles certificates.

### Scaling

- **Instances** are copies of your container. Cloud Run adds and removes them based on traffic.
- **Concurrency:** how many requests one instance handles at the same time. The default is 80 **(verify)**. Node can handle many I/O-bound requests at once, but a CPU-heavy request blocks all the others on that instance, as you learned in Chapter 1.
- **Min instances:** the default is 0, so with no traffic the service scales to zero. Setting it to 1 or more keeps instances ready, at a cost.
- **Max instances:** an upper limit. **Set it on purpose.** Each instance opens its own database connections, so the worst case is:

```text
max connections used  =  max instances  x  pool size per instance
```

  This must stay below your database's connection limit. This is the same lesson as connection pooling in the database chapter.

### Cold starts

A cold start happens when a request arrives and no instance is ready. The request waits while Cloud Run starts a container and your app boots.

What makes it slower:
- a big image
- slow app start (loading many modules, connecting to the database, running migrations at boot)

What helps:
- a smaller image (multi-stage build)
- less work at startup, and lazy-loading rarely used parts
- min instances of 1 or more
- startup CPU boost **(verify)**

Cold starts matter most for the first request after a quiet period, and for traffic spikes that need many new instances at once.

### CPU and background work

By default, Cloud Run may give your container full CPU **only while it is handling a request** (request-based). Work that continues after you send the response, like a background loop or a relay, can be slowed down badly. There is an option to keep CPU always allocated **(verify)**. Check this setting before running background work in the same service.

### Other things to know

- **Stateless:** instances come and go. Anything important kept only in memory or on local disk will be lost. Per-instance memory caches can also differ between instances.
- **Revisions and rollback:** each deploy creates a new revision. You can send traffic to the previous revision in seconds, or split traffic by percentage for a gradual rollout.
- **Shutdown:** Cloud Run sends SIGTERM and gives about 10 seconds before it force-stops the instance **(verify)**. Handle SIGTERM with shutdown hooks.
- **Request timeout** has a default and a maximum **(verify)**. Long jobs belong in a background worker, not in a request.
- **Health checks (probes):** a startup probe tells Cloud Run when your app is ready **(verify)**.

### IAM and least privilege

**IAM** decides **who** can do **what** on **which** resource.

- **Least privilege:** give only the permissions needed, on only the resources needed, and nothing more.
- Your Cloud Run service runs as a **service account**, which is its identity. **Create a dedicated service account** for each service. Don't use the default one, which often has broad permissions.
- Give it **specific roles on specific resources**. Examples of the type of roles (check the names in the console):
  - Secret Manager Secret Accessor, on only the secrets it needs
  - Cloud SQL Client, if you use Cloud SQL
- **Avoid broad roles** like Owner or Editor.
- **Who can call your service** is separate. The Cloud Run Invoker role controls it. "Public" means anyone on the internet can call it. Only make it public if it is meant to be.
- **Avoid downloading service account keys.** A key file is a long-lived password. Prefer the identity that Cloud Run attaches to the service.

---

## Common mistakes

1. Committing `.env` or a key to Git.
2. Using the same secrets in staging and production.
3. Not setting max instances, then running out of database connections during a traffic spike.
4. Running background work on request-based CPU and wondering why it is slow.
5. Doing heavy work at app startup, making cold starts long.
6. Using the default service account with broad access.
7. Giving Editor or Owner to a service account "to make it work".
8. Keeping state only in instance memory.
9. Ignoring SIGTERM.

---

## Hands-on exercise on ChainageX (about 60 minutes)

Open your Cloud Run service in the console and write down:

1. **Settings:** min instances, max instances, concurrency, CPU allocation, memory, request timeout.
2. **The connection math:** max instances x your pool size. Compare it with your database's connection limit.
3. **Service account:** which one runs the service? List its roles. Is any role broader than needed?
4. **Secrets:** how does each secret reach the container? Is any secret stored as a plain-text environment variable?
5. **Cold start:** measure the time of a first request after the service has been idle. Then try min instances = 1 and compare.
6. **Config validation:** what happens if a required variable is missing? Does the app fail at startup?
7. **Rollback drill:** deploy a harmless change, then send traffic back to the previous revision.

**Done check:** a written list of your real settings, the connection math, and one least-privilege fix.

---

## Recall questions (answer from memory first)

1. What is the difference between config and secrets?
2. Why validate config at startup?
3. Why is "same image, different config" a good rule?
4. What can happen to a secret that was once committed to Git?
5. What does concurrency mean on Cloud Run?
6. Why set max instances, and how does it relate to your database?
7. What causes a cold start, and name two ways to reduce it?
8. What is least privilege, and what is a dedicated service account for?

## Interview questions

**Q1. How would you manage secrets for a service on Cloud Run?**
Store them in Secret Manager, give the service its own service account with access only to the secrets it needs, pass them as env vars or files, never put them in the image or repo, and rotate them on a schedule.

**Q2. Your service is fine normally but errors with "too many connections" during spikes. Why?**
Each new instance opens its own connections. Many instances times the pool size can exceed the database limit. Set max instances, reduce the pool size, or use a pooler.

**Q3. How do you roll back a bad deploy on Cloud Run?**
Shift traffic back to the previous revision. It is quick, because the old revision still exists.

---

## Answer key

1. Config changes by environment and isn't sensitive. Secrets give access if stolen.
2. A missing value should fail loudly at boot, not randomly later.
3. You test one artifact, and only the environment differs, so fewer surprises.
4. It stays in Git history, so treat it as leaked and rotate it.
5. How many requests one instance handles at the same time.
6. Each instance opens its own connections, so max instances times pool size must stay under the database limit.
7. Starting a container and booting the app. Smaller image, less startup work, or min instances.
8. Giving only the permissions needed. A dedicated account limits damage if one service is compromised.
