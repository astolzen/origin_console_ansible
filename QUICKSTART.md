# Quick Start Guide

This guide will help you quickly deploy the OpenShift Console to your Kubernetes cluster.

## Prerequisites Checklist

Before you begin, ensure you have:

- ✅ Kubernetes cluster running (k3s, MicroShift, or standard Kubernetes)
- ✅ `kubectl` installed and configured
- ✅ `ansible` installed (version 2.9+)
- ✅ `kubernetes.core` Ansible collection installed
- ✅ Python `kubernetes` library installed
- ✅ Ingress controller running in your cluster
- ✅ kubeconfig file with cluster-admin permissions
- ✅ DNS resolution configured (or /etc/hosts entry)

## Step 1: Install Prerequisites

### Install Required Tools

```bash
# Install Ansible
sudo apt-get install ansible  # Debian/Ubuntu
# or
sudo yum install ansible      # RHEL/CentOS

# Install Ansible Kubernetes collection
ansible-galaxy collection install kubernetes.core

# Install Python Kubernetes library
pip install kubernetes
```

### Verify Kubernetes Access

```bash
# Set your kubeconfig
export KUBECONFIG=/path/to/your/kubeconfig

# Verify cluster access
kubectl cluster-info
kubectl get nodes
```

### Check Ingress Controller

```bash
# For k3s (should show traefik)
kubectl get ingressclass

# For MicroShift (should show router pods)
kubectl get pods -n openshift-ingress

# For standard Kubernetes with nginx-ingress
kubectl get pods -n ingress-nginx
```

If you don't have an ingress controller on standard Kubernetes, install one:

```bash
# Install nginx-ingress
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.2/deploy/static/provider/cloud/deploy.yaml
```

## Step 2: Generate Service Account Token

Generate a long-lived token for the console to authenticate with Kubernetes:

```bash
# Set your kubeconfig
export KUBECONFIG=/path/to/your/kubeconfig

# Create service account (if it doesn't exist)
kubectl create serviceaccount openshift-console -n kube-system 2>/dev/null || true

# Generate token (valid for 1 year)
kubectl create token openshift-console -n kube-system --duration=8760h
```

**Important**: Copy the output token - you'll need it in the next step!

## Step 3: Get Kubernetes API Endpoint

Find your Kubernetes API server endpoint:

```bash
kubectl cluster-info
```

Example output:
```
Kubernetes control plane is running at https://192.168.1.100:6443
```

Copy the API endpoint URL (e.g., `https://192.168.1.100:6443`).

## Step 4: Configure Variables

Edit the `deploy.yml` file and update these critical variables:

```yaml
# Replace with your kubeconfig path
kubeconfig_path: "/path/to/your/kubeconfig"

# Replace with your desired console hostname
console_url: "console.example.com"

# Replace with your API server endpoint from Step 3
k8s_api_endpoint: "https://192.168.1.100:6443"

# Replace with your token from Step 2
bearer_token: "eyJhbGciOiJSUzI1NiIsImtpZCI..."
```

**Tip**: The bearer token is very long (around 900+ characters). Make sure to copy it completely!

## Step 5: Configure DNS

Make sure your console hostname resolves to your ingress controller IP.

### Option A: Local /etc/hosts (for testing)

```bash
# Get your ingress controller IP
kubectl get svc -n kube-system  # For k3s/Traefik
# or
kubectl get svc -n openshift-ingress  # For MicroShift
# or
kubectl get svc -n ingress-nginx  # For nginx-ingress

# Add to /etc/hosts (replace with your actual IP and hostname)
echo "192.168.1.100 console.example.com" | sudo tee -a /etc/hosts
```

### Option B: DNS Server (for production)

Configure a DNS A record:
```
console.example.com  A  192.168.1.100
```

## Step 6: Deploy Console

Run the deployment:

```bash
cd /path/to/origin-console
ansible-playbook deploy.yml
```

The deployment takes about 1-2 minutes. You should see output like:

```
PLAY RECAP *********************************************************************
localhost                  : ok=9    changed=5    unreachable=0    failed=0
```

## Step 7: Verify Deployment

Check the deployment status:

