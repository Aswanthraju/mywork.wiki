# Dragonscaler For Packagers

Dragonscaler scale's up when current healthy instances are less than required, scale's down when current healthy instances are more than maximum allowed healthy instances.

1. Scale up process
```
        1. creates new instance
        2. adds it to target pool
```

2. Scale down process 
```
             * Chooses instance having less cpu resources
             * Makes a request to wowza to make this instance unhealthy and sets as ineligible.                                   
                                OR
             * When an instance is unavailable and has 0 streams, it gets removed from instance group and target            
              pools and then gets deleted.
```
3. Load distribution

   * We have four pools of instances and They are all managed independently by Dragonscaler
```
       1.Main pools are divided into primary and backup
       2.zixi pools are divided into primary and backup
```

   * For each pool, there are there load balancers to manage traffic
```
	1.Internal LB (instance group) gets traffic from GCE
	2.External LB (target pool) gets traffic from AWS
	3.Monitoring LB (target pool) is only used to keep track of health/unhealthy instances, doesn't receive any traffic.
```

**The current scaling values are as follows**
```
	1. Main pools: min 10 healthy instances, max 20.
	2. Zixi pools: min 2 healthy, max 3 // They don't get much traffic, one would be more than enough, another one is for redundancy.
```

NOTE:The monitoring LB uses a different health check. It starts alerting earlier than the normal one in order to be able to start adding capacity before it's too late.
For example, `if an instance has 180 streams it will report healthy and still get new streams, but it would report overcapacity to the monitoring LB`


