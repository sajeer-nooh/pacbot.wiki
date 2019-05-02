## How to upgrade RDS and Elasticsearch instances?

### Upgrade RDS instance
PacBot default instance type for RDS-MySQL is **db.t2.medium**, but there is a provision to upgrade it if you need higher instance type.
To upgrade RDS follow the below steps
 1. Go to local.py file
 2. Set **RDS_INSTANCE_TYPE** to a type you require.
```
RDS_INSTANCE_TYPE = "db.t2.large"
```
 3. Run the command, **sudo python3 manager.py upgrade** to upgrade the server instance type


***

### Upgrade Elasticsearch instance
PacBot default instance type for Elasticsearch cluster is **m4.large.elasticsearch**, but there is a provision to upgrade it if you need higher instance type.
To upgrade Elasticsearch follow the below steps
 1. Go to local.py file
 2. Set **ES_INSTANCE_TYPE** to an instance type you require.
```
ES_INSTANCE_TYPE = "m4.xlarge.elasticsearch"
```
 3. Run the command, **sudo python3 manager.py upgrade** to upgrade the server instance type

