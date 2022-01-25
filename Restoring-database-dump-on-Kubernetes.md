# Introduction

This document describes a process of restoring database dump for Blackduck system running on Kubernetes platform with database running in a pod.

For external database backup/restore procedures refer to your external database operational procedures.


kubectl get deploy -o name -n blackduck | \
    grep -v -E '(postgres|cfssl|logstash|registration|webserver)' | \
    xargs kubectl scale -n blackduck --replicas=0 

kubectl get deploy -o name -n blackduck | \
    grep -v -E '(postgres|cfssl|logstash|registration|webserver)' | \
    xargs kubectl scale -n blackduck --replicas=1
