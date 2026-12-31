---
title: Example tech post
categories: tech
---

Drafts in this folder are never published. Copy this file to `_posts/` and rename it `YYYY-MM-DD-your-title.md` to publish.

## A heading

Some text with `inline code` and a [link](https://kubernetes.io/).

```bash
# find pods that keep restarting
kubectl get pods -A | grep CrashLoopBackOff
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: demo
spec:
  containers:
    - name: web
      image: nginx:1.27
```

> A quote looks like this.

मराठीत लिहिलेला मजकूरही व्यवस्थित दिसतो.
