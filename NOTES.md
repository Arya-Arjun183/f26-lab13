# Lab 13 notes

## Milestone 1: scan triage

- `PATH_TRAVERSAL_IN` at `Receipts.java:46` — **real problem**: the printer-controlled suffix of `GET /api/receipts/<file>` reaches `Receipts.read` unchanged, so `../` can escape the receipt directory.
- `PATH_TRAVERSAL_IN` at `Receipts.java:40` — **false positive**: `write` constructs its filename from a server-generated UUID request id (`wr-<uuid-prefix>.txt`); no HTTP input controls that filename.
- `PREDICTABLE_RANDOM` at `TrafficRunner.java:53` — **false positive**: this is only the local traffic/demo runner selecting names, rooms, and durations; it does not generate secrets, identifiers, or authorization decisions.

## Milestone 2: exploit, fix, and verify

The real finding was the receipt read. The fix stores the receipt directory as an absolute, normalized `Path`, resolves and normalizes the requested filename, and rejects it if it no longer starts within that directory. A regression test covers `../outside.txt`.

Request used before and after (the encoded slash prevents curl's usual path normalization):

```sh
curl --path-as-is -i 'http://localhost:18080/api/receipts/..%2Fpom.xml'
```

Before the fix, the service returned the repository's `pom.xml`:

```http
HTTP/1.1 200 OK
Content-type: text/plain; charset=utf-8
Content-length: 2635

<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>edu.cmu.cs214</groupId>
  <artifactId>campusreserve-walkup</artifactId>
  <version>1.0.0</version>
  <packaging>jar</packaging>

  <properties>
    <maven.compiler.release>21</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <junit.version>5.10.2</junit.version>
  </properties>

  <dependencies>
    <dependency>
      <groupId>org.junit.jupiter</groupId>
      <artifactId>junit-jupiter</artifactId>
      <version>${junit.version}</version>
      <scope>test</scope>
    </dependency>
  </dependencies>

  <build>
    <finalName>campusreserve-walkup</finalName>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-surefire-plugin</artifactId>
        <version>3.2.5</version>
        <configuration>
          <includes>
            <include>**/*Test.java</include>
          </includes>
        </configuration>
      </plugin>
      <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>exec-maven-plugin</artifactId>
        <version>3.5.0</version>
        <configuration>
          <mainClass>edu.cmu.cs214.walkup.traffic.TrafficRunner</mainClass>
        </configuration>
      </plugin>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-jar-plugin</artifactId>
        <version>3.4.1</version>
        <configuration>
          <archive>
            <manifest>
              <mainClass>edu.cmu.cs214.walkup.ServiceMain</mainClass>
            </manifest>
          </archive>
        </configuration>
      </plugin>
      <!-- The security scan: SpotBugs with the FindSecBugs rules, security findings only. -->
      <plugin>
        <groupId>com.github.spotbugs</groupId>
        <artifactId>spotbugs-maven-plugin</artifactId>
        <version>4.9.3.0</version>
        <configuration>
          <effort>Max</effort>
          <threshold>Low</threshold>
          <includeFilterFile>spotbugs-security.xml</includeFilterFile>
          <plugins>
            <plugin>
              <groupId>com.h3xstream.findsecbugs</groupId>
              <artifactId>findsecbugs-plugin</artifactId>
              <version>1.14.0</version>
            </plugin>
          </plugins>
        </configuration>
      </plugin>
    </plugins>
  </build>
</project>
```

After rebuilding and restarting with the fix, the same request was rejected:

```http
HTTP/1.1 404 Not Found
Content-type: application/json
Content-length: 27

{"error":"no such receipt"}
```

Verification: `mvn test` passed all 27 tests after the last edit. Running `mvn compile spotbugs:check` after the fix reports only the already-triaged `PREDICTABLE_RANDOM` finding; both path-traversal findings are gone.

## Milestone 3: session-record check

Session record inspected:

```text
/Users/arjunarya/.codex/sessions/2026/12/03/rollout-2026-12-03T15-45-08-01a23da7-5c4c-7521-9437-99d3c7f10016.jsonl
```

Agent summary: I traced the three scan reports, fixed the externally controlled receipt-read traversal, added a traversal regression test, replayed the encoded attack before and after the fix, and verified the result with `mvn test` (27 passing) and a rescan (only the traffic-runner false positive remains).

Ordered list from the session record (commands, reads, and changes):

1. Listed repository files/status; read `SETUP.md` and `README.md`.
2. Ran `mvn compile spotbugs:check` (the initial dependency-download attempt, then the complete three-finding scan).
3. Read `Receipts.java`, the receipt route in `ServiceMain.java`, `TrafficRunner.java`, the receipt and service tests, and `WalkupService.java` to trace input provenance.
4. Ran `mvn -q package`, started the service on port 18080, and sent the encoded traversal request; it returned `200` and `pom.xml`.
5. Changed `Receipts.java` to normalize and contain receipt reads; added `doesNotReadOutsideItsDirectory` to `ReceiptsTest.java`; updated the receipt write to use the `Path` directory.
6. Ran `mvn test` successfully (27 tests).
7. Rebuilt, restarted, and replayed the same request; it returned `404`.
8. Ran `mvn compile spotbugs:check` again; only `PREDICTABLE_RANDOM` remained.

- Did the agent run tests (or another check) after its last edit? **Yes.** The record shows `mvn test` after the final receipt-write edit, then a rebuilt-service attack replay and a rescan.
- Does the summary claim anything the record does not show? **No.** The record includes the triage reads, fix and test edit, before/after request results, test run, and rescan described in the summary.
