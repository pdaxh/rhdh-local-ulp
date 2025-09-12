# OpenShift Integration Setup for RHDH Local

This guide shows you how to integrate your RHDH Local with OpenShift for enhanced development workflows.

## 🎯 What You Can Do with OpenShift Integration

### **Current RHDH Features:**
- ✅ **Service Catalog** - Browse and manage services
- ✅ **TechDocs** - Documentation management  
- ✅ **Software Templates** - Create new projects
- ✅ **Search** - Find services, docs, and more
- ✅ **API Documentation** - OpenAPI specs
- ✅ **Tech Radar** - Technology visualization
- ✅ **Quay Integration** - Container registry

### **With OpenShift Integration, You Get:**
- 🔧 **Kubernetes/OpenShift Plugin** - View and manage OpenShift resources
- 🚀 **ArgoCD Integration** - GitOps workflow management
- 📊 **Cluster Monitoring** - See pods, services, deployments
- 🔄 **Pipeline Management** - OpenShift Pipelines integration
- 📈 **Resource Monitoring** - CPU, memory, storage usage
- 🛠️ **Service Mesh** - Istio integration (if enabled)

## 🚀 Setup Instructions

### **Step 1: Get OpenShift Cluster Access**

You need access to an OpenShift cluster. You can use:
- **OpenShift Local** (CRC) - For local development
- **OpenShift on AWS** - Managed OpenShift
- **OpenShift on Azure** - Managed OpenShift
- **Self-managed OpenShift** - Your own cluster

### **Step 2: Get Service Account Token**

```bash
# Login to your OpenShift cluster
oc login https://your-cluster.com

# Create a service account for RHDH
oc create serviceaccount rhdh-service-account -n default

# Give it necessary permissions
oc adm policy add-cluster-role-to-user cluster-reader system:serviceaccount:default:rhdh-service-account

# Get the service account token
oc get secret $(oc get serviceaccount rhdh-service-account -o jsonpath='{.secrets[0].name}') -o jsonpath='{.data.token}' | base64 -d

# Get cluster CA data
oc get configmap -n kube-system cluster-info -o jsonpath='{.data.kubeconfig}' | grep certificate-authority-data
```

### **Step 3: Update Environment Variables**

Create a `.env` file with your OpenShift credentials:

```bash
# Copy the example
cp .env.openshift .env

# Edit with your actual values
nano .env
```

Update these values:
- `K8S_SERVICE_ACCOUNT_TOKEN` - Your service account token
- `K8S_CA_DATA` - Your cluster CA data
- `ARGOCD_USERNAME` - ArgoCD username (if using GitOps)
- `ARGOCD_PASSWORD` - ArgoCD password (if using GitOps)

### **Step 4: Restart RHDH with OpenShift Integration**

```bash
# Stop current RHDH
docker compose down

# Start with OpenShift integration
docker compose up -d

# Check logs
docker compose logs rhdh
```

### **Step 5: Verify OpenShift Integration**

1. **Open RHDH**: http://localhost:7007
2. **Go to Catalog** - You should see your Python app
3. **Click on your Python app** - You should see a "Kubernetes" tab
4. **View OpenShift Resources** - Pods, services, deployments

## 🔧 Available OpenShift Features

### **Kubernetes Plugin Features:**
- **Resource Overview** - See all Kubernetes resources
- **Pod Management** - View pod status, logs, events
- **Service Discovery** - Browse services and endpoints
- **ConfigMap/Secret Management** - View configuration
- **Deployment Status** - Monitor application deployments

### **ArgoCD Integration:**
- **Application Management** - View GitOps applications
- **Sync Status** - Monitor application sync status
- **Deployment History** - Track deployment changes
- **Resource Health** - Monitor application health

### **OpenShift Pipelines:**
- **Pipeline Runs** - View and manage pipeline executions
- **Task Management** - Monitor individual tasks
- **Logs and Artifacts** - Access pipeline outputs

## 🎯 What You Can Do Now

### **1. Browse Your Services:**
- View your Python app in the catalog
- See OpenShift resources for each service
- Monitor health and status

### **2. Manage Deployments:**
- View deployment status
- Check pod logs
- Monitor resource usage

### **3. GitOps Workflows:**
- View ArgoCD applications
- Monitor sync status
- Track deployment history

### **4. Development Workflow:**
- Create new services using templates
- Deploy to OpenShift
- Monitor through RHDH

## 🚨 Troubleshooting

### **Common Issues:**

1. **Authentication Errors:**
   - Check service account token
   - Verify cluster permissions
   - Ensure cluster URL is correct

2. **Connection Issues:**
   - Verify cluster accessibility
   - Check network connectivity
   - Validate CA certificate

3. **Plugin Not Loading:**
   - Check dynamic plugins configuration
   - Restart RHDH container
   - Check logs for errors

### **Debug Commands:**

```bash
# Check RHDH logs
docker compose logs rhdh

# Test OpenShift connection
oc get pods

# Check service account
oc get serviceaccount rhdh-service-account

# Verify permissions
oc auth can-i get pods --as=system:serviceaccount:default:rhdh-service-account
```

## 📚 Next Steps

1. **Explore the Kubernetes Plugin** - See your OpenShift resources
2. **Set up ArgoCD** - If you want GitOps workflows
3. **Add More Services** - Deploy more applications to OpenShift
4. **Create Templates** - Build reusable deployment templates
5. **Monitor Everything** - Use RHDH as your central dashboard

## 🔗 Useful Links

- [Red Hat Developer Hub Documentation](https://docs.redhat.com/en/documentation/red_hat_developer_hub/)
- [OpenShift Documentation](https://docs.openshift.com/)
- [ArgoCD Documentation](https://argo-cd.readthedocs.io/)
- [Backstage Kubernetes Plugin](https://backstage.io/docs/features/kubernetes/)

