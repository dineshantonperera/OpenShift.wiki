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

-----------------------------------------------------------------------------------
Common OpenShift workloads
1️⃣ Deployment

Most modern OpenShift apps use this.

Check:

oc get deployment


Logs:

oc logs -f deployment/<name>

2️⃣ DeploymentConfig (DC)

Older / OpenShift-specific workload.

Check:

oc get dc


Logs:

oc logs -f dc/<name>

3️⃣ Job / CronJob

Used for one-time or scheduled tasks.

Check:

oc get job
oc get cronjob


Logs:

oc logs -f job/<name>

4️⃣ StatefulSet

Used for databases (Kafka, MongoDB, etc.)

Check:

oc get statefulset


Logs:

oc logs -f statefulset/<name>

Fast way to identify (recommended)

Run this and paste the output:

oc get all


That will show pods, deployments, dc, jobs, services, etc., and I’ll tell you exactly which workload you’re using and the right oc logs command.

If you just want logs NOW

Get a pod:

oc get pods


Pick one pod and run:

oc logs -f <pod-name>


If you want, paste:

oc get all


or

oc get pods