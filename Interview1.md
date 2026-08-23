1. What is spring boot actuator?

   Spring Boot Actuator is a built‑in monitoring and management toolkit for Spring Boot applications. Think of it as a diagnostic dashboard that exposes runtime metrics and health information via endpoints.

Health checks: /actuator/health shows if your app and dependencies (DB, cache, messaging) are up.

Metrics: /actuator/metrics gives latency, request counts, JVM memory, GC activity, thread pool usage.

add below dependency in pom file.
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

configure below in application.properties file.
management.endpoints.web.exposure.include=health,info,metrics,env,threaddump,httptrace
management.endpoint.health.show-details=always


2. API latency suddenly increases after deployment. What do you check first?

	1. System Health - CPU & MEMORY USAGE - is the new deployment consuming more resources than expected.
	                   DATABASE LOAD      - connection pool saturation or slow queries often shows up as latency.
			   NETWORK LATENCY    - check if external service calls are slower(DNS, FIREWALLS, PROXIES).
                           DISK I/O           - check if logs and caches are writing heavily.

        2. Deployment Difference - Did prod configs like timeout, threadpools, DBurls are different from staging.
				 - Autoscaling threshold may not be tuned. which is causing bottle neck during loads.
                                 - Any dependency version changes which may affect performance.

        3.JVM/Application layer - look for any blocked or waiting threads.
                                - Excessive garbage collection can increase latency.
                                - check actuator metrics for any request latency or thread pool saturation.

       4. code level check      - look for any added logic that was not load tested.
                                - Debug level logging in production can slow the response time.
 