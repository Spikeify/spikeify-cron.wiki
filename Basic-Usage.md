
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

## Create cron job service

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