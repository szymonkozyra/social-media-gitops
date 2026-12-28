\# Social Media Post Manager - GitOps Manifests



Declarative Kubernetes manifests for \[social-media-post-manager](https://github.com/szymonkozyra/social-media-post-manager).



\## Security Note



The password stored in `k8s-manifests/01-config.yaml` (`db-credentials`, Base64 value `MTIz`) is a \*\*dummy credential strictly for local Minikube testing\*\*. Base64 is encoding, not encryption. Production deployments must use etcd encryption at rest together with an external secret manager (e.g., External Secrets Operator, Sealed Secrets, or HashiCorp Vault) instead of committing secrets to Git.

