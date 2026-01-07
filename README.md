# OpenShift Origin Console Deployment for Kubernetes

This Ansible project deploys the OpenShift Origin Console to Kubernetes clusters (k3s, MicroShift, or standard Kubernetes) with ingress/route-based access.

## Overview

The OpenShift Console provides a web-based management interface for Kubernetes clusters, offering:
- Resource management and CRUD operations
- Workload monitoring and metrics visualization
- Pod logs and terminal access
- Cluster overview and health status

_AI Tools like Claude, Gemini, Ollama, qwen3-coder, gpt-oss, Continue and Cursor AI assisted in the generation of this Code and Documentation_

## Prerequisites

Before running the playbooks, ensure you have the following:

### 1. Kubernetes Cluster

A running Kubernetes cluster with one of the following:
- **k3s** with Traefik ingress controller (default)
- **MicroShift** with OpenShift Router
- **Standard Kubernetes** with nginx-ingress or another ingress controller

### 2. Required Tools

Install the following on your local machine:

```bash
# Ansible
sudo apt-get install ansible  # Debian/Ubuntu
# or
sudo yum install ansible      # RHEL/CentOS/Fedora

# Ansible Kubernetes Collection
ansible-galaxy collection install kubernetes.core

# Python Kubernetes Library
pip install kubernetes
```

### 3. Kubeconfig Access

You need a valid kubeconfig file with cluster-admin or sufficient permissions:

```bash
# Verify your kubeconfig works
export KUBECONFIG=/path/to/your/kubeconfig
kubectl cluster-info
kubectl get nodes
```

### 4. Ingress Controller

Ensure an ingress controller is running in your cluster:

**For k3s (Traefik - installed by default):**
```bash
kubectl get ingressclass
# Should show: traefik
```

**For MicroShift (OpenShift Router - installed by default):**
```bash
kubectl get pods -n openshift-ingress
# Should show router pods running
```

**For standard Kubernetes (install nginx-ingress if needed):**
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.2/deploy/static/provider/cloud/deploy.yaml
```

### 5. DNS Configuration

The console requires DNS resolution for the console hostname. You can either:

**Option A: Local /etc/hosts (for testing)**
```bash
# Get your ingress controller IP
kubectl get svc -n <ingress-namespace>

# Add to /etc/hosts
echo "YOUR_INGRESS_IP console.example.com" | sudo tee -a /etc/hosts
```

**Option B: DNS Server (for production)**
Configure a DNS A record pointing to your ingress controller's external IP.

## Configuration

### Required Configuration Steps

1. **Edit `deploy.yml`** and set the following variables:

```yaml
# Path to your kubeconfig file
kubeconfig_path: "/path/to/your/kubeconfig"

# Hostname for accessing the console
console_url: "console.example.com"

# Your Kubernetes API server endpoint
k8s_api_endpoint: "https://your-k8s-api:6443"

# Bearer token for console authentication
bearer_token: "YOUR_BEARER_TOKEN_HERE"
```

2. **Generate Service Account Token**

```bash
export KUBECONFIG=/path/to/your/kubeconfig

# Create service account (if not exists)
kubectl create serviceaccount openshift-console -n kube-system

# Generate token (valid for 1 year)
kubectl create token openshift-console -n kube-system --duration=8760h
```

Copy the output token and paste it into the `bearer_token` variable in `deploy.yml`.

3. **Get Kubernetes API Endpoint**

```bash
kubectl cluster-info | grep "control plane"
# Example output: Kubernetes control plane is running at https://192.168.1.100:6443
```

Use this URL for the `k8s_api_endpoint` variable.

4. **Choose Console Hostname**

Pick a hostname for the console (e.g., `console.k8s.local` or `console.example.com`) and configure DNS as described in prerequisites.

### Platform-Specific Configuration

#### For k3s / Traefik
The playbook creates a standard Kubernetes Ingress with `ingressClassName: traefik`. No additional configuration needed.

#### For MicroShift / OpenShift
If using MicroShift with OpenShift Router, change the Ingress resource to a Route:

```yaml
# In deploy.yml, replace the Ingress task with:
- name: Create Route for OpenShift Console
  kubernetes.core.k8s:
    kubeconfig: "{{ kubeconfig_path }}"
    state: present
    definition:
      apiVersion: route.openshift.io/v1
      kind: Route
      metadata:
        name: openshift-console-route
        namespace: "{{ namespace }}"
      spec:
        host: "{{ console_url }}"
        port:
          targetPort: http
        to:
          kind: Service
          name: "{{ service_name }}"
          weight: 100
        wildcardPolicy: None
