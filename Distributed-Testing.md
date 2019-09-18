In 0.9.5 onwards Karate can split a test-suite across multiple nodes that can be running remotely. This means that you can run Web-UI automation in parallel but get a single consolidated report which includes video of each `Scenario`.

> We really need you to try this and help us stabilize this !

Here is how it works.

* a [Docker container](https://hub.docker.com/r/ptrthomas/karate-chrome) based on JDK8 and Maven to which the Karate "fatjar" and also the Chrome browser has been added (non-headless mode).
* a [`JobConfig`](https://github.com/intuit/karate/blob/develop/karate-core/src/main/java/com/intuit/karate/job/JobConfig.java) interface which you need to implement
* you start a test using the [`Runner`](https://github.com/intuit/karate/blob/develop/karate-core/src/main/java/com/intuit/karate/Runner.java) - but instead of calling `parallel(threads)` you call a method `startServerAndWait(config)`, here is an [example](https://github.com/intuit/karate/blob/develop/karate-example/src/test/java/jobtest/web/WebDockerJobRunner.java).
* what this does is start an HTTP job-server that will wait for remote "executors" to connect and ask for "job chunks". The unit of work is a Karate `Scenario`. When all `Scenario`-s are done, the job-server will aggregate the report.
* the design is such that no continuous communication is needed with the remote executors, see life-cycle below
* we provide a convenience implementation called [`MavenJobConfig`](https://github.com/intuit/karate/blob/develop/karate-core/src/main/java/com/intuit/karate/job/MavenJobConfig.java) and [`MavenChromeJobConfig`](https://github.com/intuit/karate/blob/develop/karate-core/src/main/java/com/intuit/karate/job/MavenChromeJobConfig.java) - these will fire `docker` commands to the local shell by default
* but you can override the `JobConfig.startExecutors()` method to do anything you want, for example we can do Kubernetes deployments
  * if you set the `executorCount` in the `MavenJobConfig` to -1, Karate will assume that you are going to provision the JobExecutors and will do nothing. This is typical for CI pipelines, e.g. using Jenkins and Docker
* the responsibilities of the [`JobExecutor`](https://github.com/intuit/karate/blob/develop/karate-core/src/main/java/com/intuit/karate/job/JobExecutor.java) are very simple, the *only* input is the `KARATE_JOBURL`. If you use the Docker container, you pass this as an environment variable. This is the life-cycle
  * connect to the job-server and download a zip, extract it
  * ask job-server for `init` config, e.g. startup and shutdown commands to run
  * while the server does not respond with `stop`
    * ask for `next` job chunk
    * execute commands as instructed by server
    * upload results to server
  * execute shutdown commands (which will stop the Java process and kill the Docker container)

## Example Jenkins pipeline
![](https://pbs.twimg.com/media/EEwpHjSUwAA6VGR?format=jpg&name=large)