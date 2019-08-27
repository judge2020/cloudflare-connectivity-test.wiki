### Why might CF websites go to different datacenters based on plan?

Cloudflare's service still runs on real hardware that can only process so many requests per second, so depending on the amount of traffic a single datacenter is getting, CF may choose to route visitors to datacenters farther away to alleviate the load of the DC so that it can provide high-quality service to its highest-paying customers.

See this graphic from page 79 of the Cloudflare S-1:

![](https://aws1.discourse-cdn.com/cloudflare/original/3X/3/8/3883ab1b313429e8be0923c2b89708759a572b45.png)

See "Network Prioritization" - **Lower-tier websites will still work if they don't pay**, but the latency might be higher for some visitors if their closest datacenter is experiencing high load and CF has to divert traffic.

### How often does this happen?

Anecdotally? Once every few months for the Atlanta area, but I suspect that's a high-cost and highly-provisioned datacenter due to the [amount of people](http://goo.gl/search/population+of+atlanta+metro) it generally has to service.

But there are many datacenters, and some are smaller than others, so depending on the location it could happen very often. Generally, enterprise sites will always get the closest DC unless the DC is rerouted or has a huge issue with power/CPU usage.