```bash
export KUBECONFIG=/path/to/your/kubeconfig

# Check deployment
kubectl get deployment openshift-console-deployment -n kube-system

# Check pod (should show Running)
kubectl get pods -n kube-system -l app=openshift-console

# Check ingress
kubectl get ingress openshift-console-ingress -n kube-system
```

All resources should show as ready/running.

## Step 8: Access Console

Open your browser and navigate to:

```
http://console.example.com
```

(Replace with your actual console URL)

You should see the OpenShift Console interface!

**Note**: The console uses HTTP (not HTTPS) by default. For production, consider adding TLS.

## Troubleshooting

### Console not accessible

**Problem**: Browser can't reach the console

**Solutions**:
1. Verify DNS resolution:
   ```bash
   ping console.example.com
   ```

2. Check if pod is running:
   ```bash
   kubectl get pods -n kube-system -l app=openshift-console
   ```

3. Check pod logs:
   ```bash
   kubectl logs -n kube-system -l app=openshift-console
   ```

4. Verify ingress:
   ```bash
   kubectl describe ingress -n kube-system openshift-console-ingress
   ```

### Console shows errors

**Problem**: Console loads but shows connection errors

**Solutions**:
1. Verify the API endpoint is correct:
   ```bash
   kubectl cluster-info
   ```
   Update `k8s_api_endpoint` in `deploy.yml` if different.

2. Check if the token is valid:
   ```bash
   # Test the token
   kubectl --token="YOUR_TOKEN" get pods -n kube-system
   ```

3. Restart the console:
   ```bash
   kubectl rollout restart deployment/openshift-console-deployment -n kube-system
   ```

### Token expired

**Problem**: Console says authentication failed

**Solution**: Generate and update the token:

```bash
# Generate new token
NEW_TOKEN=$(kubectl create token openshift-console -n kube-system --duration=8760h)

# Update secret
kubectl patch secret console-token -n kube-system -p "{\"data\":{\"token\":\"$(echo -n $NEW_TOKEN | base64 -w0)\"}}"

# Restart console
kubectl rollout restart deployment/openshift-console-deployment -n kube-system
```

### Ingress controller not working

**Problem**: Ingress resource created but not working

**For k3s**: Traefik should be installed by default. Check:
```bash
kubectl get pods -n kube-system -l app.kubernetes.io/name=traefik
```

**For MicroShift**: OpenShift Router should be installed. Check:
```bash
kubectl get pods -n openshift-ingress
```

**For standard Kubernetes**: Install nginx-ingress:
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.2/deploy/static/provider/cloud/deploy.yaml
```

## Cleanup

To remove all console resources:

```bash
ansible-playbook remove.yml
```

This will delete all resources created by the deployment.

## Next Steps

### Secure the Console

For production use, consider:
- Adding TLS certificates to the ingress
- Implementing OAuth authentication
- Using network policies to restrict access
- Setting up audit logging

### Customize Console

You can customize the console by:
- Changing the console image version
- Adjusting resource limits
- Modifying the number of replicas
- Customizing RBAC permissions

Edit the variables in `deploy.yml` and redeploy.

## Platform-Specific Notes

### k3s
- Uses Traefik ingress controller (built-in)
- Default ingress class: `traefik`
- Works out of the box

### MicroShift
- Uses OpenShift Router (built-in)
- Supports OpenShift Routes natively
- May need to change Ingress to Route in `deploy.yml`

### Standard Kubernetes
- Requires separate ingress controller installation
- Recommended: nginx-ingress or Traefik
- Configure ingress class accordingly

## Getting Help

If you encounter issues:

1. Check the [README.md](README.md) for detailed documentation
2. Review the [Troubleshooting](#troubleshooting) section above
3. Check pod logs: `kubectl logs -n kube-system -l app=openshift-console`
4. Verify all prerequisites are met
5. Ensure variables in `deploy.yml` are correctly set

## Summary

Congratulations! You now have the OpenShift Console running on your Kubernetes cluster. The console provides a user-friendly interface for managing your cluster resources, viewing logs, and monitoring workloads.

Key points to remember:
- Console URL: http://console.example.com (your configured URL)
- Authentication: Disabled (development mode)
- Token validity: 1 year
- Access: HTTP only (add TLS for production)

For detailed information, see [README.md](README.md).
