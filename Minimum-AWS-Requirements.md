EC2
---
* AMI: Ubuntu 14.04 64-bit server
* Type: t2.medium (2 vCPUs, 4GB Memory)

RDS
---
* Database Engine: PostgreSQL (9.3+)
* Class: db.t2.medium
* Storage: 50GB

ElasticCache
------------
* Cache Cluster Engine: Redis
* Engine Version: 2.8.6
* Node Type: cache.m3.medium

S3
--
* No specific requirements, just a bucket dedicated to the application

SES
---
* Verified email senders (or domains) must be configured.