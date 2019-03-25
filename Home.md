# Welcome to the blackduck-db-backup wiki!

Database backup is provided for a single node docker install.
Multi-node docker, kubernetes, open shift support is added here

# Kubernetes

This procedure is applicabel for Blackduck server utilizing internal (i.e. container) postgres database.

Use kubernetes/even_better_postgresql_dump_backup.sh

## Requirements

* A host that can execute **kubectl** pointing to the cluster that Blackduck is running on.
* Storage location sufficiently large to hold database dumps and accessible from aforementioned host

'''
`usage: kubernetes/even_better_postgresql_dump_backup.sh namespace targetDir dbname [prefix] [retainqty]`
'''

## Parameters

namespace - namespace that Blackduck deployed into.

targetDir - location to store database dumps in

dbname    - name of the database to back up. all for all three databases to be backed up

prefix    - prefix to use in the file name, i.e. daily, weekly, etc.

retinqty  - number of files to retain for each prefix in use


## Operation

the script will generate database dumps and name them as
'''
${prefix}_${dbname}_${timestamp}.dump
'''

After successful completion of the dump it will count number of dump files with the same pattern and keep it at $retainqty 

