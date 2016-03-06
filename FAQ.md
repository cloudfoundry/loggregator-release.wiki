# Frequently Asked Questions

## Purpose
To enable operators to quickly diagnose Loggregator related issues. 

This FAQ will try and consolidate some helpful troubleshooting steps to acknowledge some common questions that Loggregator has received.

## Questions
- [Why is the DEA Logging Agent run as root?](#q-why-is-the-dea-logging-agent-run-as-root)
- [Why do I get this _can't forward message: loggregator client pool is empty_ error?](#q-why-do-i-get-this-cant-forward-message-loggregator-client-pool-is-empty-error)

### Q: Why is the DEA Logging Agent run as root?
DEA Logging Agent runs as root because it needs to read the stdout and stderr unix sockets created for the jailed container application by warden.

### Q: Why do I get this _can't forward message: loggregator client pool is empty_ error?

This error message shows up in the [Metron](https://github.com/cloudfoundry/loggregator/tree/develop/src/metron) logs if it doesn't have any registered Dopplers in its client pool.

#### Issue 1 - Can't find ETCD
It could be that Metron or Doppler cannot communicate with its Key-Value store ETCD. 

1. Look for the error message `Failed to connect to etcd` in the logs.
1. Verify you can access ETCD.

  - Verify ETCD urls in the Metron config `/var/vcap/jobs/metron_agent/config/metron_agent.json`.
  - Try pinging ETCD to see if Doppler has advertised itself correctly.

  ```
  # Old Doppler Endpoint
  curl http://<your_etcd_ip>:<port/4001>/v2/keys/healthstatus/doppler?recursive=true

  # New Doppler Endpoint
  curl http://<your_etcd_ip>:<port/4001>/v2/keys/doppler/meta?recursive=true
  ```
  The older endpoint will contain just the Doppler IP. The newer endpoint will contain json that may look like this.

  ```json
  { "version": 1, "endpoints":["udp://<doppler_ip>:<port>", "tls://<doppler_ip:<port>"]}
  ```

#### Issue 2 - Mismatch ETCD keys
If you see values being populated in either of the endpoints then it means your Doppler and Metron can both see ETCD and read/write to it.

- Look at the **ETCD key that Doppler is advertising**. It should have the following structure.

  ```
  # Old
  /healthstatus/doppler/<zone>/<job_name>/<index>

  # New
  /doppler/meta/<zone>/<job_name>/<index>
  ```

  Compare each of these properties to the [config within Metron](https://github.com/cloudfoundry/loggregator/blob/develop/src/metron/config/config.go#L18-L20) - **they should match**.

  We have come across scenarios where Doppler was on a different zone and was advertising `zone1` whereas Metron was configured with property `"Zone": "zone2",`. 

  This makes Metron look for a different key and thus unable to find the Doppler IP and protocol.

#### Issue 3 - ETCD is in a weird state
We came across a situation where ETCD got into a weird state and its process needed to be restarted. 
The tracker story is [here](https://www.pivotaltracker.com/n/projects/1488988/stories/110687048) and should be resolved.

Basically `killall etcd`
