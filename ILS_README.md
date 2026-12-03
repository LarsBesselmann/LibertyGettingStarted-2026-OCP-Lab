# Tracking WebSphere Liberty deployments on OpenShift Container Platform using IBM License Service

![ILS_Banner.png](./images/media/ILS_Banner_EAR_WSHE.png)
    

**Last updated:** November 2026

**Status: ** Under Review

**Duration:** 30 minutes

Need support? Contact **Lars Besselmann, Sebastian Porro**

## Overview
This lab provides fundamental hands-on experience with tracking WebSphere Liberty deployment on OpenShift using Red Hat OpenShift. 

You can track your Liberty runtime usage in a Kubernetes cluster with the IBM License Service by configuring your WebSphereLibertyApplication custom resource file or the YAML file of a Kubernetes resource Deployment. The values that you specify depend on which Liberty product edition you deploy, how it is licensed, and whether you are using the WebSphere Liberty operator.

In this example, you will first install the IBM License Service.
Then you will use the Liberty operator to deploy the PlantsByWebSphere application with license information (annotations) into the OpenShift cluster.



## Objective

The objectives of this lab are to:

  - Install IBM License Service

  - Deploy WebSphere Liberty instances using the WebSphere Liberty Operator

  - Apply annotations to make the WebSphere Liberty instances detectable

If you want to learn in more detail how to deploy Liberty in containers, take a look at the tutorial: 
https://github.com/LarsBesselmann/LibertyGettingStarted-2026-OCP-Lab/blob/main/README.md

## Prerequisites

The following prerequisites must be completed prior to beginning this lab:

  - Familiarity with basic Linux commands

  - Have internet access

  - Access to the TechZone lab environment

## Accessing the lab environment

If you are doing this lab as part of an instructor led workshop (virtual or face to face), an environment has already been provisioned for you. The instructor will provide the details for accessing the lab environment.

Otherwise, you will need to reserve an environment for the lab. You can obtain one here. Follow the on-screen instructions for the “**Reserve now**” option.

