# Ambulance dispatch simulator

Java simulation of ambulance assignment, priority queues and arrival estimates with Maven tests and a Jenkins pipeline.

[DispatchService](src/main/java/com/yourname/ambulance/service/DispatchService.java) ranks available ambulances by the type requested for the emergency, then by distance. Critical cases prefer ICU units, high-priority cases prefer advanced life support and other cases prefer basic units.

If all units are busy, the request waits in a priority queue. The demo places a critical request at kilometre 3 and an ICU unit at kilometre 2. The estimate assumes a constant speed of 40 km/h along a single axis.

## Run from the repository root

Use JDK 17 and Maven 3.9. Check `mvn -version` to confirm Maven is using JDK 17. The first build needs access to Maven Central.

```sh
mvn clean test
java -cp target/classes com.yourname.ambulance.Main
```

## Example output

```text
Emergency E1 assigned to A1, ETA: 1.5 minutes
```

The [test suite](src/test/java) contains 12 tests. Maven writes the results to `target/surefire-reports/`.

## Jenkins

Use a Linux or Windows agent with Git, JDK 17 and Maven 3.9 on PATH. Install the Pipeline, Git and JUnit plugins. The job compiles, runs tests, publishes Surefire results and packages the JAR.

For a Jenkins job, choose **Pipeline script from SCM**, Git, branch `*/main` and script path `Jenkinsfile`. Use the following URL or your fork. If you downloaded a ZIP, use this URL for the job because ZIP downloads omit Git metadata. Jenkins checks out the revision selected by the job.

```text
https://github.com/ABDULKALAMAY/agile-lab-ambulance-dispatch-system.git
```
