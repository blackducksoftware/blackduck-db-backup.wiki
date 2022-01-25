kubectl get deploy -o name -n blackduck | \
    grep -v -E '(postgres|cfssl|logstash|registration|webserver)' | \
    xargs kubectl scale -n blackduck --replicas=0 

kubectl get deploy -o name -n blackduck | \
    grep -v -E '(postgres|cfssl|logstash|registration|webserver)' | \
    xargs kubectl scale -n blackduck --replicas=1
