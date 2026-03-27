# jenkins-custom-image
---
# Fix (Recommended Dockerfile)

Replace your Dockerfile with this improved version.

```dockerfile
FROM jenkins/jenkins:lts

USER root

# Install tools
RUN apt-get update && \
    apt-get install -y docker.io git curl

# Install kubectl safely
RUN curl -L --retry 5 https://dl.k8s.io/release/v1.29.0/bin/linux/amd64/kubectl -o /usr/local/bin/kubectl && \
    chmod +x /usr/local/bin/kubectl

USER jenkins
```

### Why this works better

| Option      | Purpose                   |
| ----------- | ------------------------- |
| `-L`        | follow redirects          |
| `--retry 5` | retry if download fails   |
| `-o`        | save directly to location |

---

# Build Again

Run again:

```bash
docker build -t my-jenkins .
```

Most likely it will complete successfully now.

---

# After Build

Run Jenkins container:

```bash
docker run -d \
--name jenkins-server \
-u root \
-p 8080:8080 \
-p 50000:50000 \
-v jenkins_home:/var/jenkins_home \
-v /var/run/docker.sock:/var/run/docker.sock \
my-jenkins
```

---

# Verify Tools

Enter container:

```bash
docker exec -it jenkins-server bash
```

Check:

```
docker --version
kubectl version --client
git --version
```

Now your **DevOps CI/CD tools inside Jenkins** will be ready.

---

💡 Next important step (for your project):

Connect **Jenkins → Minikube** so your pipeline can **deploy the app automatically to Kubernetes**.

If you want, I can show the **full working Jenkinsfile for Python → Docker → Kubernetes deployment** (very useful DevOps interview project).
