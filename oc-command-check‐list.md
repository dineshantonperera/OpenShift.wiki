1️⃣ Set up the oc environment (CRC)
@FOR /f "tokens=*" %i IN ('crc oc-env') DO @call %i


✔ Ensures the correct oc binary and environment variables are in your PATH.

Verify:

oc version

2️⃣ Login check
oc login -u developer https://api.crc.testing:6443


Confirm login:

oc whoami
oc whoami --show-server

3️⃣ Cluster health & access
oc status
oc cluster-info
oc get nodes


Expected:

Nodes in Ready state

No authentication errors

4️⃣ Project (namespace) checks
oc project
oc get projects


Switch project:

oc project <project-name>


Create a new project:

oc new-project my-project

5️⃣ Basic resource checks
oc get pods
oc get svc
oc get routes
oc get deployments


All namespaces (admin-style view):

oc get pods -A

6️⃣ Pod troubleshooting
oc describe pod <pod-name>
oc logs <pod-name>
oc logs <pod-name> -c <container-name>


Live logs:

oc logs -f <pod-name>

7️⃣ Application & build checks
oc get builds
oc get buildconfigs
oc get imagestreams


Start a build:

oc start-build <buildconfig-name>

8️⃣ Resource management
oc apply -f app.yaml
oc delete -f app.yaml
oc explain pod

9️⃣ User & permissions
oc get users
oc auth can-i create pods
oc auth can-i '*' '*' --all-namespaces

🔟 CRC-specific checks
crc status
crc console