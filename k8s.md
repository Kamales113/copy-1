COMMANDS FROM k8s_project.docx
================================

# Initial Setup - Install kubectl
curl -O https://s3.us-west-2.amazonaws.com/amazon-eks/1.24.11/2023-03-17/bin/linux/amd64/kubectl
chmod +x ./kubectl
sudo cp ./kubectl /usr/local/bin
export PATH=/usr/local/bin:$PATH

# Install AWS CLI
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Install Git
yum install git -y

# Update kubeconfig for EKS cluster
aws eks update-kubeconfig --name cluster-1 --region ap-south-1

# Get nodes
kubectl get nodes

# Clone the git repository
git clone https://github.com/N4si/K8s-voting-app.git

# Create namespace and set context
kubectl create ns cloudchamp
kubectl config set-context --current --namespace cloudchamp

# Navigate to manifests directory
ls
cd K8s-voting-app
cd manifests
ls

# Deploy MongoDB components
kubectl apply -f mongo-secret.yaml
kubectl apply -f mongo-statefulset.yaml
kubectl apply -f mongo-service.yaml
kubectl get pods

# Initialize MongoDB replica set
cat << EOF | kubectl exec -it mongo-0 -- mongo
rs.initiate();
sleep(2000);
rs.add("mongo-1.mongo:27017");
sleep(2000);
rs.add("mongo-2.mongo:27017");
sleep(2000);
cfg = rs.conf();
cfg.members[0].host = "mongo-0.mongo:27017";
rs.reconfig(cfg, {force: true});
sleep(5000);
EOF

# Insert data into MongoDB
cat << EOF | kubectl exec -it mongo-0 -- mongo
use langdb;
db.languages.insert({"name" : "csharp", "codedetail" : { "usecase" : "system, web, server-side", "rank" : 5, "compiled" : false, "homepage" : "https://dotnet.microsoft.com/learn/csharp", "download" : "https://dotnet.microsoft.com/download/", "votes" : 0}});
db.languages.insert({"name" : "python", "codedetail" : { "usecase" : "system, web, server-side", "rank" : 3, "script" : false, "homepage" : "https://www.python.org/", "download" : "https://www.python.org/downloads/", "votes" : 0}});
db.languages.insert({"name" : "javascript", "codedetail" : { "usecase" : "web, client-side", "rank" : 7, "script" : false, "homepage" : "https://en.wikipedia.org/wiki/JavaScript", "download" : "n/a", "votes" : 0}});
db.languages.insert({"name" : "go", "codedetail" : { "usecase" : "system, web, server-side", "rank" : 12, "compiled" : true, "homepage" : "https://golang.org", "download" : "https://golang.org/dl/", "votes" : 0}});
db.languages.insert({"name" : "java", "codedetail" : { "usecase" : "system, web, server-side", "rank" : 1, "compiled" : true, "homepage" : "https://www.java.com/en/", "download" : "https://www.java.com/en/download/", "votes" : 0}});
db.languages.insert({"name" : "nodejs", "codedetail" : { "usecase" : "system, web, server-side", "rank" : 20, "script" : false, "homepage" : "https://nodejs.org/en/", "download" : "https://nodejs.org/en/download/", "votes" : 0}});
db.languages.find().pretty();
EOF

# Deploy API components
kubectl apply -f mongo-secret.yaml
kubectl apply -f api-service.yaml
kubectl apply -f api-deployment.yaml

# Edit api-service.yaml (change app to role)
nano api-service.yaml
kubectl apply -f api-service.yaml

# Edit frontend-service.yaml (change app to role)
nano frontend-service.yaml
kubectl apply -f frontend-service.yaml

# Get services
kubectl get svc

# Edit frontend-deployment.yaml (paste external IP of api)
nano frontend-deployment.yaml

# Apply frontend deployment
kubectl apply -f frontend-deployment.yaml

# Restart frontend deployment
kubectl rollout restart deployment frontend -n cloudchamp

# Get services to get frontend external IP
kubectl get svc
