Chaos Testing
=============

Loggregator is working on an [epic](https://www.pivotaltracker.com/epic/show/3009665) to improve stability. To do so, Netflix's [Simian Army](https://github.com/Netflix/SimianArmy) was proposed to run against the Loggregator staging environment (which runs alongside PWS). This implies the Simian Army would need to be handed keys to PWS, which is frightening.

Instead, we will use the [Tarsii Army](https://github.com/apoydence/tarsii-army) which uses the scripts from the Simian Army but places them in bosh jobs.

##[Afrotarsius](https://github.com/apoydence/tarsii-army#afrotarsius-network-latency) - Network Latency

The [script](https://github.com/apoydence/tarsii-army/blob/1481b3c47a0ea9a7626c7ab486762b8f0fc6b81a/jobs/afrotarsius/templates/network_latency.sh.erb) used to add network latency is as follows:
```
tc qdisc add dev eth0 root latency delay 1000ms 500ms
```

###Results

|             Component              | Result |
|------------------------------------|--------|
| doppler_z1/0                       | N/A    |
| doppler_z1/1                       | N/A    |
| doppler_z1/2                       | N/A    |
| doppler_z1/3                       | N/A    |
| doppler_z1/4                       | N/A    |
| doppler_z2/0                       | N/A    |
| doppler_z2/1                       | N/A    |
| doppler_z2/2                       | N/A    |
| doppler_z2/3                       | N/A    |
| doppler_z2/4                       | N/A    |
| loggregator_trafficcontroller_z1/0 | N/A    |
| loggregator_trafficcontroller_z2/0 | N/A    |
| ouroboros_z1/0                     | N/A    |
| ouroboros_z1/1                     | N/A    |
| ouroboros_z1/2                     | N/A    |
| ouroboros_z1/3                     | N/A    |
| ouroboros_z1/4                     | N/A    |
| ouroboros_z1/5                     | N/A    |
| ouroboros_z1/6                     | N/A    |
| ouroboros_z1/7                     | N/A    |
| ouroboros_z1/8                     | N/A    |
| ouroboros_z2/0                     | N/A    |
| ouroboros_z2/1                     | N/A    |
| ouroboros_z2/2                     | N/A    |
| ouroboros_z2/3                     | N/A    |
| ouroboros_z2/4                     | N/A    |
| ouroboros_z2/5                     | N/A    |
| ouroboros_z2/6                     | N/A    |
| ouroboros_z2/7                     | N/A    |
| ouroboros_z2/8                     | N/A    |
| volley_z1/0                        | N/A    |
| volley_z1/1                        | N/A    |
| volley_z1/2                        | N/A    |
| volley_z1/3                        | N/A    |
| volley_z2/0                        | N/A    |
| volley_z2/1                        | N/A    |
| volley_z2/2                        | N/A    |
| volley_z2/                         | N/A    |