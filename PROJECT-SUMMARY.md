# OpenShift Console for Kubernetes - Project Summary

This project provides Ansible playbooks to deploy the OpenShift Origin Console to Kubernetes clusters (k3s, MicroShift, or standard Kubernetes).

## Prerequisites

Before using this project, ensure you have:
- Kubernetes cluster with ingress controller
- Ansible 2.9+ with kubernetes.core collection
- Python kubernetes library
- kubectl configured with cluster-admin access
- DNS resolution configured for console hostname

See [README.md](README.md) and [QUICKSTART.md](QUICKSTART.md) for detailed prerequisites.

## Project Structure

```
origin-console/
├── deploy.yml              # Deploy OpenShift Console
├── remove.yml              # Remove OpenShift Console
├── ansible.cfg             # Ansible configuration
├── inventory               # Inventory file (localhost)
├── vars.example.yml        # Example variables file
├── README.md               # Console deployment documentation
└── QUICKSTART.md           # Quick start guide for console
```

## Components

### 1. OpenShift Origin Console

**Purpose**: Web-based Kubernetes management interface

**Access**: http://your-console-url (configured in deploy.yml)

**Features**:
- Kubernetes resource management
- Workload monitoring
- Cluster overview
- Pod logs and terminal access

**Deployment**:
```bash
cd origin-console
ansible-playbook deploy.yml
```

**Removal**:
```bash
ansible-playbook remove.yml
```

**Resources Created**:
- ServiceAccount: `openshift-console`
- ClusterRoleBinding: `openshift-console-binding`
- Secret: `console-token` (bearer token)
- Deployment: `openshift-console-deployment`
- Service: `openshift-console-service` (ClusterIP on port 9000)
- Ingress: `openshift-console-ingress` (console URL)

## Quick Start

### Initial Setup

**Important**: Before starting, configure the required variables in `deploy.yml`:
- `kubeconfig_path`: Path to your kubeconfig file
- `console_url`: Your desired console hostname
- `k8s_api_endpoint`: Your Kubernetes API server URL
- `bearer_token`: Service account token (generate with kubectl)

See [QUICKSTART.md](QUICKSTART.md) for detailed step-by-step instructions.

1. **Deploy OpenShift Console**:
```bash
cd origin-console
ansible-playbook deploy.yml
```

2. **Configure DNS** (add to /etc/hosts or DNS server):
```bash
# Get your ingress controller IP
export KUBECONFIG=/path/to/your/kubeconfig
kubectl get svc -n <ingress-namespace>

# Add to /etc/hosts
echo "YOUR_INGRESS_IP your-console-url" | sudo tee -a /etc/hosts
```

3. **Access Console**:
Open browser to: http://your-console-url

### Verification

**Check Console Status**:
```bash
export KUBECONFIG=/path/to/your/kubeconfig
kubectl get pods -n kube-system -l app=openshift-console
kubectl get ingress -n kube-system openshift-console-ingress
```

## Configuration

### Console Variables (deploy.yml)

```yaml
kubeconfig_path: "/path/to/your/kubeconfig"
namespace: "kube-system"
console_url: "console.example.com"
console_image: "quay.io/openshift/origin-console:latest"
k8s_api_endpoint: "https://your-k8s-api:6443"
bearer_token: "YOUR_BEARER_TOKEN_HERE"  # Generate with kubectl
```

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     User Browser                        │
└────────────────────┬────────────────────────────────────┘
                     │ http://your-console-url
                     ▼
┌─────────────────────────────────────────────────────────┐
│              OpenShift Router (port 80)                 │
│                    (LoadBalancer)                       │
└────────────────────┬────────────────────────────────────┘
                     │ Ingress: your-console-url
                     ▼
┌─────────────────────────────────────────────────────────┐
│         OpenShift Console Service (port 9000)           │
│                    (ClusterIP)                          │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│         OpenShift Console Pod (port 9000)               │
│              ┌──────────────────────┐                   │
│              │  Console Container   │                   │
│              │  - Web UI            │                   │
│              │  - K8s API Client    │                   │
│              └──────────────────────┘                   │
└────────────────────┬────────────────────────────────────┘
                     │
                     │
                     ▼
┌────────────────────────────────────┐
│   Kubernetes API Server (6443)    │
│   - Cluster Management             │
│   - Resource CRUD                  │
└────────────────────────────────────┘
```

## Key Features

### Console Features
- ✅ HTTP access (no TLS complexity)
- ✅ Supports multiple ingress controllers (Traefik, nginx, OpenShift Router)
- ✅ Bearer token authentication
- ✅ No fact gathering (fast execution)
- ✅ Idempotent playbooks
- ✅ Clean removal playbooks
- ✅ Platform-agnostic (k3s, MicroShift, standard Kubernetes)

## Troubleshooting

### Console Not Accessible

1. **Check Ingress/Route**:
```bash
kubectl get ingress -n kube-system openshift-console-ingress
```

2. **Check DNS**:
```bash
ping your-console-url
```

3. **Check Console Logs**:
```bash
kubectl logs -n kube-system -l app=openshift-console
```

4. **Check Pod Status**:
```bash
kubectl get pods -n kube-system -l app=openshift-console
```

## Security Considerations

- ⚠️ Authentication disabled (development mode)
- ⚠️ HTTP only (no TLS)
- ⚠️ Long-lived token (1 year)

**For Production**:
- Implement OAuth proxy
- Enable TLS on Ingress/Route
- Use shorter token expiration
- Restrict network access
- Implement network policies
- Use Pod Security Standards

## Resource Usage

- **CPU**: 50m request, 200m limit
- **Memory**: 50Mi request, 200Mi limit
- **Replicas**: 1 (adjustable)
- **Minimal impact** on cluster resources

## Maintenance

### Update Console Image
Edit `deploy.yml`:
```yaml
console_image: "quay.io/openshift/origin-console:4.15"  # Specify version
```

### Refresh Token
```bash
export KUBECONFIG=/path/to/your/kubeconfig
NEW_TOKEN=$(kubectl create token openshift-console -n kube-system --duration=8760h)
kubectl patch secret console-token -n kube-system -p "{\"data\":{\"token\":\"$(echo -n $NEW_TOKEN | base64 -w0)\"}}"
kubectl rollout restart deployment/openshift-console-deployment -n kube-system
```

## References

- [OpenShift Console](https://github.com/openshift/console)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [k3s Documentation](https://docs.k3s.io/)
- [MicroShift Documentation](https://microshift.io/)
- [Ansible Kubernetes Collection](https://docs.ansible.com/ansible/latest/collections/kubernetes/core/)

## Support

For issues or questions:
1. Check the README.md for detailed documentation
2. Review logs using kubectl commands above
3. Verify KUBECONFIG is set correctly
4. Ensure all prerequisites are met

## License

This project uses the following open-source component:
- OpenShift Console: Apache 2.0