```

## Deployment

### Deploy Console

```bash
cd /path/to/origin-console
ansible-playbook deploy.yml
```

The playbook will:
1. Create ServiceAccount and RBAC resources
2. Create Secret with bearer token
3. Deploy the console application
4. Create Service (ClusterIP)
5. Create Ingress/Route for external access
6. Wait for deployment to be ready

### Verify Deployment

```bash
export KUBECONFIG=/path/to/your/kubeconfig

# Check deployment
kubectl get deployment openshift-console-deployment -n kube-system

# Check pods
kubectl get pods -n kube-system -l app=openshift-console

# Check service
kubectl get svc openshift-console-service -n kube-system

# Check ingress
kubectl get ingress openshift-console-ingress -n kube-system
```

## Access the Console

Once deployed, access the console at:
```
http://console.example.com
```

(Replace with your actual console URL)

**Note**: The console uses HTTP (not HTTPS) as TLS verification is disabled (`BRIDGE_K8S_MODE_OFF_CLUSTER_SKIP_VERIFY_TLS: true`).

## Removal

To remove all console resources:

```bash
ansible-playbook remove.yml
```

This cleanly removes all resources in the correct order.

## Troubleshooting

### Console not accessible

1. **Check pod status**:
```bash
kubectl get pods -n kube-system -l app=openshift-console
kubectl logs -n kube-system -l app=openshift-console
```

2. **Check ingress**:
```bash
kubectl get ingress -n kube-system openshift-console-ingress
kubectl describe ingress -n kube-system openshift-console-ingress
```

3. **Verify DNS**:
```bash
ping console.example.com
```

4. **Check ingress controller**:
```bash
# For k3s/Traefik
kubectl get pods -n kube-system -l app.kubernetes.io/name=traefik

# For nginx-ingress
kubectl get pods -n ingress-nginx
```

### Token expired

If the token expires, generate a new one and update the secret:

```bash
export KUBECONFIG=/path/to/your/kubeconfig

# Generate new token
NEW_TOKEN=$(kubectl create token openshift-console -n kube-system --duration=8760h)

# Update secret
kubectl patch secret console-token -n kube-system -p "{\"data\":{\"token\":\"$(echo -n $NEW_TOKEN | base64 -w0)\"}}"

# Restart deployment
kubectl rollout restart deployment/openshift-console-deployment -n kube-system
```

### Connection refused

Check if your API endpoint is correct:

```bash
kubectl cluster-info
```

Update the `k8s_api_endpoint` variable in `deploy.yml` if needed.

## Resources Created

The playbook creates the following Kubernetes resources:

- **ServiceAccount**: `openshift-console` (in kube-system namespace)
- **ClusterRoleBinding**: `openshift-console-binding` (cluster-admin permissions)
- **Secret**: `console-token` (contains bearer token)
- **Deployment**: `openshift-console-deployment` (1 replica)
- **Service**: `openshift-console-service` (ClusterIP on port 9000)
- **Ingress**: `openshift-console-ingress` (HTTP access)

## Security Considerations

⚠️ **Warning**: This setup is intended for development/testing environments.

Current security settings:
- **Authentication disabled** (`BRIDGE_USER_AUTH: disabled`)
- **HTTP only** (no TLS encryption)
- **Long-lived token** (1 year expiration)
- **Cluster-admin permissions**

### For Production Use

Consider implementing:
- **OAuth proxy** for proper authentication (e.g., Dex, OAuth2-proxy)
- **TLS certificates** for the ingress
- **Network policies** to restrict access
- **Shorter token expiration** with automatic refresh
- **RBAC** with minimal required permissions
- **Audit logging**

## Resource Requirements

- **CPU**: 50m request, 200m limit
- **Memory**: 50Mi request, 200Mi limit
- **Replicas**: 1 (adjustable)

## Compatibility

- **Kubernetes**: 1.24+
- **k3s**: v1.24+
- **MicroShift**: 4.13+
- **OpenShift Console Image**: latest (tested with origin-console:latest)
- **Ansible**: 2.9+
- **Python**: 3.6+

## Files

- `deploy.yml` - Main deployment playbook
- `remove.yml` - Cleanup/removal playbook
- `vars.example.yml` - Example variables file
- `ansible.cfg` - Ansible configuration
- `inventory` - Inventory file (localhost)

## Contributing

Contributions are welcome! Please ensure:
- Playbooks remain idempotent
- Variables are properly parameterized
- Documentation is updated
- Security best practices are followed

## License

This project uses the following open-source component:
- OpenShift Console: Apache 2.0

## References

- [OpenShift Console](https://github.com/openshift/console)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [k3s Documentation](https://docs.k3s.io/)
- [MicroShift Documentation](https://microshift.io/)
- [Ansible Kubernetes Collection](https://docs.ansible.com/ansible/latest/collections/kubernetes/core/)
