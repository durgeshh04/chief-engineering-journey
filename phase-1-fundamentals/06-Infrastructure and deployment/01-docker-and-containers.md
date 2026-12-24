# Chapter 5, Topics 1 and 2: Docker and Containers

Simple words, short examples. Where a detail may have changed, it is marked **(verify)**.

---

## Topic 1: Docker

### Image vs container

- **Image:** a read-only package with your app, its libraries, and the files it needs. Like a recipe plus all the ingredients, frozen.
- **Container:** a running copy of an image. You can start many containers from one image.

### Layers

An image is built from **layers**. Each `RUN`, `COPY`, or `ADD` line in a Dockerfile makes one layer.

- Docker **caches** layers. If a line and everything before it is unchanged, Docker reuses the cached layer.
- If one layer changes, **every layer after it is rebuilt.**
- So put things that **change rarely first** (install libraries) and things that **change often last** (your source code).

### Multi-stage builds

Building your app needs tools (compilers, dev libraries) that you don't need to run it. A multi-stage build uses one stage to build and a second, clean stage to run. Only the built output is copied across.

```dockerfile
# Stage 1: build
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: run
FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
USER node
CMD ["node", "dist/main.js"]
```

What this gives you:
- **A smaller image:** faster to push, pull, and start.
- **A safer image:** fewer tools for an attacker to use.
- **Faster rebuilds:** the library install layer is reused until `package.json` changes.

**Notes:**
- Use a currently supported Node LTS version, and check nodejs.org **(verify)**. Pin the version. Don't use `latest`.
- If you use pnpm, change the install commands to match.
- Alpine images use a different C library. Native modules (bcrypt is one) can fail to install or need extra build tools. If you hit this, use a `-slim` Debian-based image instead.

### Good habits

- **Add a `.dockerignore`** listing `node_modules`, `.git`, and `.env`. Otherwise they get copied into the image.
- **Run as a non-root user** (`USER node`).
- **Never put secrets in the image.** Anything copied into a layer stays in the image's history, even if you delete it later.
- **Pin versions** of base images and dependencies.

### Docker networking (basics)

- **`localhost` inside a container means the container itself.** A very common bug: your app tries `localhost:5432` for the database, but the database is in another container. Use the other container's service name instead.
- On a **user-defined network** (Docker Compose creates one for you), containers find each other **by name**. The default bridge network does not do name lookup between containers.
- **Port publishing** (`-p 3000:3000`) connects a port on your computer to a port inside the container. Container-to-container traffic on the same network doesn't need it.
- **Container files disappear when the container is removed.** For data you want to keep (like a local database), use a **volume**. On Cloud Run, the filesystem is temporary, so don't store anything important in it.

---

## Topic 2: Containers vs processes

### A container is a process with walls around it

A container is **not** a small virtual machine. It's a normal process (or group of processes) running on the **host's own kernel**. Linux adds two kinds of isolation:

- **Namespaces:** control **what the process can see** (its own process list, network, filesystem).
- **cgroups:** control **how much it can use** (CPU and memory limits).

That's why containers start in about a second, while a VM boots a whole operating system.

### What this means for your Node app

1. **Your main process is PID 1** inside the container. Process 1 is special on Linux.
   - Without a signal handler, PID 1 **ignores** signals like SIGTERM, because the usual default action doesn't apply to it. So a Node app with no SIGTERM handler can ignore a stop request and then be force-killed after the grace period.
   - **Correction to my earlier note:** I said Node exits immediately on SIGTERM by default. That is true for a normal process. As PID 1 in a container, it may ignore it. Either way, the fix is the same: register a shutdown handler (`app.enableShutdownHooks()` in NestJS) so the app closes cleanly.
2. **Use the exec form of CMD:** `CMD ["node", "dist/main.js"]`. The shell form (`CMD npm start`) starts a shell or `npm` as PID 1, and signals may never reach your app.
3. **Memory limits are real.** If the container goes over its limit, the kernel kills it (exit code 137). This links to your memory-leak lesson: a leak in Node shows up as the container being killed and restarted.
4. **One main process per container** is the standard guideline. Run things like workers and web servers in separate containers.
5. **A container is disposable.** Your app should be stateless: nothing important stored only in the container's memory or disk.

If you ever see leftover "zombie" processes, a tiny init program (`docker run --init`, or tini) can help **(verify for your setup)**.

---

## Common mistakes

1. Copying all source files before installing libraries, which ruins layer caching.
2. Putting secrets in `ENV`, `ARG`, or a copied `.env` file in the image.
3. Using `latest` as the base image tag.
4. Running as root.
5. Using shell-form `CMD`, so SIGTERM never reaches the app.
6. Using `localhost` to reach another container.
7. Storing data inside the container.
8. Forgetting `.dockerignore`.

---

## Hands-on exercise on ChainageX (about 60 minutes)

1. **Read your current Dockerfile** and write down: is it multi-stage? Which base image and version? Does it run as root?
2. **Measure:** run `docker images` and note the image size. If it is not multi-stage, rewrite it and compare sizes.
3. **Test layer caching:** change one source file and rebuild. Which layers were reused? Then change `package.json` and rebuild. What changed?
4. **Check the user:** run the container and execute `whoami` inside it (`docker exec`).
5. **Test shutdown:** run the container, then run `docker stop`. How long did it take? If it took about 10 seconds, your app is not handling SIGTERM. Fix it with shutdown hooks and test again.
6. **Look at the history** with `docker history` and make sure no secret shows up.

**Done check:** a smaller image, a non-root user, and a container that stops in a second or two.

---

## Recall questions (answer from memory first)

1. What is the difference between an image and a container?
2. Why does the order of lines in a Dockerfile matter?
3. What does a multi-stage build give you?
4. Why does `localhost` fail when your app tries to reach a database in another container?
5. What do namespaces and cgroups each control?
6. Why can a Node app as PID 1 ignore SIGTERM, and what do you do about it?
7. Why is `CMD npm start` risky?

## Interview questions

**Q1. How would you make a Docker image smaller and safer?**
Use a multi-stage build, a small base image, `.dockerignore`, install only production dependencies in the final stage, run as a non-root user, and pin versions.

**Q2. What's the difference between a container and a virtual machine?**
A container is an isolated process sharing the host's kernel. A VM runs its own full operating system on virtual hardware. Containers are lighter and start faster, with weaker isolation.

**Q3. Why does graceful shutdown matter in containers?**
Platforms stop containers by sending SIGTERM and then force-killing after a short wait. If the app doesn't handle SIGTERM, in-flight requests are cut off.

---

## Answer key

1. An image is the read-only package. A container is a running copy of it.
2. Docker reuses cached layers until the first change, then rebuilds everything after it. Put slow, rarely changing steps first.
3. A smaller, safer image with build tools left behind, and faster rebuilds.
4. `localhost` inside a container is the container itself, not the other one. Use the other container's service name.
5. Namespaces control what a process can see. cgroups control how much CPU and memory it can use.
6. PID 1 doesn't get default signal actions, so without a handler it ignores SIGTERM. Register shutdown hooks.
7. It starts a shell or npm as PID 1, and the signal may never reach your app. Use `CMD ["node", "dist/main.js"]`.
