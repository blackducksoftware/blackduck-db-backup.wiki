# Introduction

This document describes a process of restoring database dump for Blackduck system running on Kubernetes platform with database running in a pod.

For external database backup/restore procedures refer to your external database operational procedures.

# Requirements

* Linux system with functioning kubectl connected to the target cluster
* Valid database dump for Blackduck database
* Access to psql utility via Kubernetes management UI or kubectl

# Process

## Scale down pods that will connect to the database

Before manipulating database data all pods that use database connection will have to be shut down.

Use the following command:

```
kubectl get deploy -o name -n blackduck | \
    grep -v -E '(postgres|cfssl|logstash|registration|webserver)' | \
    xargs kubectl scale -n blackduck --replicas=0 
```

## Delete data from the Blackduck database

Blackduck database have to be restored into an empty "st" schema. Any running Blackduck will have that populated, which will interfere with the restore process.

Connect to bds hub database with psql utility and execute:

```
drop schema st cascade;
```

Now we have to re-create schema with proper set of permissions.

Execute the following SQL commands in the bds_hub database:

```
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE SCHEMA IF NOT EXISTS st AUTHORIZATION postgres;
GRANT USAGE ON SCHEMA st TO blackduck_user;
GRANT SELECT, INSERT, UPDATE, TRUNCATE, DELETE, REFERENCES ON ALL TABLES IN SCHEMA st TO blackduck_user;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA st to blackduck_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA st GRANT SELECT, INSERT, UPDATE, TRUNCATE, DELETE, REFERENCES ON TABLES TO blackduck_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA st GRANT ALL PRIVILEGES ON SEQUENCES TO blackduck_user;
REVOKE ALL ON SCHEMA st FROM blackduck_reporter;
ALTER DATABASE bds_hub SET standard_conforming_strings TO OFF;
```

This will re-create an empty "st" schema ready to accept data.

# Restoring database dump

Use restore_dump.sh script to restore data;

```
bash restore_dump.sh <namespace> <database> <dumpfile>
```

Once data is restored, pods that were scaled down could be scaled back to their original replica numbers.

# Restarting remaining pods

Restart remaining pods with the followijng command:

```
kubectl get deploy -o name -n blackduck | \
    grep -v -E '(postgres|cfssl|logstash|registration|webserver)' | \
    xargs kubectl scale -n blackduck --replicas=1
```

