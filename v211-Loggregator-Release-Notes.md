### Loggregator
* If no Dopplers available in an AZ, Metron will now fail over across AZs.  [details] (https://www.pivotaltracker.com/story/show/86649938)

* StatsD support broken out of Metron and into a separate process.  New class of items for adding data into metron/loggregator now known as an “injectors."  Further info to follow on cf-dev.
    * [details](https://www.pivotaltracker.com/story/show/95065248).
    * [repo](https://github.com/cloudfoundry/statsd-injector).

* All loggregator metrics now using a Metron /varz shim instead of writing to a local /varz.
    * Most loggregator metrics will have a different prefix as a result.
    * All former metrics and new ones are documented - in [wiki](https://github.com/cloudfoundry/loggregator/wiki/Loggregator--varz-metrics-page) (scroll right) and in a public [google doc](https://docs.google.com/spreadsheets/d/176yIaJChXEmvm-CjybmwopdRGQfDGrSzo3J_Mx8mMnk/edit?usp=sharing).
    * Story [details](https://www.pivotaltracker.com/story/show/95539818).
    * Other CF Components to follow; docs to be formalized with documentation team.

* NOAA client library fixed Close() issue, independent of CF release.  Change is backward-incompatible.
    * [details](https://www.pivotaltracker.com/story/show/94103174) | [cf-dev announcement](http://lists.cloudfoundry.org/pipermail/cf-dev/2015-June/000316.html) | [github diff](https://github.com/cloudfoundry/noaa/commit/0de0770ca632948b6ae49ab28c1c04e260d31bbb)

* Removed Dropsonde protocol dependence on gogoproto for non-go builds. [details](https://www.pivotaltracker.com/story/show/94688854)

* Increase doppler marshal/unmarshal efficiency to compensate for message size changes. [details]
(https://www.pivotaltracker.com/story/show/93439456)

* [Bug Fix] Syslog drain binder is no longer leaking connections to cloud_controller. [details] (https://www.pivotaltracker.com/story/show/93932106)

* [Bug Fix] LoggregatorClientPool no longer leaking clients to non-existant dopplers. [details]
(https://www.pivotaltracker.com/story/show/95008094)