[https://techzone.ibm.com/collection/liberty-getting-started-labs-demos/journey-liberty-deployment-on-open-shift](https://techzone.ibm.com/collection/liberty-getting-started-labs-demos/journey-liberty-deployment-on-open-shift)

The lab environment consists of a Desktop machine and several other VMs spinning up an OpenShift cluster five Linux VMs and an OpenShift cluster.



## Lab Tasks

In this lab, you will use IBM License Service to track the WebSphere Liberty deployments on Red Hat OpenShift.

**Main Steps per chapter:**

![ILS_Steps.png](./images/media/ILS_Steps.png)


<br>

# Part 0: Complete setup

To simplify the lab and to allow you to focus on the IBM License Service, certain software and artifacts have already been put in place for you. These are as follows:

- **podman** (for creating and running images) has been installed

- **oc** (OpenShift command Line tool for running OCP commands) has been installed

- **IBM Semeru Java SDKs** 

- **git, maven and other tools**

- The **PlantsByWebSphere Sample Application**, built as an Enterprise Archive file (EAR) is provided via git repository.

<br>

To complete the setup, the git project must be downloaded and the PlantsByWebSphere application must be installed. The steps are only necessary if you did not perform them as part of the lab **Rapidly deploy and configure your Java applications with WebSphere Liberty and OpenShift Container Platform**


1. Create Student directory and clone the project repository

       mkdir -p ~/Student/temp
       git clone https://github.com/LarsBesselmann/LibertyGettingStarted-2026-OCP-Lab ~/Student/temp
       mv ~/Student/temp/lab_sources/* ~/Student
       rm -rf ~/Student/temp
       ls -lrt ~/Student
    

2. Create podman container with the PlantsByWebSphere database pbwdb

       cd ~/Student

       sudo podman build -t plantsdb-db2 ./plantsdb-db2

       sudo podman run --privileged=true -d \
        --name plantsdb-db2 \
        -p 50000:50000 \
        -e LICENSE=accept \
        -e DB2INST1_PASSWORD=db2password \
        -e DBNAME=PLANTSDB \
        -v plantsdb-data:/database \
        plantsdb-db2

        netstat -an | grep 50000

3. Get the migration plan

       cp ~/Student/ama/plantsbywebsphereee6.ear_migrationPlan.zip ~/Downloads/

4. Extract the migration plan.

       rm -rf ~/Student/migrationPlan
       mkdir ~/Student/migrationPlan
       cd ~/Student/migrationPlan
       cp ~/Downloads/plantsbywebsphereee6.ear_migrationPlan.zip .
       unzip plantsbywebsphereee6.ear_migrationPlan.zip


# Part 1: Create the PlantsByWebSphere container image    

## 1.1: Prepare the migration plan


1.	Add the PlantsByWebSphere binary file to your migration plan and remove the placeholder.

        cp ~/Student/plantsbywebsphereee6.ear ~/Student/migrationPlan/target

        rm ~/Student/migrationPlan/target/plantsbywebsphereee6.ear.placeholder


2.	Add the db2 library files to your migration plan and remove the placeholder.

        cp ~/Student/db2_drivers/* ~/Student/migrationPlan/src/main/liberty/lib  

        rm ~/Student/migrationPlan/src/main/liberty/lib/*.placeholder

3.	Update the server.xml file to adjust the database endpoint and JPA spec. 

        sed -i 's/vm-1/desktop-2/g' /home/itzuser/Student/migrationPlan/src/main/liberty/config/server.xml
        sed -i 's/jpa-2.1/jpa-2.0/g' /home/itzuser/Student/migrationPlan/src/main/liberty/config/server.xml


4. Modify the "**Containerfile**" to specify a specific version of Liberty to deploy: in this case, **icr.io/appcafe/websphere-liberty:26.0.0.6-kernel-java8-openj9-ubi**

        sed -i 's/websphere-liberty:25.0.0.6-kernel-java8-openj9-ubi/websphere-liberty:26.0.0.6-kernel-java8-openj9-ubi/g' /home/itzuser/Student/migrationPlan/Containerfile


5. The `migration plan` is ready to be used to generate an image of your application running on WebSphere Liberty. To do this, you will use the **`Containerfile`** that comes with the migration plan.


## 1.2: Create the PlantsByWebSphere container

1.	Build the container image from the migration plan using podman

        cd ~/Student/migrationPlan

        podman build -f Containerfile --tag apps/pbw .

    - `-f` is the path to the `Containerfile` used to build the image
    - `--tag` allows you to define the name and version of the image to build
    - `.` is the "current directory" of the migration plan that includes the artifacts for building the container image. 

    The whole build process might take a couple of minutes.
    
2. Confirm the container image has been built.

        podman images | grep apps/pbw


    ![](./images/media/pbw-image-listed.png)


# Part 2: Log into OpenShift and tag the container

1. Login to OpenShift using your IBM ID 

        oc login -w --server=$OCP_CONSOLE_URL:6443

    A browser window will open where you need to log in via IBM ID.

2. Verify that the WebSphere Liberty Operator has been installed

        oc get operators -n openshift-operators | grep websphere-liberty

    The output should look like this:

    ![](./images/media/wlp-operator-installed.png)

    If nothing is returned, the WebSphere Liberty Operator is not installed and you must do it manually. To do so, perform the steps described in the **Appendix** and then continue here.

3. Make sure that there are no existing Liberty deployments. If there are other Liberty deployments, ILS will likely provide other results later on:

    To verify that there are no existing Liberty deployments, run the following command:
	
       oc get deployment --all-namespaces | grep -v openshift
       oc get pods --all-namespaces | grep -v openshift
    
    To delete an OCP deployment use a command like 'oc delete deployment -n <project> <deployment name>', for example:
    
       oc delete deployment -n apps-pbw plantsbywebsphereee6

    But in case the deployment was done via WebSphere Liberty Operator, this does not help as the Liberty Operator would redo the deployment. To delete the WebSphere Liberty application called `plantsbywebsphereee6`, use the following steps:

       oc get webspherelibertyapplication
       oc delete webspherelibertyapplication plantsbywebsphereee6

4. Create a new project where you will deploy the application. 

       oc new-project apps-pbw


5. Login to the OpenShift internal registry so you can push the image 

       oc registry login

    The command will return the registry public hostname which should be similar to (but maybe with a different base URL)

    `default-route-openshift-image-registry.apps.itz-e1vpbd.infra01-lb.dal14.techzone.ibm.com`

6. Tag the container image using the following podman command:

        imageReference="default-route-openshift-image-registry.${OCP_BASE_URL}/apps-pbw/pbw-app:1.0"
        echo $imageReference

        podman tag apps/pbw ${imageReference}

7. Verify the image was tagged

        podman images | grep pbw-app

    ![](./images/media/pbw-apps-tagged.png)


8. Push the container image to OpenShift internal registry 

       imageReference="default-route-openshift-image-registry.${OCP_BASE_URL}/apps-pbw/pbw-app:1.0"
       echo $imageReference

       podman push ${imageReference}


In previous steps, you configured the sensitive data that is needed, accepted the license, pointed to the image that is needed to pull,  and logged into OpenShift. Now, with a single command, you can deploy to OpenShift and configure the image. 

You must specify which overlay will provide the configuration (dev in this case).


# Part 3: Install the IBM License Service

The IBM License Service is not installed by default. You will do it as part of the section.

To install the IBM License Service, the ibm-licensing-catalog must be registered to OpenShift.

A CatalogSource is a Kubernetes Custom Resource managed by the Operator Lifecycle Manager (OLM). It acts as a curated "app store" repository — a registry of metadata pointing OLM to where operator bundles, versions, and installation instructions live.

By default, OpenShift ships with built-in Red Hat and Certified Partner catalogs, which appear in OperatorHub. Because IBM License Service is distributed from IBM's own container registry (icr.io/cpopen/ibm-licensing-catalog) rather than the default Red Hat catalogs, OLM has no awareness of it until you register a CatalogSource.

## 3.1 Check if the IBM License Service is already installed

The IBM License Service is not installed by default. But it is best practice to verify that is not installed before trying to install it.

1. Check if the IBM License Service is already installed:

    To verify the installation of License Service with CLI, run the following command:
	
       oc get deployment --all-namespaces | grep ibm-licensing-operator
    
    If a deployment is returned, ILS is already installed and you can skip the next steps and continue with the section how to acces the License Service.

## 3.2 Install the IBM Licensing Catalog

1. Install the ibm-licensing-catalog

    Execute the following comand to install the ILS catalog:

       cat <<EOF | oc apply -f -
       apiVersion: operators.coreos.com/v1alpha1
       kind: CatalogSource
       metadata:
           name: ibm-licensing-catalog
           namespace: openshift-marketplace
       spec:
           displayName: IBM License Service Catalog
           publisher: IBM
           sourceType: grpc
           image: icr.io/cpopen/ibm-licensing-catalog
           updateStrategy:
               registryPoll:
                   interval: 45m
           grpcPodConfig:
               securityContextConfig: restricted
       EOF

    Output:

    `catalogsource.operators.coreos.com/ibm-licensing-catalog created`


2. Verify that the CatalogSource for your IBM License Service operator is created.

        oc get pods -n openshift-marketplace | grep licensing
        oc get catalogsource -n openshift-marketplace | grep licensing

## 3.3 Install the IBM License Service Operator and the Service instance

1. Install the IBM License Service operator.

    1. Create a namespace for License Service.

            oc create namespace ibm-licensing

        Output: `namespace/ibm-licensing created`

    2. Create the operator group to deploy the OperatorGroup resource.

           cat <<EOF | oc apply -f -
           apiVersion: operators.coreos.com/v1
           kind: OperatorGroup
           metadata:
               name: licensing-og
               namespace: ibm-licensing
           spec:
               targetNamespaces:
               - ibm-licensing
           EOF

        Output: `operatorgroup.operators.coreos.com/licensing-og created`
 

    3. Create the subscription for License Service.

           export LS_CHANNEL=v4.2 
           cat <<EOF | oc apply -f -
           apiVersion: operators.coreos.com/v1alpha1
           kind: Subscription
           metadata:
             name: ibm-licensing-operator-app
             namespace: ibm-licensing
           spec:
             channel: $LS_CHANNEL
             installPlanApproval: Automatic
             name: ibm-licensing-operator-app
             source: ibm-licensing-catalog
             sourceNamespace: openshift-marketplace
           EOF

        Output: `subscription.operators.coreos.com/ibm-licensing-operator-app created`

    4. Verify that your License Service operator is installed:

           oc get pod -n ibm-licensing
 
        The licensing-operator pod should be shown as "Running". Otherwise wait and try again (It might take up to 15 minutes for all the pods to show the Running status.

    5. Update the License Service instance that was created during installation to accept the license.

           echo -e "
            spec:	\n
                license:	\n
                    accept: true	\
            " > accept-license.yaml

           cat accept-license.yaml

           oc patch IBMLicensing instance --type merge --patch-file accept-license.yaml

## 3.4 Access the IBM License Service 

1. Get the route of the IBM License Service

       oc get route -n ibm-licensing -o jsonpath='{range .items[*]}{.spec.host}{"\n"}{end}'

    The command should return something like `ibm-licensing-service-instance-ibm-licensing.apps.itz-eghtd1.infra02-lb.dal12.techzone.ibm.com`. If nothing is returned, wait a minute or so and then try the command again. Finally, it should return the route. 


2. Get the authentication token

       export LICENSING_URL=$(oc get route -n ibm-licensing -o jsonpath='{range .items[*]}{.spec.host}{"\n"}{end}')

       sudo echo "export LICENSING_URL=$LICENSING_URL" >> ~/.bashrc

       export TOKEN=$(kubectl get secret ibm-licensing-token -n ibm-licensing -o jsonpath='{.data.token}' |base64 -d)
       sudo echo "export TOKEN=$TOKEN" >> ~/.bashrc


3. Get the URL of the status page

    To display the URL of the ILS status page including token, use the command:

       echo https://${LICENSING_URL}/status?token=${TOKEN}

4. Access the status page via the command:

       /usr/bin/xdg-open "https://${LICENSING_URL}/status?token=${TOKEN}"

    After accepting the security warnings, you should see something like this:

    ![ILS_Status-Page-noWLP.png](./images/media/ILS_Status-Page-noWLP.png)

5. Retrieve the licensing snapshot audit_snapshot.zip file:

       mkdir ~/Student/ILS_reports
       cd ~/Student/ILS_reports
       timestamp=$(date +"%Y-%m-%d_%H_%M_%S")
       curl -k "https://${LICENSING_URL}/snapshot?token=${TOKEN}" --output audit_snapshot_$timestamp.zip

    Take a look at the content via the command:

       unzip -l audit_snapshot_*.zip

    The audit_snapshot*.zip contains files like:
    - bundled_products_2026-10-25_2026-11-24_itz-mopxrw-master-1.csv
    - products_2026-10-25_2026-11-24_itz-mopxrw-master-1.csv
    - bundled_products_daily_2026-10-25_2026-11-24_itz-mopxrw-master-1.csv
    - products_daily_2026-10-25_2026-11-24_itz-mopxrw-master-1.csv
    - data_condition.txt
    - data_condition.json
    - unrecognized-apps-2026-10-25-2026-11-24.csv
    - signature.rsa
    - pub_key.pem
    - checksum.txt

    You will look into the files later in the tutorial when Liberty instances have been deployed.

Useful links how to install the IBM License Service:
- https://www.ibm.com/docs/en/cloud-paks/foundational-services/4.x?topic=service-installing-license
- https://www.ibm.com/docs/en/cloud-paks/foundational-services/4.x?topic=registry-installing-license-service-openshift-container-platform

# Part 4: Track Liberty Deployments via IBM License Service 

Before you can track a Liberty deployment, you need to adjust the deployment configuration that is provided in the migration plan. This includes several steps:
- setting in the secret yaml the credentials for the database
- adjusting in the config map the database endpoint
- setting the image URL and accept the license

Then you will perform different deployments to see how they are tracked in IBM License Service.

<br>

**Main Steps per section:**

![ILS_Steps_4.x.png](./images/media/ILS_Steps_4.x.png)

<br>

## 4.1: Adjust the Plants application configuration files 

1. Create a directory for the application configuration

       mkdir -p ~/Student/deploy/dev

       cp ~/Student/migrationPlan/deploy/kustomize/base/application-cr.yaml ~/Student/deploy/dev
       cp ~/Student/migrationPlan/deploy/kustomize/base/plantsbywebsphereee6-configmap.yaml ~/Student/deploy/dev
       cp ~/Student/migrationPlan/deploy/kustomize/overlays/dev/plantsbywebsphereee6-secret.yaml ~/Student/deploy/dev

2. Update the **plantsbywebsphereee6-secret.yaml** file. 

    1. Add the credentials

           cd ~/Student/deploy/dev
           sed -i 's/Dmgr01Node_DB2INST1_user: <REPLACE_WITH_BASE64_ENCODED_DATA>/Dmgr01Node_DB2INST1_user: ZGIyaW5zdDE=/g' plantsbywebsphereee6-secret.yaml

           sed -i 's/Dmgr01Node_DB2INST1_password: <REPLACE_WITH_BASE64_ENCODED_DATA>/Dmgr01Node_DB2INST1_password: ZGIycGFzc3dvcmQ=/g' plantsbywebsphereee6-secret.yaml

           sed -i 's/WIMUserRegistry_1_Default01Cell_userRegistry_primaryAdminId: <REPLACE_WITH_BASE64_ENCODED_DATA>/WIMUserRegistry_1_Default01Cell_userRegistry_primaryAdminId: d2FzYWRtaW4=/g' plantsbywebsphereee6-secret.yaml

    2. Review the final file:

           cat plantsbywebsphereee6-secret.yaml

        The output should look like this:

        ![](./images/media/secret-yaml-pbw.png)

3.	Update the **plantsbywebsphereee6-configmap.yaml** file.

    1. Adjust the database endpoint

           cd ~/Student/deploy/dev
           sed -i 's/vm-1/desktop-2/g' plantsbywebsphereee6-configmap.yaml

    2. Review the final file:

           cat plantsbywebsphereee6-configmap.yaml

        The output should look like this:

        ![](./images/media/pbw-configmap-yaml-update.png)


4. Update the `application-cr.yaml` file
    
    1. Adjust the applicationImage

           cd ~/Student/deploy/dev
           echo $OCP_BASE_URL

           imageReference="default-route-openshift-image-registry.${OCP_BASE_URL}/apps-pbw\/pbw-app:1.0"
           echo $imageReference

           sed -i "s|IMAGE_REFERENCE|${imageReference}|g" application-cr.yaml

    2. Accept the license by setting `accept: true`

           sed -i 's/accept: false/accept: true/g' application-cr.yaml

    3. Review the updated **application-cr.yaml**
        
           cat ~/Student/deploy/dev/application-cr.yaml

        The output should look like this:

        ![](./images/media/application-cr-yaml-pbw.png)

    Review also the rest of the file. 
    - **replicas** specifies the number of pods
    - **envFrom** specifies the configMap to be used
    - you could also specify the license information


    If you run into any trouble, you can copy the content from below (but need to adjust the applicationImage URL).

        # Generated by IBM Migration Artifacts Bundler
        # Thu Oct 22 17:56:54 UTC 2026
        kind: WebSphereLibertyApplication
        apiVersion: liberty.websphere.ibm.com/v1
        metadata:
            name: plantsbywebsphereee6
        spec:
            replicas: 1
            applicationImage: default-route-openshift-image-registry.apps.itz-e1vpbd.infra01-lb.dal14.techzone.ibm.com/apps-pbw/pbw-app:1.0
            expose: true
            volumeMounts:
            - mountPath: /config/variables
                name: plantsbywebsphereee6-secret
                readOnly: true
            volumes:
                - name: plantsbywebsphereee6-secret
                secret:
                    secretName: plantsbywebsphereee6-secret
            envFrom:
                - configMapRef:
                    name: plantsbywebsphereee6-config
            service:
                port: 9443
            manageTLS: true
            license:
                accept: true


    The updated `application-cr.yaml` in the **dev** directory is now complete. The PlantsByWebSphere application configuration is finalized.  

    ___

## 4.2: Deploy the Liberty application and track it using the IBM License Service (ILS)


Start from scratch without any deployment:

1. Access the ILS Status Page:

       /usr/bin/xdg-open "https://${LICENSING_URL}/status?token=${TOKEN}"

    The ILS Status page should show no Liberty instance.

    ![ILS_Status-Page-noWLP.png](./images/media/ILS_Status-Page-noWLP.png)

    If you see any Liberty instances, delete the related deployments.

2. Create an OCP deployment for Liberty based on the configuration in 'dev':

       cd ~/Student/deploy
       oc apply -n apps-pbw -f dev/plantsbywebsphereee6-secret.yaml
       oc apply -n apps-pbw -f dev/plantsbywebsphereee6-configmap.yaml
       oc apply -n apps-pbw -f dev/application-cr.yaml

3. Verify the deployment:

       oc get deployment -n apps-pbw

    Wait for the `deployment` to be ready and available, as illustrated below:

        NAME                   READY   UP-TO-DATE   AVAILABLE  
        plantsbywebsphereee6   1/1     1            1    


4. Reload the ILS Status page and it should show a Liberty instance:

    ![ILS_Status-Page-1WLP-noLimit.png](./images/media/ILS_Status-Page-1WLP-noLimit.png)
    
    Let's take a look at the information:

    - The product is annotated for WebSphere Application Server which is based on PVUs.
    - The node has 8 cores
    - A CPU limit is not set, so the whole worker node will be licensed.
    - As each core is counted with 70 PVU, the metric value is 560.


5. Access the **IBM License Service** page for **Products**:

    The product page shows all products that have been discovered over time. For each product, the peak value is shown.

       /usr/bin/xdg-open "https://${LICENSING_URL}/products?token=${TOKEN}"

    ![ILS_Products_Page_WAS.png](./images/media/ILS_Products_Page_WAS.png)

    If WebSphere Application Server is not listed there, wait a moment and then reload the page. The discovery might take a minute or more.

6. Compare the findings with the deployment file.

       cat dev/application-cr.yaml

    ![ILS_application-cr1](./images/media/ILS_application-cr1.png)

    - No edition has been specified
    - No entitlement has been specified
    - No CPU limit has been specified

7. Adjust the deployment to add entitlement details.
    - Add the WebSphere Edition `IBM WebSphere Application Server`
    - Add the Metric `Virtual Processor Core (VPC)`
    - Add the Product Entitlement `IBM Enterprise Application Runtimes`
    
    To set these values, use the following commands: 

       cd ~/Student/deploy
       sed -i "s|#edition: IBM WebSphere Application Server|edition: IBM WebSphere Application Server|g" dev/application-cr.yaml
       sed -i "s|#metric: Virtual Processor Core (VPC)|metric: Virtual Processor Core (VPC)|g" dev/application-cr.yaml
       sed -i "s|#productEntitlementSource: IBM WebSphere Hybrid Edition|productEntitlementSource: IBM Enterprise Application Runtimes|g" dev/application-cr.yaml

    Then review the changes to the last few lines:

       cat dev/application-cr.yaml
    
    ![ILS_application-cr_EAR1.png](./images/media/ILS_application-cr_EAR1.png)

        
8. Apply the changed configuration and see the results: 
   
       cd ~/Student/deploy
       oc apply -n apps-pbw -f dev/application-cr.yaml

    Reload the ILS Status page and take a look at the changes:

    ![ILS_Status-Page-2WLP-noLimit.png](./images/media/ILS_Status-Page-2WLP-noLimit.png)
    
    - The product is annotated for WebSphere Application Server but now based on VPCs.
    - A CPU limit is not set, so the whole worker node (8 cores) will be licensed. This results in a WAS metric value of 8.
    - WAS Base has the ratio 11:2 within IBM Enterprise Application Runtimes (EAR), which means 11 deployed cores require 2 VPC of EAR.
    - As 8 WAS cores must be licensed and the ratio 11:2 applies, the EAR metric value is 2.

9. Access the **IBM License Service** page for **Products**:

    The product page shows all products that have been discovered over time. For each product, the peak value is shown.

       /usr/bin/xdg-open "https://${LICENSING_URL}/products?token=${TOKEN}"

    ![ILS_Products_Page_WAS_EAR](./images/media/ILS_Products_Page_WAS_EAR.png)

    The page should now show WAS as well as EAR. If EAR is not listed there, wait a moment and then reload the page.

10. Add a cpu limit to avoid that the whole worker node must be licensed.

    Go back to the open editor or open a new one.

        gedit ~/Student/deploy/dev/application-cr.yaml &

    Add the following 5 lines just the line after line 10:

        resources:
           requests:
               cpu: 300m
           limits:
               cpu: 800m
               memory: 512Mi

    ![ILS_application-cr3](./images/media/ILS_application-cr3.png)

    Make sure that the number of spaces before `resources` is correct, otherwise the deployment will fail.
    Save the changes but keep the editor open.

11. Apply the changes and see the results: 
   
        cd ~/Student/deploy
        oc apply -n apps-pbw -f dev/application-cr.yaml

    Reload the ILS Status page and take a look at the changes.

    ![ILS_Status-Page-3WLP-Limit.png](./images/media/ILS_Status-Page-3WLP-Limit.png)
    
    - A CPU limit has been recognized, so only those cores will be licensed (here 0.8 cores).
    - The total number of cores running WebSphere Liberty Base is 0.8 which will be rounded up to 1 core, which results in a WAS metric value of 1.
    - As only 1 core must be licensed with WAS Base and the EAR ratio 11:2 applies, the EAR metric value is 1.

12. Add additional replicas.

    Go back to the open editor or open a new one.

        gedit ~/Student/deploy/dev/application-cr.yaml &

    In line 8, change the number of replica to 5.

    ![ILS_application-cr4](./images/media/ILS_application-cr4.png)

    Save the changes and feel free to close the editor.

13. Apply the changes and see the results: 
   
        cd ~/Student/deploy
        oc apply -n apps-pbw -f dev/application-cr.yaml

    Reload the ILS Status page and take a look at the changes.

    ![ILS_Status-Page-4WLP-Replica.png](./images/media/ILS_Status-Page-4WLP-Replica.png)
    
    - You can now see 5 pods that are contributing to the number of licenses, each with 0.8 cores.
    - The total number or cores running WebSphere Liberty Base is 4 (5 x 0.8) which results in a WAS metric value of 4.
    
    - As only 4 cores must be licensed with WAS Base and the ratio 11:2 applies, the EAR metric value is 1.

14. Access the **IBM License Service** page for **Products**:

    The product page shows all products that have been discovered over time. For each product, the peak value is shown.

       /usr/bin/xdg-open "https://${LICENSING_URL}/products?token=${TOKEN}"

    ![ILS_Products_Page_WAS_EAR2](./images/media/ILS_Products_Page_WAS_EAR2.png)

    As you can see, the products page looks the same as before:
    - It still reports for EAR a metricQuanity of 2 even though the number of currently used EAR entitlements is only 1. 
    - It still reports WAS as standalone product based on VPCs even though the WAS instance is no longer running. 
    
    This is due to the fact that the products page reports always the peak and will not change until the peak per product increases or the peak expired (date is more than 30 days old). 

15. Access the **IBM License Service** page for **Bundled products**:

    ILS provides a **Bundled products report (last 30 days)**.
    The report can be accessed via the ILS Portal.


        /usr/bin/xdg-open "https://${LICENSING_URL}/bundled_products?token=${TOKEN}" 
    
    ![ILS_Bundled_Products_Page_WAS.png](./images/media/ILS_Bundled_Products_Page_WAS.png)

    For each bundled product, the quantities are reported. In this case, there is only one bundled product listed:
    
    - IBM WebSphere Application Server with a metricMeasuredQuantity of 8 VPCs and a metricConvertedQuantity of 2 based on the EAR ratio 11:2.
    This does not reflect the current deployment of Liberty Base but the scenario where 1 pods was deployed with EAR annotations but without a cpu limit, so capped at 8 cores.


## 4.3: Deploy another Liberty application and track it using the IBM License Service (ILS)

The current deployment assumes that the application requires Liberty Base entitlements. But in fact, the deployment only requires WebSphere Liberty Core. Therefore you will trigger a second deployment.

Comment: In the scenario covered in the lab, Liberty Core was deployed on the second day to provide more insight.

1. Review the **Technology Report** which is part of the migration plan and you will find out that the application only requires WebSphere Liberty Core.

       /usr/bin/xdg-open ~/Student/migrationPlan/reports/plantsbywebsphereee6.ear_TechnologyReport.html 

    ![PBW_Liberty_Core.png](./images/media/PBW_Liberty_Core.png)

    This does not mean automatically that only Liberty Core features have been installed into the container but gives an indication. There are different options to make sure that only Liberty Core features are installed: 
    - Compare the list of installed features (via command `productInfo featureInfo`) with the list of features per edition at:
    https://www.ibm.com/support/knowledgecenter/SSAW57_liberty/com.ibm.websphere.wlp.nd.multiplatform.doc/ae/rwlp_feat.html

    - Install the Liberty Core license file (wlp-core-license.jar). The license file installation will fail if the Liberty installation contains features not covered by the license. After the license file is installed, you cannot install features that are not covered by the license. You can find more details at:
        https://www.ibm.com/docs/en/was-liberty/core?topic=archives-applying-license-liberty-installations


2. Let's create a second application and deployment, this time for Liberty Core.
 
    1. Duplicate the existing deployment yaml files:

            cd ~/Student/deploy
            cp -r dev stage

    2. For the stage environment, change the name of the Liberty application and deployment from `plantsbywebsphereee6` to `plantsbywebsphereee6s`:

           sed -i '0,/name: plantsbywebsphereee6/s/name: plantsbywebsphereee6/name: plantsbywebsphereee6s/' stage/application-cr.yaml

    3. Adjust the application-cr.yaml to use Liberty Core only:

           sed -i "s|edition: IBM WebSphere Application Server|edition: IBM WebSphere Application Server Liberty Core|g" stage/application-cr.yaml

        You can find more details about Liberty Core annotations at https://www.ibm.com/docs/en/was-liberty/core?topic=container-tracking-liberty-license-use-in-kubernetes


    4. Change the number of replica for stage from 5 to 10:

           cd ~/Student/deploy
           sed -i "s|replicas: 5|replicas: 10|g" stage/application-cr.yaml

    5. Review the changes:

           cat stage/application-cr.yaml

        ![ILS_application-cr5](./images/media/ILS_application-cr5.png)


    6. Deploy the second application:

           cd ~/Student/deploy
           oc apply -n apps-pbw -f stage/application-cr.yaml

    7. Take a look at the deployment status:

        1. To get the status of all WebSphere Liberty applications, use the following command:

               oc get webspherelibertyapplication

        2. To see the deployments including the number of replica, use the command:

               oc get deployments

        3. To get more details about the new deployment, use the following command:

               oc describe deployment plantsbywebsphereee6s

        4. To verify that all replica have been started, use the command:

               oc get pods
        
        5. Wait until all pods are running before proceeding with the next step.

    8. Reload the ILS Status page and take a look at the changes.

        ![ILS_Status-Page-5WLP-Replica.png](./images/media/ILS_Status-Page-5WLP-Replica.png)
    
        As you can see, two products are now contributing to the overall number of entitlements.
        - **WebSphere Application Server Liberty Core** with 10 pods of 0.8 cores each, so 8 cores in total.
            - This results in a Liberty Core metric value of 8. 
            - Due to the EAR ratio 11:1, this deployment requires 1 VPC of EAR.
        - **WebSphere Application Server** (Base) with 5 pods of 0.8 cores each, so 4 cores in total.
            - This results in a WAS metric value of 4. 
            - Due to the EAR ratio 11:2, this deployment requires 1 VPC of EAR. 

## 4.4: Access the other statistics of the IBM License Service (ILS)

1. Access the **IBM License Service** page for **Products**:

    The **Products** page displays the **Products report (last 30 days)**. Either reload the related browser page or open it via: 

       /usr/bin/xdg-open "https://${LICENSING_URL}/products?token=${TOKEN}"
    
    As you can see, the product page contains 2 products.

    ![ILS_Products_Page_WAS_EAR2.png](./images/media/ILS_Products_Page_WAS_EAR2.png)
    
    For each product, the quantities are reported:

    - **IBM Enterprise Application Runtimes** with a quantity of 2 VPCs.
    As you can see from the metricPeakDate, this is not the current deployment but from the day before where Liberty Core was not deployed. The reason is that the deployment of Liberty Core did not increase the peak value of EAR.
    - WebSphere Application Server still reflects the intial WAS deployment when no annotations and no CPU limit was set.

2. Access the **IBM License Service** page for **Bundled products**:

    The **Bundled Products** page displays the **Bundled products report (last 30 days)**. Either reload the related browser page or open it via: 

       /usr/bin/xdg-open "https://${LICENSING_URL}/bundled_products?token=${TOKEN}" 
    
    ![ILS_Bundled_Products_Page_WAS.png](./images/media/ILS_Bundled_Products_Page_WAS.png)

    As you can see, **Liberty Core** is not listed. This is due to the fact that the first peak value of 2 for EAR was on the first day when Liberty Core was not deployed and the metricQuantity of 2 was a result of the WAS deployment (where WAS was deployed with EAR annotations but without a CPU limit defined). 

3. Review the **IBM License Service Snapshot** audit_snapshot zip:

    In the screenshots below, Liberty Core was deployed on the second day. Therefore the screenshots might look slightly different than yours. Below the instructions to create your own snapshot. If you prefer, you can also use the following snapshot:
    
       ls ~/Student/ILS/audit_snapshot_1_*.zip


    1. Backup existing snapshots and retrieve the snapshot

           mkdir -p ~/Student/ILS_reports/backups
           cd ~/Student/ILS_reports
           mv audit_snapshot_*.zip backups
           timestamp=$(date +"%Y-%m-%d_%H_%M_%S")
           curl -k "https://${LICENSING_URL}/snapshot?token=${TOKEN}" --output audit_snapshot_$timestamp.zip

    2. Extract the content into a temp directory:

           rm -rf ~/Student/ILS_reports/temp 
           mkdir -p ~/Student/ILS_reports/temp 
           unzip audit_snapshot_*.zip -d ~/Student/ILS_reports/temp 

    3. Review the csv for **bundled products**

           column -t -s, temp/bundled_products_20*.csv | less -S

        ![ILS_bundled_products_1_csv.png](./images/media/ILS_bundled_products_1_csv.png)

        To make it more readable, here the main content.

        ![ILS_bundled_products_1_csv_extract.png](./images/media/ILS_bundled_products_1_csv_extract.png)

        As you can see, the report contains only one bundled product which WAS. The cloudpakId represents IBM Enterprise Application Runtimes, see for example at 
        https://www.ibm.com/docs/en/was-liberty/base?topic=container-tracking-liberty-license-use-in-kubernetes#twlp_ins_license_service__ear-base

        Press `q`to quit the view.

    4. Review the csv for **products**  

           column -t -s, temp/products_20*.csv | less -S

        ![ILS_products_1_csv.png](./images/media/ILS_products_1_csv.png)

        As you can see, the report contains the different products (here EAR and WAS), their metric, their peak quantity and the date when the peak happened.

        Press `q`to quit the view.


    5. Review the csv for **bundled products daily**

        To get more details where the peak numbers come from, take a look at the daily's reports.

           column -t -s, temp/bundled_products_daily_*.csv | less -S

        ![ILS_bundled_products_daily_1_csv.png](./images/media/ILS_bundled_products_daily_1_csv.png)

        To make it more readable, here the main content.

        ![ILS_bundled_products_daily_1_extract_csv.png](./images/media/ILS_bundled_products_daily_1_extract_csv.png)


        As you can see from the screenshot (which was captured after the first Liberty Core deployment on the second day), the report contains per day the different bundled products (here WAS and Liberty Core), their converted quantity and their peak of the day.
        In case you run your environment only for one day, you see a mix.
        - On the **first day**, only WAS was deployed. As the initial deployment with EAR annotations had no CPU Limit, 8 cores have been reported which result into a **MetricMeasuredQuantity of 8** which converts into a **metricConvertedQuantity of 2**.  
        - On the **second day** both bundled products **WAS** and **Liberty Core** are reported.
            - **Liberty Core** with 10 pods of 0.8 cores each results in a **MetricMeasuredQuantity of 8** which converts into a **metricConvertedQuantity of 1** for EAR. 
            - **WAS** with 5 pods with 0.8 cores each results in a **MetricMeasuredQuantity of 4** which converts into a **metricConvertedQuantity of 1** for EAR.  
        - The overall **metricConvertedQuantity** for EAR is 2 on both dates.

        Press `q`to quit the view.

    6. Review the csv for **products daily**  

           column -t -s, temp/products_daily_*.csv | less -S

        ![ILS_products_daily_1_csv.png](./images/media/ILS_products_daily_1_csv.png)

        As you can see from the screenshot (which was captured after running ILS for two days), the report contains per day the different products (here EAR and WAS), their metric quantity and their peak of the day. In case you run your environment only for one day, you only see a mix.

        - For EAR, the value of Metric Quantity is 2 on both days. See **bundled products daily** above for details.

        - **WAS** based on the PVUs metric is only listed on the first day. This is caused by the fact that the initial WAS deployment did not have any annotations defined, so the defaults were used (which is WAS based on PVUs). As no cpu limit was defined at that time, the whole worker node was counted which results based on 70 PVUs per core into 560 PVUs. 
        As this deployment was removed during the first day, the product is no longer listed on day 2.

        Press `q`to quit the view.

    7. Verify that there are no unrecognized apps.
        It is recommended to review the file unrecognized-apps-*.csv to make sure it is empty.

            cat temp/unrecognized-apps-20*.csv

4. Adjust the WAS deployment slightly to increase the peak for EAR.

    1. Change the CPU limit for stage from 0.8 to 1.2.

           cd ~/Student/deploy
           sed -i "s|cpu: 800m|cpu: 1100m|g" dev/application-cr.yaml

    2. Review the changes

            cat dev/application-cr.yaml

        ![ILS_application-cr6a](./images/media/ILS_application-cr6a.png)


    3. Deploy the updated application to dev

           cd ~/Student/deploy
           oc apply -n apps-pbw -f dev/application-cr.yaml

    4. Reload the ILS Status page and take a look at the changes.

        ![ILS_Status-Page-WAS_WLPCore-Replica-2](./images/media/ILS_Status-Page-WAS_WLPCore-Replica-2.png)
    
        As you can see, two products are now contributing to the overall number of entitlements.
        - **WebSphere Application Server Liberty Core** with 10 pods of 0.8 cores each, so 8 cores in total. 
            - This results in a Liberty Core metric value of 8. 
            - Due to the EAR ratio 11:1, this deployment requires 1 VPC of EAR.
        - **WebSphere Application Server** (Base) with 5 pods of 1.2 cores each, so 6 cores in total.
            - This results in a WAS metric value of 6. 
            - Due to the EAR ratio 11:2, this deployment requires 2 VPC of EAR. 
        This results into a EAR Metric Value of 3, so the value increased compared to the previous scenario.

    5. Access the **IBM License Service** page for **Products**:

        Either reload the related browser page or open it via: 

            /usr/bin/xdg-open "https://${LICENSING_URL}/products?token=${TOKEN}"
    
        As you can see, the product page contains 2 products.

        ![ILS_Products_Page_WAS_EAR3.png](./images/media/ILS_Products_Page_WAS_EAR3.png)
    
        For each product, the quantities are reported:

        - **IBM Enterprise Application Runtimes** with a quantity of 3 VPCs.
        As you can see from the metricPeakDate, this is the current deployment.
        - WebSphere Application Server still reflects the intial WAS deployment when no annotations and no CPU limit was set.

    5. Access the **IBM License Service** page for **Bundled products**:

        Either reload the related browser page or open it via: 

            /usr/bin/xdg-open "https://${LICENSING_URL}/bundled_products?token=${TOKEN}" 
    
        ![ILS_Bundled_Products_Page_WAS_Core.png](./images/media/ILS_Bundled_Products_Page_WAS_Core.png)

        As you can see, now two bundled products are listed:
        - **Liberty Core** is now listed and contributes a **metricConvertedQuantity of 1**. The peak value was reached first on the first day.
        - **WAS** now contributes a **metricConvertedQuantity of 2** to EAR. The peak value was reached first on the second day.

    6. Feel free to create a new snapshot or take a look at the one that has been captured during tutorial creation. 

            ls ~/Student/ILS/audit_snapshot_2_*.zip


## 4.5: License capping 

IBM License Service applies capping on node level if the sum of pods cpu limits exceeds the node capacity. Capping is indicated in the ILS Status Page by the message "**Capping at node level - sum of pods cpu limits exceeds node capacity**". 
You will now trigger a deployment of Liberty Core that will cause a capping.

## 4.5.1: Trigger License capping 

Comment: In the scenario covered in the lab, Liberty Core capping was triggered on the third day to provide more insight.

1. Open the ILS Status Page to review the current reporting:
    Either reload the related browser page or open it via: 

       /usr/bin/xdg-open "https://${LICENSING_URL}/status?token=${TOKEN}"

    ![ILS_Status-Page-Capping1.png](./images/media/ILS_Status-Page-Capping1.png)

    - The metric value for Enterprise Application Runtimes should be 3 as in the screenshot.
    - The metric value for WAS Liberty Core should be 8.
    - The metric value for WebSphere Application Server should be 6.
    

2. For the Liberty Core deployment in stage, change the CPU limit from 0.8 to 2.5.

       cd ~/Student/deploy
       sed -i "s|cpu: 800m|cpu: 2500m|g" stage/application-cr.yaml

3. Review the changes

       cat stage/application-cr.yaml

    ![ILS_application-cr6](./images/media/ILS_application-cr6.png)


4. Deploy the stage application

       cd ~/Student/deploy
       oc apply -n apps-pbw -f stage/application-cr.yaml

5. Take a look at the deployment status and wait until it is ready.

       oc get deployments

6. Reload the ILS Status page and take a look at the changes.

    ![ILS_Status-Page-Capping2.png](./images/media/ILS_Status-Page-Capping2.png)
    
    As you can see, the metric value for EAR has increased from 3 to 4.
    - WebSphere Application Server (Base) contributes as before with 5 pods of 1.1 cores each, so 5.5 cores in total. 
        - This results in a WAS metric value of 6. 
        - Due to the EAR ratio 11:2, this deployment requires 2 VPC of EAR.

    - WebSphere Application Server Liberty Core contributes with 10 pods of 2.5 cores each 16 cores in total.
        - In a Kubernetes cluster with 25 or more cores, the Liberty Core deployment would result in a Liberty Core metric value of 25. 
        - But as you can see from the screenshot, there is some capping on node 2 indicated by the message "**Capping at node level - sum of pods cpu limits exceeds node capacity**".
            - 3 of the 10 Liberty Core pods are deployed to the first node. The sum of the pod cpu limits on that node is 7.5 which is less than the node capacity of 8 cores. 
            - 7 of the 10 Liberty Core pods are deployed to the second node. The sum of the pod cpu limits on that node is 17.5 (7 x 2.5) while the node capacity is 8 cores. Due to this, only 8 cores are counted for the second node. 
        - In total 15.5 cores are counted for all Liberty Core pods which results in a Liberty Core metric value of 16.
        - Due to the EAR ratio 11:1, this deployment requires 2 VPC of EAR.
    
    As you have seen from the scenario above, the capping happened on node level and the capping is done per product.


## 4.5.2: Review the statistcs in the ILS portal

1. Access the **IBM License Service** page for **Products**:

    Either reload the related browser page or open it via:

       /usr/bin/xdg-open "https://${LICENSING_URL}/products?token=${TOKEN}"
    
    As you can see in the screenshot, the product page contains 2 products with their peak date.

    ![ILS_Products_Page_Capping.png](./images/media/ILS_Products_Page_Capping.png)
    
    For each product, the peak quantities are reported together with the peak date:

    - IBM Enterprise Application Runtimes with a quantity of 4 VPCs.

        As the peak for EAR was triggered by the capping scenario, the metricPeakDate in the screenshot is the third day.
    - WebSphere Application Server with a quantity of 560 PVUs.
    
        As the peak for WAS was triggered by the initial deployment without annotations, the metricPeakDate in the screenshot is the first day.

    Let's take a look at the page for bundled products.


2. Access the **IBM License Service** page for **Bundled products**:

    Either reload the related browser page or open it via: 

       /usr/bin/xdg-open "https://${LICENSING_URL}/bundled_products?token=${TOKEN}" 
    
    ![ILS_Bundled_Products_Page_Capping.png](./images/media/ILS_Bundled_Products_Page_Capping.png)

    For the peak date per product, the quantities of the bundled products are reported. In the screenshot, these are the values for the third day:
    
    - IBM WebSphere Application Server with a metricMeasuredQuantity of 6 and a metricConvertedQuantity of 2 based on the EAR ratio 11:2.

    - IBM WebSphere Application Server Liberty Core with a metricMeasuredQuantity of 16 VPCs and a metricConvertedQuantity of 2 based on the EAR ratio 11:1.

To get more insight, let's take a look at the snapshot.

## 4.5.3: Review the statistics in the ILS snapshot

In the screenshots below, Liberty Core was deployed on the second day. The capping scenario was done on the third day. 
Therefore the screenshots might look slightly different than yours. Below the instructions to create your own snapshot. If you prefer, you can also use the following snapshot:
    
       ls ~/Student/ILS/audit_snapshot_3_*.zip

1. Review the snapshot

    1. Backup existing snapshots and retrieve the snapshot

           mkdir -p ~/Student/ILS_reports/backups
           cd ~/Student/ILS_reports
           mv audit_snapshot_*.zip backups
           timestamp=$(date +"%Y-%m-%d_%H_%M_%S")
           curl -k "https://${LICENSING_URL}/snapshot?token=${TOKEN}" --output audit_snapshot_$timestamp.zip

    2. Extract the content into a temp directory:

           rm -rf ~/Student/ILS_reports/temp 
           mkdir -p ~/Student/ILS_reports/temp 
           unzip audit_snapshot_*.zip -d ~/Student/ILS_reports/temp 

    3. Review the csv for **products**  

           column -t -s, temp/products_20*.csv | less -S

        ![ILS_products_csv_Capping.png](./images/media/ILS_products_csv_Capping.png)

        In the screenshot, the peak value for EAR was first achieved on the thrid day while the peak for WAS was first achieved on the first day. Next take a look at the products daily statistics to verify that the peak occured on the first day.

        Press `q`to quit the view.

    4. Review the csv for **products daily**  

           column -t -s, temp/products_daily_*.csv | less -S

        ![ILS_products_daily_csv_Capping.png](./images/media/ILS_products_daily_csv_Capping.png)

        In the screenshot, you can see metricQuantity per day and product. For each product, you can also see the product id: 
        - For EAR, the metricQuantity increased from day to day due to the additional workload that was added. The metricQuantity peak of 4 was first achieved on the third day. 
        - For WAS, the metricQuantity of 560 was on the first day and the product was not detected on the later days. 

        Next take a look which bundled products contributed to that peak.

    5. Review the csv for **bundled products**

           column -t -s, temp/bundled_products_20*.csv | less -S

        ![ILS_bundled_products_csv_Capping_extract.png](./images/media/ILS_bundled_products_csv_Capping_extract.png)

        In the screenshot, you can see that the peak for EAR was on the third day and the following bundled products contributing to the peak:
        - Liberty Core is listed with 16 cores (metricMeasuredQuantity) which results into 2 VPCs of EAR (metricConvertedQuantity). <br>
        (Hint: This was the Liberty Core deployment of 10 pods of 2.5 cores each.)
        - WAS is listed with 6 cores (metricMeasuredQuantity) which results into 2 VPCs of EAR (metricConvertedQuantity). <br>
        (Hint: This was the WAS deployment with 5 pods of 1.1 cores each.)

        Finally let's review how the usage of the bundled products changed over the days.
        
        Press `q`to quit the view.

    6. Review the csv for **bundled products daily**

           column -t -s, temp/bundled_products_daily_*.csv | less -S

        ![ILS_bundled_products_daily_csv_Capping_extract.png](./images/media/ILS_bundled_products_daily_csv_Capping_extract.png)

        In the screenshot, you can see for the bundled products in EAR: 
        - The metricConvertedQuantity for Liberty Core increased from 1 on the second day to 2 on the third day.
        - The metricConvertedQuantity for WAS Base was stable at 2 on all three days. 
        - The EAR quantity in total was 2 on the first day, 3 on the second day and 4 at the third day. 

        To reflect where the peaks per day and product come from:
        - For Liberty Core: 
            - Day 1: There was no WAS Liberty Core deployment, so nothing to report
            - Day 2: The metricMeasuredQuantity 8 reflects the 10 pods of 0.8 cores each
            - Day 3: The metricMeasuredQuantity 16 reflects the 10 pods of 2.5 cores each and capping applied
        - For WAS Base: 
            - Day 1: The metricMeasuredQuantity 8 reflects the 1 pod with EAR annotations but without CPU limit defined.
            - Day 2: The metricMeasuredQuantity 6 reflects the 5 pods of 1.1 cores each.
            - Day 3: The metricMeasuredQuantity 6 reflects the 5 pods of 1.1 cores each.
            
        Press `q`to quit the view.

## 4.6: Create a deployment for another bundle

Now let's try take a look what happens if you deploy another WAS Base instance but with a different prodct bundle.

1. Access the ILS Status Page:

       /usr/bin/xdg-open "https://${LICENSING_URL}/status?token=${TOKEN}"

    ![ILS_Status-Page-test1.png](./images/media/ILS_Status-Page-test1.png)

2. Let's create a third application and deployment, this time again for WAS Base but for the bundle WebSphere Hybrid Edition (WSHE).
 
    1. Duplicate the existing deployment yaml files:

            cd ~/Student/deploy
            cp -r dev test

    2. For the test environment, change the deployment name:

           sed -i '0,/name: plantsbywebsphereee6/s/name: plantsbywebsphereee6/name: plantsbywebsphereee6t/' test/application-cr.yaml

    3. Adjust the application-cr.yaml to use WebSphere Hybrid Edition:

           sed -i "s|productEntitlementSource: IBM Enterprise Application Runtimes|productEntitlementSource: IBM WebSphere Hybrid Edition|g" test/application-cr.yaml

    4. Change the number of replica for test from 5 to 1:

           sed -i "s|replicas: 5|replicas: 1|g" test/application-cr.yaml

    5. Review the changes:

           cat test/application-cr.yaml

        ![ILS_application-cr-test](./images/media/ILS_application-cr-test.png)


    6. Deploy the second application:

           cd ~/Student/deploy
           oc apply -n apps-pbw -f test/application-cr.yaml

    7. Take a look at the deployment status:

           oc get deployments

        Wait until the deployment is ready.

3. Reload the ILS Status page and take a look at the changes.

    ![ILS_Status-Page-test1a.png](./images/media/ILS_Status-Page-test1a.png)
    
    As you can see, two bundles are listed now:
    - **IBM Enterprise Application Runtimes** with a metric value of 4 (as before)
    - **IBM WebSphere Hybrid Edition** with a metric value of 1 (new)

    Scroll down to the section **Bundled products**:

    ![ILS_Status-Page-test1b.png](./images/media/ILS_Status-Page-test1b.png)
    
    - The details for Liberty Core and WAS Base related to the EAR deployment did not change. 
    - There is a new block for WAS Base related to WSHE (different Product ID and different Product Ratio). One pod with 1.1 cores was detected, which is rounded up to 2 core (see Metric Value) and results based on the WSHE ratio 4:1 for WAS Base into 1 VPC of WSHE.
    
    <br>

    **Result: The current deployment with 10 pods of Liberty Core and 6 pods of WAS Base requires 4 VPCs of EAR plus 1 VPC of WSHE.**

    <br>
    
4. Change the test deployment to EAR

    Now let's assign the new pod to the EAR bundle.

    1. Adjust the application-cr.yaml to use WebSphere Hybrid Edition:

           cd ~/Student/deploy
           sed -i "s|productEntitlementSource: IBM WebSphere Hybrid Edition|productEntitlementSource: IBM Enterprise Application Runtimes|g" test/application-cr.yaml

    2. Deploy the second application:

           oc apply -n apps-pbw -f test/application-cr.yaml

5. Reload the ILS Status page and take a look at the changes.

    ![ILS_Status-Page-test1c.png](./images/media/ILS_Status-Page-test1c.png)
    
    As you can see, only EAR is listed now:
    - **IBM Enterprise Application Runtimes** with a metric value of 4 (as before)
    - **WebSphere Aplication Server Liberty Core** has the metric value of 16 as before.
    - **WebSphere Aplication Server** has the metric value of 7 now (6 before).

    <br>    

    **Result:** 
    - When deploying 5 WAS pods of 1.1 cores each with EAR and 1 pod of 1.1 cores via WSHE, the deployment requires 2 VPCs of EAR plus 1 VPC of WSHE.
    - When deploying 6 WAS pods of 1.1 cores each with EAR, the deployment requires 2 VPCs of EAR.
    <br>

### So what does it mean?

- If you use a mixture of different bundles (here EAR and WSHE) the number of required entitlements is likely higher than if you cover every pod within the cluster with the same bundle.

- In the demonstrated case, the new pod licensed via WSHE required an additional entitlement while the same pod licensed via EAR did not.

- Therefore it is always recommended to not use a mixture of different WebSphere bundles within a cluster.

<br>
Optional: 
There is also a snapshot for the mixed bundle scenario.

        ls ~/Student/ILS/audit_snapshot_4_*.zip

<br>

## 5: Summary and lessons learned regarding IBM License Service

Here the main findings:

**Annotations and CPU Limits:**
- The usage of an IBM Liberty container image does not result into the container being detected by ILS. Annotations are required to make it visible to ILS.
- If a container image is deployed via WebSphere Liberty operator, it will be detected by default as WAS pod and tracked based on PVUs.
- To make sure the Liberty pods are discovered correctly, the correct annotations need to be applied. There are different annotations for WAS Base (incl. traditional WAS and Liberty Base) and Liberty Core.
- To avoid the whole worker node to be counted, the definition of CPU limits are required.

**IBM License Service Portal and reports**
- The ILS snapshot helps to get an understanding when the peak happened and which bundled products contribute to it. It also provides a historical view about the consumption per day.
- The ILS portal pages for products and bundled products provide a quick view wabout the products peak and which products contribute to the peak.
- The ILS portal status pages provides details about the current usage and which pods contribute to the usage.
- So while the snapshot is important for license tracking and reporting, the status page helps to get a better understanding how the tracking works. Details like capping are only visible in the status page.

___
<br>
This completes the section about IBM License Service.

You can find more details about the Liberty License tracking here:
https://www.ibm.com/software/passportadvantage/containerlicenses



## Clean up.

To clean up the environment, perform the following steps:

    a. Delete the OCP deployment:

        cd ~/Student/deploy
        oc delete -n apps-pbw -f dev/application-cr.yaml
        oc delete -n apps-pbw -f stage/application-cr.yaml


    b. Stop the `staging`database:

        sudo podman stop plantsdb-db2-staging



# Summary


**Congratulations!**

**You have successfully completed the core learning objectives in the lab**

___

In this lab, you learned how to use the IBM License Service and how to use annotations to track WebSphere Liberty deployments via Operator. You also learned the importance of setting cpu limits, which is not only recommended to optimize the placement but also important for license optimization.

___


# Appendix

## Troubleshooting:

### OpenShift related issues

#### oc login fails
<details>
<summary>Details around how to fix OpenShift login issues</summary>


If `oc login -w` fails with an error like

    error: dial tcp: lookup xxx no such host - verify you have provided the correct host and port and that the server is currently running.

this indicates that the OCP endpoint has not been set in the configuration. Try the following command to fix it:

    echo $OCP_CONSOLE_URL

If the command returns no URL, you need to set the URL via these commands:

    cat /usr/local/share/applications/OpenShiftConsole.desktop | grep http > OCP_URL.txt
    OCP_CONSOLE_URL=$(sed 's/Exec=\/usr\/bin\/xdg-open //g' OCP_URL.txt)
    sudo echo "export OCP_CONSOLE_URL=$OCP_CONSOLE_URL" >> ~/.bashrc
    OCP_BASE_URL="${OCP_CONSOLE_URL:34}"
    sudo echo "export OCP_BASE_URL=$OCP_BASE_URL" >> ~/.bashrc

Now you can log in via the command:

    oc login -w --server=$OCP_CONSOLE_URL:6443
    
</details>

#### WebSphere Liberty Operator not installed
<details>
<summary>Details around how to install the WebSphere Liberty Operator into OpenShift</summary>
The WebSphere Liberty Operator is installed by default.
But if not, here the  steps to install it.

<br>

1. Make sure that the ibm-operator-catalog is installed 

        oc get catalogsource -n openshift-marketplace

    The command output lists the installed operators for CatalogSources. Ensure the ibm-operator-catalog is listed.

    a. If the ibm-operator-catalog is not listed, perform the following steps:


    a. Install the ibm-operator-catalog
    
        cat <<EOF | oc apply -n openshift-marketplace -f -
        apiVersion: operators.coreos.com/v1alpha1
        kind: CatalogSource
        metadata:
            name: ibm-operator-catalog
            namespace: openshift-marketplace
        spec:
            displayName: IBM Operator Catalog
            publisher: IBM
            sourceType: grpc
            image: icr.io/cpopen/ibm-operator-catalog:latest
            updateStrategy:
                registryPoll:
                interval: 45m
        EOF

    b. Check that the pods for CatalogSources are running.


       oc get pods -n openshift-marketplace | grep ibm-operator-catalog

        This might take some time, Wait until the pod is running.


    Hint: You can find more details here:
        https://www.ibm.com/docs/en/was-liberty/base?topic=operator-preparing-installation

2. Install the liberty operator 

    1. Specify the namespace and trigger the installation

            WLO_NAMESPACE=openshift-operators
            cat <<EOF | oc apply -f -
            apiVersion: operators.coreos.com/v1alpha1
            kind: Subscription
            metadata:
                name: ibm-websphere-liberty
                namespace: $WLO_NAMESPACE
            spec:
                installPlanApproval: Automatic
                name: ibm-websphere-liberty
                source: ibm-operator-catalog
                sourceNamespace: openshift-marketplace
            EOF

    2. Check if pod wlo-controller-manager is available

            WLO_NAMESPACE=openshift-operators
            oc get pods -n $WLO_NAMESPACE

    3. Check the status of the WebSphere Liberty operator:

            WLO_NAMESPACE=openshift-operators
            oc get operators -n $WLO_NAMESPACE | grep websphere-liberty

    Hint: You can find more details here:
    https://www.ibm.com/docs/en/was-liberty/base?topic=operator-installing-red-hat-openshift-cli


</details>

