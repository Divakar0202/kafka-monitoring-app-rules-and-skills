# Kafka Monitoring App — Development Skills

> Recipes for the Kafka consumer lag monitoring application.
> This is a small standalone Spring Boot app — most tasks involve configuration or UI changes.

---

## Skill 1: Add Consumer Groups to Monitor

**When to use:** New Kafka consumers (OpsView, Analytics, etc.) need lag monitoring.

**Steps:**
1. Edit `application.properties` (dev) or `override_app.properties` (deployment)
2. Add group names to `consumer.group.names` (comma-separated):
   ```properties
   consumer.group.names=n4_snapshot_consumer,bimonitor_consumer,bi_consumer_agg_consumer
   ```
3. Ensure `kafka.servers` points to the correct broker
4. Restart the application

---

## Skill 2: Change Kafka Broker Configuration

**When to use:** Pointing to a different Kafka cluster.

**Steps:**
1. Update `kafka.servers` in `override_app.properties`:
   ```properties
   kafka.servers=<broker-host>:9092
   ```
2. Update `kafka.broker.id` if the broker node ID differs:
   ```properties
   kafka.broker.id=<broker-id>
   ```
3. Restart the application

---

## Skill 3: Add a New REST Endpoint

**When to use:** New monitoring data needs to be exposed via API.

**Steps:**
1. Add method to `IConsumerMonitoringService` interface
2. Implement in `ConsumerMonitoringService`
3. Add `@GetMapping` or `@PostMapping` to `ConsumerMonitoringController`
4. Create VO class in `vo/` package if new response type is needed

**Template — Controller method:**
```java
@GetMapping("/monitor/<endpoint>")
public ResponseEntity<List<<VO>>> get<Name>() {
    return new ResponseEntity<>(consumerMonitoringService.get<Name>(), HttpStatus.OK);
}
```

---

## Skill 4: Add a New Static UI Page

**When to use:** New monitoring dashboard view is needed.

**Steps:**
1. Create HTML file in `src/main/resources/static/`
2. Include jQuery and Bootstrap 3 CDN links (match existing pages)
3. Use `$.ajax` to call `/monitor/<endpoint>`
4. Use `tableCreator.js` pattern for rendering tables

**Template:**
```html
<!DOCTYPE html>
<html>
<head>
    <title><Page Title></title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>
</head>
<body>
<div class="container">
    <h2><Page Title></h2>
    <div id="content"></div>
</div>
<script>
$(document).ready(function() {
    $.ajax({
        url: "/monitor/<endpoint>",
        success: function(data) {
            // render data
        }
    });
});
</script>
</body>
</html>
```

---

## Skill 5: Modify Polling Interval

**When to use:** Lag data needs faster or slower refresh.

**Steps:**
1. Edit `ConsumerMonitoringService.java`
2. Change `@Scheduled(fixedRate = 60000)` to desired interval in milliseconds
3. Adjust speed calculations in `getConsumerDescription()` if interval changes significantly

---

## Skill 6: Build and Deploy Docker Image

**When to use:** Releasing a new version.

**Steps:**
1. Update `externalVersion` in `gradle.properties` (use `v` prefix: `v1.5`)
2. Update `IMAGE_TAG` in `.env`
3. Build: `docker build -t navisllc/kafka-monitoring-app:<version> .`
4. Push: `docker push navisllc/kafka-monitoring-app:<version>`
5. Deploy: `docker compose up -d`
6. Browse: `http://<host>:8080` (host port from `.env`)

---

## Skill 7: Diagnose Consumer Lag Issues

**When to use:** UI shows unexpected lag or INACTIVE consumers.

**Diagnostic steps:**
1. Check `/monitor` API response for per-partition data
2. Look for `GroupNotFoundException` in logs — means consumer group doesn't exist
3. Check `/monitor/kafka/config` for broker health
4. Verify `consumer.group.names` matches actual Kafka consumer group IDs
5. Verify `kafka.servers` is reachable from the monitoring app

**Common patterns:**
- **Producer INACTIVE + Lag = 0:** Snapshot complete, no new data
- **Consumer INACTIVE + Lag > 0:** Consumer is down or stuck
- **Both ACTIVE + Lag growing:** Consumer can't keep up (add partitions/threads)

---

## Skill 8: Add a New VO/DTO

**When to use:** Monitoring service needs to return new data shapes.

**Steps:**
1. Create class in `vo/` package
2. Annotate with `@Data`, `@NoArgsConstructor`, `@AllArgsConstructor`
3. Use in service and controller

**Template:**
```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class <Name> {
    private String <field>;
    private long <metricField>;
}
```

---

## Skill 9: Fix the `applyFilter` Bug in UI

**Known bug:** In `tableCreator.js`, the `applyFilter` function uses `i` in the loop condition instead of `j`:
```javascript
// Bug: for (var j = 0; i < globalData.length; j++)
// Fix: for (var j = 0; j < globalData.length; j++)
```

**Steps:**
1. Edit `src/main/resources/static/tableCreator.js`
2. Find the `applyFilter` function
3. Change loop condition from `i <` to `j <`
4. Test in browser

---

## Quick Reference — Runtime Configuration

| Environment | Config File | Consumer Groups |
|------------|-------------|-----------------|
| Development | `application.properties` | `bimonitor_*_consumer4` |
| Distribution | `override_app.properties` (Gradle-generated) | `n4_snapshot_consumer13, bimonitor_consumer13, bi_consumer_agg_consumer13` |
| Docker | `config/override_app.properties` (mounted) | Set per deployment |
