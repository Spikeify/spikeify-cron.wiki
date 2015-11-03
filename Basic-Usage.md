
# Using task queue service 

## Setup

Include the `spikeify-cron.jar` lib in your project or add a maven dependency:

```xml
<dependency>
    <groupId>com.spikeify</groupId>
    <artifactId>cron</artifactId>
    <version>0.0.1</version>
</dependency>
```

## Create cron job services

### Cron manager
Cron manager manages cron jobs and how they are stored into database.

### Cron executor
Executes cron jobs (makes a GET HTTP call to the desired URL)

### Cron service
Wraps the manager and executor together for easy use.

```java
CronManager manager = new CronManagerImpl(spikeify);
CronExecutor executor = new CronExecutorImpl();
CronService service = new CronServiceImpl(manager, executor);
```

#### Create a new cron job
```java
CronService service = new CronServiceImpl(manager, executor);
// create new job
CronJob job = service.create("my job");

// set schedule and URL to run every 5 hours
CronJob job = service.update(job, new ScheduleUpdater("/some/url", 5, RunEvery.hour));

...
// create loop and trigger every minute or so
// will run all cron jobs with root url http://localhost, the newly cron job will trigger a GET HTTP request to: 'http://localhost/some/url'
service.run("http://localhost");
```