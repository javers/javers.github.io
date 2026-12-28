---
layout: page
title: Release notes
category: Documentation
submenu: release-notes
---


### 8.0.0
not released yet
* [1526](https://github.com/javers/javers/pull/1526)
  **Display names of Entities**<br/>
  New `@DisplayName` annotation marks properties which make up a human-readable name of an Entity.
  When no property is annotated, JaVers guesses them (`firstName` + `lastName`, `name`, `title`, ...).
  Can be set explicitly with `EntityDefinitionBuilder.withDisplayNamePropertyNames()`.
  `CdoSnapshot.getDisplayName()` returns the display name as it was at the snapshot's version,
  with fallback to the type name and the Id, e.g. `Employee 1`.
* [1527](https://github.com/javers/javers/pull/1527)
  **Snapshot version on each Change**<br/>
  New `Change.getSnapshotVersionAfterChange()` returns the version of the affected object's snapshot
  from the change's commit, the state after the change. Filled for changes from `javers.findChanges()`
  and from `javers.commit()`, empty for `javers.compare()`.
  A Value Object change gets the Value Object's own version, `ObjectRemoved` gets the terminal snapshot's version.
* [1543](https://github.com/javers/javers/pull/1543)
  **Are there more Changes to load?**<br/>
  New `Changes.getNextSnapshot()` tells if `javers.findChanges()` cut off some Changes
  because of the query's `limit()`. When it's empty, there are no more Changes matching the query.
  It doesn't cost an extra query to the database.
* [1540](https://github.com/javers/javers/pull/1540)
  **Faster queries on a big history, in SQL and MongoDB**<br/>
  In SQL, `byClass(...).withChildValueObjects()` queries are faster, without any schema change.
  In MongoDB, snapshots are now sorted by commit date, using a new index.
* [1543](https://github.com/javers/javers/pull/1543)
  Fixed `limit()` and `skip()` in SQL queries for a single object, when its row in the `jv_global_id` table is duplicated.
  Previously, `limit(1)` could return two snapshots.
* [1545](https://github.com/javers/javers/pull/1545)
  **`findChanges()` returns only Changes matching the query**<br/>
  Fixed two cases when `javers.findChanges()` returned Changes that the query didn't ask for:
  * `byInstanceId(...).withChildValueObjects()`, when only Value Objects matched the query,
    also returned the latest Changes of their owner Entity, ignoring the query's filters, `skip()` and `limit()`.
    For example, with `byAuthor("ann")`, you could get a Change made by another author.
  * `anyDomainObject().withChangedProperty("salary")` also returned Changes of other properties, `NewObject` and `ObjectRemoved`.
    Now it works like queries by id and by class. `byValueObject(...)` also returned Changes of other properties.

**Before you upgrade**

* **MongoDB, new index.** JaVers creates it on the first application start.
  It took 9 to 16 seconds for 3 million snapshots in our tests.
  If you have turned off schema management in JaVers, or your application is killed because of a startup timeout,
  create the index manually:

```
db.jv_snapshots.createIndex({ "commitMetadata.commitDateInstant": -1, "_id": -1 })
```

* **MongoDB, order of results.** If you use sequential commit ids (the default),
  the order can change when commit dates and commit ids disagree,
  for example when several servers have different clocks.
* **Constructors.** `NewObject`, `ObjectRemoved` and `PropertyChangeMetadata` constructors
  now take `SnapshotSource` instead of `CommitMetadata`.
  In `NewObject` and `ObjectRemoved`, pass the object and `SnapshotSource` directly, or `null`, instead of an `Optional`.
  It matters only if you create these objects
  or extend `Change` directly. Custom comparators which create `PropertyChange`s
  from the given `PropertyChangeMetadata` are not affected.
* **JSON.** A `Change` serialized to JSON has a new field, `snapshotVersionAfterChange`.
  It matters only if you compare this JSON or parse it strictly.
* **Java serialization.** JaVers objects, like `Changes`, serialized with Java serialization in an older version, for example in a cache,
  can't be read in 8.0.0. Clear such a cache when you upgrade. Data in JaversRepository is not affected.

### 7.15.0
released on 2026-12-28
* [1475](https://github.com/javers/javers/issues/1475)
    New property for the SQL type of the `state` column in the snapshot table.
    On MySQL, this column is created as `TEXT`, which is limited to 64 KB.
    Now, you can use `LONGTEXT` to save bigger snapshots. The default type is not changed.
    See [Snapshot state column type](/documentation/repository-configuration/#snapshot-state-column-type),
    also for how to alter an existing table.
    Contributed by [rcolman6](https://github.com/rcolman6).

```yaml
javers:
  sqlSnapshotStateColumnType: LONGTEXT
```

### 7.14.2
released on 2026-12-25
* [934](https://github.com/javers/javers/issues/934) (duplicate: [1174](https://github.com/javers/javers/issues/1174))
    Fixed the "Relation already exists" error on the second application start,
    when `sqlSchema` is not set and JaVers tables are in the current schema of the database connection,
    other than the default one. For example, on PostgreSQL with `currentSchema` in the JDBC URL,
    or on Oracle with a user other than `SYSTEM`.
* [1202](https://github.com/javers/javers/issues/1202)
    Fixed `InaccessibleObjectException` thrown on Java 16+ when committing an object with a `ZoneId` property.
    `ZoneId` is now saved in JSON as a plain string, for example `"Europe/Paris"`.
    If your database has `ZoneId` values saved in the old form, `{"id":"Europe/Paris"}`,
    the first commit after the upgrade shows one extra change on that property.
    Contributed by [Beehtrix](https://github.com/Beehtrix).

### 7.14.1
released on 2026-12-24
* [1528](https://github.com/javers/javers/pull/1528)
    `commit()` now uses the registered custom comparators to decide whether to save a new snapshot,
    the same way as the diff does. Previously, it used `equals()`, so a change could be missing from the history,
    or a snapshot could be saved without any change.
    Values inside collections are still compared with `equals()`.
* [735](https://github.com/javers/javers/issues/735)
    Fixed a `java.util.Date` property marked as changed in a snapshot
    when the same `java.sql.Timestamp` value was committed again.
    Contributed by [Claniel](https://github.com/Claniel).

### <font color="red">7.14.0</font>
released on 2026-12-14
* [1524](https://github.com/javers/javers/pull/1524)
  **Aligned all dependency versions with Spring Boot 4.1.1**<br/>

```groovy
springVersion           =7.0.9
springBootVersion       =4.1.1
springDataCommonsVersion=4.1.1
springDataMongoVersion  =5.1.1
springSecurityVersion   =7.1.1
mongoDbDriverVersion    =5.8.1
hibernateVersion        =7.4.5.Final
guavaVersion            =33.5.0-jre
gsonVersion             =2.13.2
classgraphVersion       =4.8.201
aspectjweaverVersion    =1.9.25.1
```

* [1523](https://github.com/javers/javers/pull/1523)
  Dependency versions are now managed by the Spring Boot BOM.

### 7.13.3
released on 2026-12-13
* [1520](https://github.com/javers/javers/issues/1520)
    Updated ClassGraph to 4.8.201. `JaversBuilder.withPackagesToScan()` now uses
    `acceptPackages()` instead of the deprecated `whitelistPackages()` and closes the ClassGraph `ScanResult`.
    Contributed by [RainerGanss](https://github.com/RainerGanss).

### 7.13.2
released on 2026-12-08
* [1519](https://github.com/javers/javers/pull/1519)
    Security fix [GHSA-pqg6-rwfq-j83p](https://github.com/javers/javers/security/advisories/GHSA-pqg6-rwfq-j83p):
    `withCommitIds()` / `withCommitId()` dropped the query scope (instance, class) in `MongoRepository`.
    Reported, with a suggested fix, by [waydeshi](https://github.com/waydeshi).
* [1519](https://github.com/javers/javers/pull/1519)
    Security fix [GHSA-j997-pc49-3rr8](https://github.com/javers/javers/security/advisories/GHSA-j997-pc49-3rr8):
    unfiltered Java deserialization of the head id in `JaversRedisRepository`.
    The fix is in the source and will ship with the next release of `javers-persistence-redis`
    (the last published version, 7.8.0, is affected).
    Reported by [waydeshi](https://github.com/waydeshi).

### 7.13.1
released on 2026-12-05
* [1517](https://github.com/javers/javers/pull/1517)
    Security fix [GHSA-w3gf-93p4-vvhx](https://github.com/javers/javers/security/advisories/GHSA-w3gf-93p4-vvhx):
    SQL injection in `withChangedProperty()` / `withChangedPropertyIn()` in `JaversSqlRepository`.
    Reported, with a suggested fix, by [waydeshi](https://github.com/waydeshi).
* [1518](https://github.com/javers/javers/pull/1518)
    Security fix [GHSA-vh8f-h95w-xqr6](https://github.com/javers/javers/security/advisories/GHSA-vh8f-h95w-xqr6):
    regex injection in `byAuthorLikeIgnoreCase()` / `withCommitPropertyLike()` in `MongoRepository`.
    Reported, with a suggested fix, by [waydeshi](https://github.com/waydeshi).

### 7.13.0
released on 2026-11-22
* [1505](https://github.com/javers/javers/issues/1505)
    New `Javers.commitAggregateDelete()` and `commitAggregateDeleteById()`.
    They mark as deleted a given Entity together with all its child Value Objects,
    including nested Value Objects and those held in Lists, Sets, Maps, arrays and Optionals.
    Referenced Entities are not marked as deleted.
    Opt-in: the auto-audit aspects still use `commitShallowDelete()`.
* [1515](https://github.com/javers/javers/pull/1515)
    Fixed `commitShallowDelete()` of an already deleted object, it doesn't persist another terminal snapshot.
* [1515](https://github.com/javers/javers/pull/1515)
    Fixed `withChildValueObjects()` queries in `MongoRepository`,
    they returned also Value Objects of other Entities with the same id.

### 7.12.0
released on 2026-11-20
* [1504](https://github.com/javers/javers/issues/1504)
    Improved MongoDB transactions support:
    * Reads join the application's transaction and see its uncommitted writes.
    * The latest-snapshot cache is transaction-safe: uncommitted snapshots never reach the shared cache.
    * New: `TransactionalMongoRepositoryBuilder`, `MongoSessionProvider`.
    * Deprecated: `TransactionalMongoJaversBuilder`, `MongoRepository.persist(Commit, ClientSession)`.
* [1503](https://github.com/javers/javers/issues/1503)
    Added `Changes.prettyPrint(Order)` to print changes in chronological order (`ASC_BY_DATE`).
    The existing `prettyPrint()` works as before (`DESC_BY_DATE`, newest first).

### 7.11.10
released on 2026-11-08
* [1509](https://github.com/javers/javers/issues/1509)
    Fixed ClassCastException in SnapshotFactory.toOrderedSet since 7.11.5  
    when a Set/List-as-Set holds non-Comparable values

### 7.11.9
released on  2026-10-12

* [1500](https://github.com/javers/javers/issues/1500)
  Fixed JSON serialization of `java.sql.Timestamp`.
  Nanoseconds were truncated to milliseconds, so a write/read round trip changed the value.

### 7.11.8
released on 2026-08-17

* [1076](https://github.com/javers/javers/issues/1076)
Fixed `ClassCastException` when a `CustomPropertyComparator` handles a property present on only one side of a polymorphic compare.

### 7.11.7
released on 2026-07-25

* [1488](https://github.com/javers/javers/issues/1488) Added `printProBanner` switch to disable the startup JaVers pro banner.

  Usage:

```
    Javers javers = JaversBuilder.javers()
            .withPrintProBanner(false)
            .build()
```

In Spring Boot, the same option is available via `application.yml`:

```
    javers:
      printProBanner: false
```

### 7.11.6
released on 2026-07-11
* [1494](https://github.com/javers/javers/pull/1494)
  Fixed `ClassCastException` in `SnapshotObjectHasher` when hashing a `List` property
  mapped with `ListCompareAlgorithm.AS_SET` (regression introduced in 7.11.5).

### 7.11.5
released on 2026-07-05
* [1484](https://github.com/javers/javers/issues/1484)
  Fix SnapshotObjectHasher to produce deterministic hashes for Value Objects containing Sets.

### 7.11.4
released on 2026-06-14
* [1485](https://github.com/javers/javers/issues/1485)
  Fixed Gradle capability conflict with Spring Boot 4.1+ by switching
  `javers-spring-jpa` Hibernate dependency from the old relocated coordinates
  (`org.hibernate:hibernate-core`) to the canonical ones (`org.hibernate.orm:hibernate-core`).

### 7.11.2
released on 2026-06-10
* [1481](https://github.com/javers/javers/issues/1481)
  Fixed initialization order in `JaversBuilder` — built-in ValueTypes
  (like `UUID`, `LocalDateTime`) are now registered before class scanning begins.
  Previously, scanning could infer these types as ValueObjects and attempt
  deep introspection of JDK internals, causing `InaccessibleObjectException` on Java 16+.

### 7.11.1
released on 2026-05-22
* [1373](https://github.com/javers/javers/issues/1373)
  Fixed `withChildValueObjects()` not working in MongoRepository
  when Entity `@Id` is `java.util.UUID`.

  The fix converts `cdoId` to String when it's a `UUID` instance.

### 7.11.0
released on 2026-03-15
* [1447](https://github.com/javers/javers/issues/1447)
  Added support for disabling the DB Sequence Allocation strategy for multi-tenant setups.

  The Sequence Allocation strategy pre-fetches a block of 100
  consecutive PKs from the DB sequence and hands them out locally. When the underlying
  database connection switches to a different tenant's DB mid-flight, the cached PK range
  becomes stale, causing PK collisions.

  The fix introduces a new `withSequenceAllocationEnabled(false)` option on `SqlRepositoryBuilder`
  that disables batched pre-fetching and calls the DB sequence on every insert instead:

  ```java
  SqlRepositoryBuilder.sqlRepository()
      .withSequenceAllocationEnabled(false)
      .build()
  ```

  In Spring Boot, the same option is available via `application.yml`:

  ```yml
  javers:
    sqlSequenceAllocationEnabled: false
  ```

  **Note:** Disabling sequence allocation has a performance cost — it requires one extra
  DB roundtrip per insert. Disable only when necessary (multi-database or shared-sequence
  environments). The default remains `true`.

### <font color="red">7.10.0</font>
released on 2025-12-28
* [1465](https://github.com/javers/javers/issues/1465)
  **Added support for Spring Boot 4.0.**<br/>
  Aligned all dependency versions with Spring Boot 4.0.0.

```groovy
springVersion           =7.0.1
springBootVersion       =4.0.0
springDataCommonsVersion=4.0.0
springDataMongoVersion  =5.0.0
springDataRedisVersion  =4.0.0
springSecurityVersion   =7.0.0
mongoDbDriverVersion    =5.6.1
hibernateVersion        =7.1.8.Final
guavaVersion            =32.0.1-jre
gsonVersion             =2.13.2
classgraphVersion       =4.8.184
aspectjweaverVersion    =1.9.25
```

**The last version of Javers that is compatible with Spring Boot 3 is 7.9.0.**
  
### 7.9.0
released on 2025-10-4
* [1372](https://github.com/javers/javers/issues/1372)
  Feature: Introduced a new capability in JaversRepository --
  Terminal Snapshot creation for Value Object removed from an Entity. 
  Now, 
  [javers.findChanges()](https://javers.org/documentation/jql-examples/#query-for-changes)
  returns a `TerminalChange` for each property of the removed Value Object.

  Thanks to that feature, `javers.findChanges()` now provides a diff experience
  for removed Value Objects similar to `javers.compare()`.

  For example, consider the following scenario:

    ```groovy
    given:
    javers.commit("author", new SnapshotEntity(id:1, valueObjectRef: new DummyAddress(city:"London")))
    javers.commit("author", new SnapshotEntity(id:1))
    
    when:
    def changes = javers.
            findChanges(QueryBuilder.byInstance(new SnapshotEntity(id:1))
                    .withChildValueObjects()
                    .build())
    then:
    println changes.prettyPrint()
    ```
    
    diff output in Javers before 7.9.0:

    ```text
    Changes:
    Commit 1.00 done by author at 05 Oct 2025, 19:21:34 :
    * new object: org.javers.core.model.SnapshotEntity/1
    ```

    diff output in Javers 7.9.0:

    ```text
    Changes:
    Commit 2.00 done by author at 05 Oct 2025, 19:17:40 :
    * changes in org.javers.core.model.SnapshotEntity/1 :
      - 'valueObjectRef.city' value 'London' unset
    Commit 1.00 done by author at 05 Oct 2025, 19:17:40 :
    * new object: org.javers.core.model.SnapshotEntity/1
    ```

    **Important**: Terminal Snapshots for removed Value Objects are generated only in
    commits saved with JaVers 7.9.0 or later.
    Older commits will retain the previous behavior when loaded by `javers.findChanges()`.


* [1458](https://github.com/javers/javers/issues/1458)
  Feature: Added metadata for Javers Spring Boot configuration properties.
  See [spring-boot-configuration-processor](https://docs.spring.io/spring-boot/specification/configuration-metadata/annotation-processor.html).
    

### 7.8.6
released on 2025-09-14
* [1370](https://github.com/javers/javers/issues/1370)
  Fix:
  Resolved an issue where comparing collections of entities 
  with global IDs producing duplicate hash values led to missing
  NewObject changes. Collections with entities now correctly detect
  new objects even when global IDs have hash collisions.

* [1450](https://github.com/javers/javers/issues/1450) 
  Improvement:
  Javers now correctly detects key/value types for Map subclasses
  without generic parameters, removing warnings and improving type handling.

### 7.8.4
released on 2025-08-17
* [1440](https://github.com/javers/javers/issues/1440)
  Added possibility to customize the sequence names for Javers tables
  in SQLRepository.

```yml
javers:
  sqlGlobalIdSequenceName: 'cust_jv_global_id_pk_seq'
  sqlCommitSequenceName: 'cust_jv_commit_pk_seq'
  sqlSnapshotSequenceName: 'cust_jv_snapshot_pk_seq'
```

### 7.8.3
released on 2025-08-13
* [1444](https://github.com/javers/javers/issues/1444)
  Fixed the NPE which was thrown in certain scenarios for a refactored class.

### 7.8.0
released on 2025-02-17
* [1394](https://github.com/javers/javers/discussions/1394)
  New JaversRepository Implementation for Redis 🎉  <br/>  
  This great contribution comes from  
  [@IvanSimeonov](https://github.com/IvanSimeonov),  
  [@martindobrev](https://github.com/martindobrev),  
  [@assen-sharlandjiev-akros-ch](https://github.com/assen-sharlandjiev-akros-ch), and  
  [@assens](https://github.com/assens). <br/>  
  They have developed an **entirely new implementation** of JaversRepository for Redis, unlocking new possibilities for Javers users. <br/> 
  See [Redis persistence](https://javers.org/documentation/repository-configuration/#redis-db).

### 7.7.1
released on 2025-01-24
* [1425](https://github.com/javers/javers/issues/1425)
  Fixed the error ATTEMPT_TO_OVERWRITE_EXISTING_JAVERSTYPE_MAPPING, which was thrown in certain
  scenarios during multithreaded execution.

### 7.7.0
released on 2024-11-17
* [1295](https://github.com/javers/javers/issues/1295)
  Added support for Spring AOT (Ahead-of-Time) & GraalVM Native Images.
  See also the discussion in the [PR](https://github.com/javers/javers/pull/1421).


### 7.6.3
released on 2024-10-13
* [1415](https://github.com/javers/javers/issues/1415)
  Fixed issue with serializing Double.NaN.


### 7.6.2
released on 2024-09-18
* [1366](https://github.com/javers/javers/issues/1366)
  Fixed bug: added missing closure of `ResultSet` in SQL Repository.


### 7.6.1
released on 2024-08-01
* [1400](https://github.com/javers/javers/issues/1400)
  Fixed `ClassCastException` when comparing certain objetcs with `Optional`. 
  
### 7.6.0
released on 2024-07-26
* [1395](https://github.com/javers/javers/issues/1395)
  Added a new feature in JaVers Query for querying by snapshot version range.<br/>
  Usage: 
  ```Groovy
  QueryBuilder.byClass(MyClass).fromVersion(5).toVersion(10).build()
  ```

### 7.5.0
released on 2024-06-23
* [1240](https://github.com/javers/javers/issues/1240)
  Added a new feature for providing commit properties in the auto-audit aspect. 
  It's called [`AdvancedCommitPropertiesProvider`]({{ site.github_spring_main_url }}/org/javers/spring/auditable/AdvancedCommitPropertiesProvider.java)
  and it's an extended version of the [`CommitPropertiesProvider`]({{ site.github_spring_main_url }}/org/javers/spring/auditable/CommitPropertiesProvider.java) interface.
  The extended interface works similarly to the basic one,
  but additionally gives you access to an audited method execution context.

* [1391](https://github.com/javers/javers/issues/1391)
  Fixed bug in the `skip()` method in the `MongoRepository` snapshot query.

### 7.4.6
released on 2024-06-12
* [1382](https://github.com/javers/javers/issues/1382)
  Fixed bug: `@DiffIgnore` annotation on subclass fields is sometimes ignored.


### 7.4.5
released on 2024-06-06
* [1358](https://github.com/javers/javers/issues/1358)
  Second try to fix a bug in the diff algorithm (the bug that wasn't completly fixed in 7.4.4).

### 7.4.4
released on 2024-06-03
* [1358](https://github.com/javers/javers/issues/1358)
  Fixed bug in the diff algorithm &mdash;
  Javers finds differences in the object tree when the same instance of a  
  nested Value Object is shared between parent and child.

### 7.4.3
released on 2024-05-24
* [1377](https://github.com/javers/javers/issues/1377)
  Added compatibility with Gson 2.11.0, Gson version bumped to 2.11.0.

### 7.4.2
released on 2024-04-01
* [1369](https://github.com/javers/javers/pull/1369)
  Fixed issue with wrong mapping of `SortedMap` on Java 21.

### 7.4.1
released on 2024-03-14
* [1039](https://github.com/javers/javers/issues/1039)
  Performance optimizations in MongoRepository when finding changes by instanceId
  with child ValueObjects.

### 7.4.0
released on 2024-03-10
* [1301](https://github.com/javers/javers/issues/1301)
  Added option to use standard `hashCode()` to identify Value Objects inside Sets.

  Usage:

  ```Groovy
  Javers javers = JaversBuilder.javers()
          .registerObjectHasher(HashCodeObjectHasher.class)
          .build()
  ```
  
  See also [Case1301ObjectHasherSpec.groovy](https://github.com/javers/javers/blob/master/javers-core/src/test/groovy/org/javers/core/cases/Case1301ObjectHasherSpec.groovy)

### 7.3.8
released on 2024-02-28
* [1355](https://github.com/javers/javers/pull/1355)
  Source Snapshots are now available in Shadow objects.

### 7.3.7
released on 2023-12-31
* [1350](https://github.com/javers/javers/issues/1350)
  Fixed `InaccessibleObjectException` which was thrown while comparing objects
  with the `java.nio.file.Path` type.

### 7.3.6
released on 2023-10-19
* [1341](https://github.com/javers/javers/issues/1341)
  Fixed `IllegalAccessException` on Java 16 for classes: `YearMonth`, `MonthDay`, and `OffsetTime`.

### 7.3.5
released on 2023-10-13
* [1279](https://github.com/javers/javers/issues/1279)
  The deprecated, implicit JVM compiler `-debug` flag removed.  

### 7.3.4
released on 2023-10-12
* [1327](https://github.com/javers/javers/issues/1327)
  Fixed bug in the resolving of `ShallowProperties` registered via `javers().registerEntity()`.
* [1206](https://github.com/javers/javers/issues/1206)
  Fixed NPE when comparing arrays with nulls.

### 7.3.3
released on 2023-09-16
* [1324](https://github.com/javers/javers/issues/1324)
  Fix in the `javers-spring-boot-starter-mongo` config that prevents the Spring Boot exception:
  Field mongoProperties in `org.javers.spring.boot.mongo.JaversMongoAutoConfiguration` required a bean of type 'org.springframework.boot.autoconfigure.mongo.MongoProperties' that could not be found.

### 7.3.2
released on 2023-08-09
* [1314](https://github.com/javers/javers/issues/1314)
  Fixed `MANAGED_CLASS_MAPPING_ERROR`
  when `@ShallowReference` was used on a `Set` property.

### 7.3.1
released on 2023-07-28
* [1269](https://github.com/javers/javers/issues/1269)
  Fixed `java.lang.IllegalArgumentException: argument should not be null`
  when comparing objects with Map entries with null values.

### 7.3.0
released on 2023-07-17
* [1208](https://github.com/javers/javers/issues/1208)
  Fixed WriteConflict when using transactional MongoRepository.
  Writing to the `head_id` collection is now skipped when RANDOM commitId generator is selected.
  The fix requires enabling the RANDOM CommitId generator. RANDOM CommitId generator
  should always be used when multiple instances of Javers write to the same database.

  ```yaml
  javers:
    commitIdGenerator: random
  ```
  
### 7.2.0
released on 2023-07-16
* [1306](https://github.com/javers/javers/issues/1306)
  Added posibility to configure properties as shallow references via `EntityDefinitionBuilder`.
  Usage:
  ```java
  Javers javers = javers().registerEntity(
          EntityDefinitionBuilder.entityDefinition(MyEntity.class)
                  .withShallowProperties(["myShallowProperty"])
                  .build())
          .build()
  ```

### 7.1.0
released on 2023-07-12
* [1300](https://github.com/javers/javers/issues/1300)
  Fixed issue with connecting to Mongo on Spring Boot 3.1.0.
* Dependencies aligned with Spring Boot 3.1.0:

```groovy
springVersion           =6.0.3
springBootVersion       =3.1.0
springDataCommonsVersion=3.0.0
springDataMongoVersion  =4.0.0
springSecurityVersion   =6.0.1
mongoDbDriverVersion    =4.9.1
hibernateVersion        =6.1.6.Final
guavaVersion            =32.0.1-jre
gsonVersion             =2.10
classgraphVersion       =4.8.154
```

### 7.0.3
released on 2023-07-11
* [1287](https://github.com/javers/javers/issues/1287)
  Fixed bug in interpreting the `@DiffIgnoreProperties` annotation.

### 7.0.2
released on 2023-07-09
* [1213](https://github.com/javers/javers/issues/1213)
  Performance optimization in SQL repository.
  The number of calls to `GlobalIdRepository.findGlobalIdPk()` is significantly reduced. Thanks to that --
  less SQL queries are executed by Javers.

### 7.0.1
released on 2023-06-18
* [1298](https://github.com/javers/javers/issues/1298)
  Guava version bump as Guava < 32.0 is marked as vulnerable to CVE-2023-2976.

### <font color="red">7.0.0</font>
released on 2023-04-24

[1238](https://github.com/javers/javers/issues/1238)
**Added compatibility with Spring Boot 3.0.** <br/>
<font color="red"><b>Time to say goodbye to our beloved Java 8.</b></font>
<br/>
Spring Boot 3.0 has moved forward and is **no longer compatible with Java 8**.
Now, Spring Boot 3.0 requires Java 17 &mdash; so we all need to catch up.

Since Javers 7.0, all Javers Spring integration modules require Java 17:
* `javers-spring`
* `javers-spring-jpa`
* `javers-spring-mongo`
* `javers-spring-boot-starter-mongo`
* `javers-spring-boot-starter-sql`

Javers core and Javers persistence modules require Java 11:
* `javers-core`
* `javers-persistence-mongo`
* `javers-persistence-sql`:

**The last version of Javers that is compatible with Java 8 and Spring Boot 2 is
6.14.0**.<br/> We strongly recommend to upgrade to Javers 7.x.
You can still use Javers 6.14.0, but the 6.x line is frozen and no longer supported.

**Migration from Javers 6.x to Javers 7.x**<br/>
* No actions required from the Javer's perspective.
* A friendly reminder if you are upgrading to Java 17 &mdash;
  the built-in `javax.persistence` package disappeared 
  and should be replaced with the `jakarta.persistence` package from `jakarta.persistence:jakarta.persistence-api:3.0.0`.

### 6.14.0
released on 2023-03-31
* [1230](https://github.com/javers/javers/issues/1230)
  Fixed bug in JaversBuilder.
  Scanned classes were ignoring custom value comparators for their properties.

### 6.13.0
released on 2023-03-22
* [1252](https://github.com/javers/javers/issues/1252)
  The internal GSON config is tuned to better map numeric values with Object type.

### 6.12.0
released on 2023-03-17
* [1257](https://github.com/javers/javers/issues/1257)
  Added option for implementing application-Layer encryption of 
  Snapshot State in SQL repository.
  See usage in [Case1257ApplicationLayerEncryption.groovy](https://github.com/javers/javers/blob/master/javers-persistence-sql/src/test/groovy/org/javers/repository/sql/cases/Case1257ApplicationLayerEncryption.groovy)

### 6.10.0
released on 2023-02-17
* [1254](https://github.com/javers/javers/issues/1260)
  Added possibility to disable the schema management in Mongo Repository. Usage:
  ```Java
        MongoRepository mongoRepository = new MongoRepository(getMongoDb(),
                mongoRepositoryConfiguration()
                        .withSchemaManagementEnabled(false)
                        .build())
  
    ```

  See also [MongoE2EWithSchemaEnabledTest.groovy](https://github.com/javers/javers/blob/master/javers-persistence-mongo/src/test/groovy/org/javers/repository/mongo/MongoE2EWithSchemaEnabledTest.groovy)

* [1261](https://github.com/javers/javers/pull/1261)
  Added possibility to set Mongo Repository parameters: 
  `snapshotCollectionName`, `headCollectionName`, and `schemaManagementEnabled`
  via Spring boot configuration. 

  Example usage in `application.yml:
  
  ```yaml
    javers:
      snapshotCollectionName: "jv_custom_snapshots"
      headCollectionName: "jv_custom_head_id"
      schemaManagementEnabled: false
  ```

### 7.0.0-RC3
released on 2023-02-03

* RC for 7.0.0

### 6.9.1
released on 2023-02-01
* [1254](https://github.com/javers/javers/issues/1254)
  Added possibility to customize the HEAD collection name in MongoRepository.

  Usage:
  ```Java
        MongoRepository mongoRepository = new MongoRepository(getMongoDb(),
                        mongoRepositoryConfiguration()
                                .withSnapshotCollectionName("jv_custom_snapshots")
                                .withHeadCollectionName("jv_custom_head_id")
                                .build())
  ```
  
  See also [MongoE2EWithCustomHeadCollectionNameTest.groovy](https://github.com/javers/javers/blob/master/javers-persistence-mongo/src/test/groovy/org/javers/repository/mongo/MongoE2EWithCustomHeadCollectionNameTest.groovy)

### 6.8.2
released on 2023-01-02
* Dependencies aligned with Spring Boot 2.7.7:

```groovy
springVersion           =5.3.24
springBootVersion       =2.7.7
springDataCommonsVersion=2.7.6
springDataMongoVersion  =3.4.6
springSecurityVersion   =5.7.6
mongoDbDriverVersion    =4.6.1
hibernateVersion        =5.6.14.Final
guavaVersion            =31.0-jre
gsonVersion             =2.9.0
classgraphVersion       =4.8.128
```

* In tests, `flapdoodle` Embedded MongoDB
  is replaced with `testcontainers` dockerized MongoDB.

### 6.8.1
released on 2022-12-24
* [1168](https://github.com/javers/javers/issues/1168)
  Fixed bug related to H2 version 2.0.204.

### 6.8.0
released on 2022-10-26
* [1223](https://github.com/javers/javers/issues/1223)
  Implemented partial and case-insensitive search
  for Author and Commit Properties.

### 6.7.1
released on 2022-10-02
* [1222](https://github.com/javers/javers/pull/1222)
  Fixed validation in `QueryParamsBuilder`.

### 6.7.0
released on 2022-09-11
* [1216](https://github.com/javers/javers/issues/1216)
  Added a new switch in the diff algorithm: `usePrimitiveDefaults`.  
  This switch affects how initial and terminal Value Changes
  are calculated in the situation when a primitive property with a default value
  appears (or disappears) in an object graph. See `JaversBuilder.withUsePrimitiveDefaults()`.

### 6.6.5
released on 2022-04-18
* [1200](https://github.com/javers/javers/issues/1200) Fixed `InaccessibleObjectException`
  on Java 16 for `TimeZone`, `ZoneRules`, and `ZoneId`.

### 6.6.4
released on 2022-04-10
* [1192](https://github.com/javers/javers/issues/1192)
  Fixed important performance issue for MongoDB. Indexes on the Snapshots collection were
  not created by the [Javers Spring Boot starter](https://javers.org/documentation/spring-boot-integration/#get-javers-starters) for MongoDB.  
  This bug was introduced in 6.5.1.
  It's enough to upgrade to the latest version and the
  indexes will be automatically created.  

### 6.6.3
released on 2022-03-06
* [1188](https://github.com/javers/javers/issues/1188)
  Fixed exception `NoClassDefFoundError` `LinkedHashTreeMap`  
  when Javers was used with Gson 2.9.0.

### 6.6.2
released on 2022-01-30
* [1180](https://github.com/javers/javers/issues/1180)
  Fixed NPE in `GlobalIdTypeAdapter.parseValueObjectId()`.

### 6.6.1
released on 2022-01-26

* [1177](https://github.com/javers/javers/pull/1177)
  Added possibility to register `JaversBuilderPlugin`s
  in Javers' Spring Boot Starters.
  Thanks to that, you can easily call any JaversBuilder method and for example, register a `CustomValueComparator`:

  ```java
  @Bean
  JaversBuilderPlugin javersBuilderPlugin() {
      return builder -> builder
          .registerValue(BigDecimal.class, new CustomBigDecimalComparator(2));
  }
  ```

  See the full test case in this PR: [https://github.com/javers/javers/pull/1177/files](https://github.com/javers/javers/pull/1177/files).

### 6.6.0
released on 2022-01-23

* [1169](https://github.com/javers/javers/issues/1169)
  Added possibility to configure the name of the Snapshot collection in MongoDB.
  See [MongoE2EWithCustomCollectionNameTest.groovy](https://github.com/javers/javers/blob/master/javers-persistence-mongo/src/test/groovy/org/javers/repository/mongo/MongoE2EWithCustomCollectionNameTest.groovy).

### 6.5.3
released on 2021-12-04

* [1157](https://github.com/javers/javers/issues/1157)
  Fixed bug when comparing nested sets of Value Objects.

### 6.5.2
released on 2021-11-23

* [1160](https://github.com/javers/javers/issues/1160)
  Fixed `IllegalStateException` when calling `Changes.groupByCommit()` created by `Javers.compare()`.
  
* [1075](https://github.com/javers/javers/issues/1075)
  Added a new feature which allows `CustomValueComparators` to handle nulls:
  
```java
public interface CustomValueComparator<T> {
 
  ...

  /**
   * This flag is used to indicate to Javers whether
   * a comparator implementation wants to handle nulls.
   *
   * By default, the flag is false and Javers
   * checks if both values are non-null before calling a comparator.
   * If any of given values is null &mdash; Javers compares them using the
   * standard Java logic:
   *   * null == null
   *   * null != non-null
   *
   * If the flag is true &mdash; Javers skips that logic and
   * allows a comparator to handle nulls on its own.
   * In that case, a comparator holds responsibility for null-safety.
   *
   * @see NullAsBlankStringComparator
   */
  default boolean handlesNulls() {
    return false;
  }
}
```

### 6.5.1
released on 2021-11-14

* [1137](https://github.com/javers/javers/issues/1137)
  Important new feature in MongoRepository.
  Added support for MongoDB
  multi-document ACID transactions introduced in MongoDB 4.0
  and implemented in Spring Data MongoDB 2.1.

  See [Spring Boot integration](/documentation/spring-boot-integration/#Javers-MongoDB-Repository),
  [MongoDB transactions support](/documentation/spring-integration/#mongo-transactions).

  Minor breaking change: the `TransactionalJaversBuilder` class is renamed to 
  `TransactionalJpaJaversBuilder`.

* [1121](https://github.com/javers/javers/issues/1121)
  Fixed `IllegalArgumentException` when querying for object
  with solely TERMINAL snapshot.
  
* Dependencies aligned with Spring Boot 2.5.5:
  
```groovy
springVersion           =5.3.10
springBootVersion       =2.5.5
springDataCommonsVersion=2.5.5
springDataMongoVersion  =3.2.5
springSecurityVersion   =5.5.2
mongoDbDriverVersion    =4.2.3
hibernateVersion        =5.4.32.Final
guavaVersion            =31.0-jre
gsonVersion             =2.8.8
classgraphVersion       =4.8.128
```
  
### 6.4.1
released on 2021-10-18
* [912](https://github.com/javers/javers/issues/912)
  Added support for
  querying on a commit property with multiple values using "IN" semantics.
  Usage:

```groovy
def "should query for entity with commit properties IN list"() {
  given:
  javers.commit('author', new SnapshotEntity(id: 1, intProperty: 2), [name: 'Steve'])
  javers.commit('author', new SnapshotEntity(id: 1, intProperty: 3), [name: 'John'])

  when:
  def snapshots = javers.findSnapshots(byInstanceId(1, SnapshotEntity)
          .withCommitPropertyIn('name', ['Steve', 'Bill'])
          .build())

  then:
  snapshots.size() == 1
  snapshots[0].getPropertyValue("intProperty") == 2
}
```

### 6.4.0
released on 2021-10-16
* [1094](https://github.com/javers/javers/issues/1094)
  Provided access to old and new Collection, Array, and Map values
  within `CollectionChange`, `ArrayChange`, and `MapChange` types. For example:
  
```groovy
def "should provide old and new Collection in Changes loaded from Repository" () {
    given:
    def s = new SnapshotEntity(id:1, listOfIntegers : [1,2])
    javers.commit('author', s)
    
    s.listOfIntegers = [2,4]
    javers.commit('author', s)

    when:
    def changes = javers.findChanges(byInstanceId(1, SnapshotEntity).build())
    println(changes.prettyPrint())

    then:
    ListChange change = changes[0]
    change.left instanceof List
    change.left == [1,2]
    change.right instanceof List
    change.right == [2,4]
}
```

### 6.3.0
released on 2021-10-09
* [1099](https://github.com/javers/javers/issues/1099)
  Fixed `NullPointerException` when comparing complex Map types with
  Collections of objects, like:
  
```groovy
    class A {
          Map<String, List<Person>> map
    }
```
  
  Since this version, these structures are fully supported. 
  
### 6.2.5
released on 2021-09-05
* [1134](https://github.com/javers/javers/issues/1134)
  Fixed compatibility issue with the latest Hibernate version 5.6.0.beta1.

* [1130](https://github.com/javers/javers/issues/1130)
  Fixed bug in `Change.getAffectedObject()`. It returns now the right (new) version of an object.

### 6.2.4
released on 2021-08-24
* [1096](https://github.com/javers/javers/issues/1096) 
  added `withCommitPropertyLike()` 
  method to query for commit properties with `LIKE` operator.
  
```groovy
@Unroll
def "should query for commit property containing partial text - #value"() {
    given:
    javers.commit('author', new SnapshotEntity(),
            [name:'John Marcus Doe', x:'y'])

    when:
    def snapshots = javers
            .findSnapshots(byInstanceId(1, SnapshotEntity)
            .withCommitPropertyLike('name',value).build())

    then:
    snapshots.size() == 1

    where:
    value << ["John","Doe","Marcus"]
}
```


### 6.2.3
released on 2021-07-04
* Another fix for [1091](https://github.com/javers/javers/issues/1091),
  solved problem with `java.util.Locale` on Java 16.

### 6.2.2
released on 2021-06-19
* [1108](https://github.com/javers/javers/issues/1108)
 Added possibility to call `commitShallowDelete()`
 for objects which not exists in JaversRepository. 
 Exception `CANT_DELETE_OBJECT_NOT_FOUND` is no longer thrown. 
  
### 6.2.1
released on 2021-06-13

* [1091](https://github.com/javers/javers/issues/1091)
  Added support for Java 16. Fixed `InaccessibleObjectException`
  when serializing core Java types (like `Optional` or `LocalDate`).

### 6.1.1
released on 2021-05-23

* [1092](https://github.com/javers/javers/issues/1092) Fixed bug when deserializing 
 Diff from JSON: `MALFORMED_CHANGE_TYPE_FIELD`: no such Change type - `InitialChange`.

### 6.1.0
released on 2021-04-25

* [1080](https://github.com/javers/javers/issues/1080)
  New annotation for auto-audit aspect &mdash; `@JaversAuditableConditionalDelete`.
  It allows to call `Javers.commitShallowDelete()` on objects returned by method,
  for example:

```java
@JaversAuditableConditionalDelete
List<DummyEntity> deleteByName(String name) {
    ...
}
```

or

```java
@JaversAuditableConditionalDelete
DummyEntity deleteById(String id) {
    ...
}
```

* [1055](https://github.com/javers/javers/issues/1055)
  Fixed `MalformedJsonException` on Oracle.

### 6.0.1
released on 2021-04-07

[1082](https://github.com/javers/javers/pull/1082/files) Changes in Spring dependencies management. <br/> 
In order to lower the risk of versions clash between 
dependencies required by Javers' and dependencies required by an application (you),
all Spring dependencies in Javers' artifacts are marked as optional.
  
It means that Spring and Spring Boot versions are now managed 
only by an application:

`javers-spring-boot-starter-mongo` dependencies:

```groovy
    optional "org.springframework.boot:spring-boot-starter-data-mongodb:$springBootVersion"
    optional "org.springframework.boot:spring-boot-configuration-processor:$springBootVersion"
```

`javers-spring-boot-starter-sql` dependencies:

```groovy
    optional "org.springframework.boot:spring-boot-starter-data-jpa:$springBootVersion"
    optional "org.springframework.boot:spring-boot-configuration-processor:$springBootVersion"
```

### <font color="red">6.0.0</font>
released on 2021-04-05

**Javers 6.0 comes with the important upgrade of the diff algorithm:**

We have redesigned the Javers' core algorithm &mdash; the object diff.
Now, it gives better, more meaningful, and consistent results in
both `Javers.compare()` and `Javers.findChanges()`.

The new approach improves the diff results for New and Removed Objects
thanks to the explicitly modeled and unified concepts of **Initial** and **Terminal** Changes.

Now, Javers generates additional set of **Initial Changes** for each
property of a New Object to capture its state.
Internally, Javers calculates Initial Changes by comparing a virtual, totally empty object
with a real New Object.

Symmetrically, additional set of **Terminal Changes** is generated
for each property of a Removed Object.

For example, consider the case when a Value Object is added:

```groovy
def diff = javers.compare(
    new Employee(id: "1", address: null),
    new Employee(id: "1", address: new Address(street: "x", city:"Paris"))
)

println diff.prettyPrint()
```

Javers **5.x** calculates a diff
without information about the state of the new Address:

```
Diff:
* new object: org.javers.core.Sample$Employee/1#address
* changes in org.javers.core.Sample$Employee/1 :
  - 'address' reference changed from '' to '...Sample$Employee/1#address'
```

Javers **6.x** calculates the essentially better diff:
```
Diff:
* changes in org.javers.core.NewObjectChangesE2ETest$Employee/1 :
  - 'address.city' = 'Paris'
  - 'address.street' = 'x'
```

So, in Javers 6.0, Value Objects (like `Address`) are treated more like containers for nested properties
owned by Entities and less like objects with their own indentity and type.

Calculating Initial and Terminal Changes is enabled by default.
You can disable it using `JaversBuilder.withTerminalChanges()`
and `JaversBuilder.withInitialChanges()`,

or in `application.yml`, if you are using Javers Spring Boot:

 <pre>
 javers:
   initialChanges: false
   terminalChanges: false
 </pre>

See the [Initial Changes example](/documentation/jql-examples/#initial-changes-filter).<br/>
See `JaversBuilder.withInitialChanges()` javadoc.

**All features and improvements added in Javers 6.0**

* [822](https://github.com/javers/javers/issues/822)
  Fixed **problem with paging** in Shadow queries.
  <br/>
  Now, `QueryBuilder.skip()` and `QueryBuilder,limit()` works intuitively in both `Javers.findShadows()`
  and `Javers.findShadowsAndStream()`.
  <br/>Both query methods are unified and generate the same results
  (now, `findShadows()` is only the facade for `findShadowsAndStream()`).
  <br/>
  See the [Limit example](/documentation/jql-examples/#limit-filter).
  and `QueryBuilder.limit()` javadoc.

* More pretty and concise `Changes.prettyPrint()`,
  see the [changelog example](/documentation/repository-examples/#change-log).<br/>

* The new `Changes.devPrint()` method for printing Changes in a technical style.

* New or removed Value Objects no longer generate
  `NewObject`, `ObjectRemoved`, nor `ReferenceChange`.
  These changes were considered rather useless.
  Instead, a state of a new or removed Value Object
  is captured by Initial and Terminal Changes.

* New or removed Entities always generate `NewObject`/`ObjectRemoved` changes (it can't be disabled).

* The `javers.newObjectSnapshot` flag is renamed to `javers.initialChanges` and it's enabled by default.

* The `javers.terminalChanges` flag is added, and it's enabled by default.

* In `Javers.findChanges()`, a `NewObject` change is always generated for each initial Snapshot,
  it can't be disabled by the `javers.initialChanges` flag.

* The `QueryBuilder.withNewObjectChanges()` method is deprecated and has no effect.

* [911](https://github.com/javers/javers/issues/911) Minor bug fixed, this WARNING
  is no longer shown: An illegal reflective access operation has occurred.

* [1077](https://github.com/javers/javers/issues/1077)
  Added support for Composite Id with the `IdClass` annotation.
  
### 5.15.0
released on 2021-03-12

* [939](https://github.com/javers/javers/issues/939) Added possibility to register
  Custom JSON TypeAdapters in Spring Boot Starters.
  See [Registering JSON TypeAdapters](https://javers.org/documentation/spring-boot-integration/#registering-json-type-adapters).

### 5.14.0
released on 2020-11-14
* Dependencies aligned with Spring Boot 2.4.0:
  
```groovy
springVersion           =5.3.1
springBootVersion       =2.4.0
springDataCommonsVersion=2.4.1
springDataMongoVersion  =3.1.1
springSecurityVersion   =5.3.1.RELEASE
mongoDbDriverVersion    =4.1.1
hibernateVersion        =5.4.23.Final
guavaVersion            =28.2-jre
gsonVersion             =2.8.6
classgraphVersion       =4.8.78
jodaVersion             =2.10.5
polyjdbcVersion         =0.7.6
aspectjweaverVersion    =1.9.6
slf4jApiVersion         =1.7.30
jbossTransactionApiVersion=1.1.1.Final
```
* [1034](https://github.com/javers/javers/issues/1034) 
  Fixed compatibility issues (`ClassCastException` in `JpaHibernateConnectionProvider`)
  with the latest Hibernate.

### 5.13.2
released on 2020-10-26
* [1030](https://github.com/javers/javers/issues/1030) 
  Fixed class cast exception.
  
* [998](https://github.com/javers/javers/issues/998) 
  Better javadoc for `QueryBuilder.limit()`, 
  `Javers.findShadows()`, and `Javers.findShadowsAndStream()`.

### 5.13.0 Hacktoberfest 2020 Edition
released on 2020-10-16
* [1024](https://github.com/javers/javers/issues/1024) 
  Added support for Groovy 3.0.
  
* [919](https://github.com/javers/javers/issues/919)
  Added multi-value filter for querying by changed property: 
  `QueryBuilder.withChangedPropertyIn(String... propertyNames)`.

### 5.12.0
released on 2020-09-27
* [1019](https://github.com/javers/javers/issues/1019) 
  Added filters in JQL to select snapshots crteated before/after
  given UTC timestamp:
  `QueryBuilder.fromInstant()` and `QueryBuilder.toInstant()`. 

### 5.11.2
released on 2020-08-31
* [1014](https://github.com/javers/javers/issues/1014) Fixed
  issue with Shadows with `boolean` properties.

### 5.11.1
released on 2020-07-27
* [940](https://github.com/javers/javers/issues/940) 
  New method in `JaversBuilder` to registering a strategy 
  for dynamic marking classes as ignored.  
  For example, you can define a custom rule to ignore classes by package name:
  
```java
Javers javers = JaversBuilder.javers()
        .registerIgnoredClassesStrategy(c -> c.getName().startsWith("com.ignore.me"))
        .build();                       
```

### 5.10.5
released on 2020-07-16
* [941](https://github.com/javers/javers/issues/941)
  Added configuration for customizing Javers' table names in SQL repository.
  
`application.yaml`:
  
```yaml
javers:
  sqlGlobalIdTableName: custom_jv_global_id
  sqlCommitTableName: custom_jv_commit
  sqlSnapshotTableName: custom_jv_snapshot
  sqlCommitPropertyTableName: custom_jv_commit_property
```    
  
### 5.10.4
released on 2020-07-02
* Fixed bug  [958](https://github.com/javers/javers/issues/958) 
  when querying by `CommitId` with minor number (like 1.01) 
  on MongoDB. 

### 5.10.3
released on 2020-07-04
* Fixes for [996](https://github.com/javers/javers/issues/996) and
  [692](https://github.com/javers/javers/issues/692) &mdash; removed redundant Guava dependency.

### 5.10.2
released on 2020-07-04
* [991](https://github.com/javers/javers/pull/991)
Api vs Implementation &mdash; mastering dependencies. 

### 5.10.1
released on 2020-06-20
* [988](https://github.com/javers/javers/issues/988)
Fixed: MissingProperty cannot be cast to class java.util.Map

### <font color="red">5.10.0</font>
released on 2020-06-15

** <font color='red'>Important warning for Spring Boot MongoDB users!</font>**

This version of Javers has all dependencies aligned with Spring Boot MongoDB 2.3.0
which has upgraded to MongoDB Java Drivers 4.x.
Unfortunately, Mongo Drivers 4.x has a lot of problematic and braking changes,
especially renaming `com.mongodb.MongoClient` to `com.mongodb.client.MongoClient`
(see [mongodb.github.io/mongo-java-driver/4.0/upgrading](https://mongodb.github.io/mongo-java-driver/4.0/upgrading/))
.

If you have explicit dependency to `org.mongodb:mongo-java-driver:3.x` &mdash; remove it
and rely on Mongo 4.x drivers provided by a Spring Boot MongoDB starter.

If you are using old Spring Boot version 
(2.1 or older) &mdash; you need to upgrade to Spring Boot 2.3.0,
otherwise you will probably experience versions clash between your Spring Boot version,
and the Spring Boot version imported by the Javers starter.   

* [982](https://github.com/javers/javers/issues/982)
Fixed issue with `MongoClient` on on Spring Boot 2.3.0.

Dependencies aligned with Spring Boot 2.3.0:

```txt
springVersion           =5.2.6.RELEASE
springBootVersion       =2.3.0.RELEASE
springDataCommonsVersion=2.3.0.RELEASE
springDataMongoVersion  =3.0.0.RELEASE
springSecurityVersion   =5.3.1.RELEASE
mongoDbDriverVersion    =4.0.3
hibernateVersion        =5.4.12.Final
guavaVersion            =28.2-jre
gsonVersion             =2.8.6
classgraphVersion       =4.8.78
jodaVersion             =2.10.5
polyjdbcVersion         =0.7.6
aspectjweaverVersion    =1.9.5
slf4jApiVersion         =1.7.28
jbossTransactionApiVersion=1.1.1.Final
```

### 5.9.4
released on 2020-06-15

** <font color='red'>Important for Spring Boot MongoDB users</font>**

This is the last version of Javers compatible with 
Spring Boot MongoDB 2.1.x and 2.2.x    

* [981](https://github.com/javers/javers/issues/981)
Added `@Arder(0)` annotation to all Javers' aspects.
This change allows users to execute their own aspects before
or after Javers' aspects (by choosing positive ot negative order numbers).
  
### 5.9.1
released on 2020-05-26
* [973](https://github.com/javers/javers/issues/973)
Fixed strange bug in Gradle build: `index 9730 out of bounds for length 8192`
caused probably by `classgraph 4.8.66`.

### 5.9.0
released on 2020-05-03
* [962](https://github.com/javers/javers/issues/962)
Changes in dedicated Mongo database configuration in 
[JaVers Spring Boot starter for MongoDB](/documentation/spring-boot-integration/#starter-repository-configuration).
Additional client's properties (like SSL or timeouts)
should now be provided using the new `MongoClientSettings` API
(instead of deprecated `MongoClientOptions` API). For example:

```java
@Bean("javersMongoClientSettings")
public MongoClientSettings clientSettings() {
    return MongoClientSettings.builder()
            .applyToSslSettings(builder -> builder.enabled(true))
            .applyToSocketSettings(
                builder -> builder.connectTimeout(500, TimeUnit.MILLISECONDS))
            .build();
}
```

### 5.8.13
released on 2020-04-07
* [948](https://github.com/javers/javers/issues/948)
  Better support for properties with unknown types (with type tokens), like:
  
```java
class Pair<L, R> {
        L left;
        R right;
}
```  

* All JaVers’ dependencies are bumped to the latest versions:

```text
springVersion           =5.2.5.RELEASE
springBootVersion       =2.2.6.RELEASE
springDataCommonsVersion=2.2.6.RELEASE
springDataMongoVersion  =2.2.6.RELEASE
springDataJPAVersion    =2.2.6.RELEASE
springSecurityVersion   =5.3.1.RELEASE
mongoDbDriverVersion    =3.11.2
hibernateVersion        =5.4.12.Final
guavaVersion            =28.2-jre
gsonVersion             =2.8.6
classgraphVersion       =4.8.66
jodaVersion             =2.10.5
polyjdbcVersion         =0.7.6
aspectjweaverVersion    =1.9.5
slf4jApiVersion         =1.7.28
jbossTransactionApiVersion=1.1.1.Final
```

### 5.8.12
released on 2020-03-31
* [951](https://github.com/javers/javers/issues/951)
  Dependencies management fix in `javers-core`. Guava and joda-time
  are now correctly marked as optional in `pom.xml`.

### 5.8.11
released on 2020-03-08
* [915](https://github.com/javers/javers/pull/915)
  Added **experimental** asynchronous audit aspect for non Spring Data repositories.
  The aspect asynchronously commits all arguments passed to methods annotated with
  `@JaversAuditableAsync` annotation
  by calling `Javers.commitAsync(String, Object, Executor)`.
  
Usage:   
  
```java
@Repository
class DummyAuditedAsyncRepository {

    @JaversAuditableAsync
    void save(DummyObject obj){
      //... omitted
    }
}
```

Spring config:

```java
/**
 * Enables asynchronous auto-audit aspect for ordinary repositories.<br/>
 *
 * Use {@link JaversAuditableAsync}
 * to mark repository methods that you want to audit.
 */
@Bean
public JaversAuditableAspectAsync javersAuditableAspectAsync() {
    return new JaversAuditableAspectAsync(javers(), authorProvider(), commitPropertiesProvider(), javersAsyncAuditExecutor());
}

@Bean
public ExecutorService javersAsyncAuditExecutor() {
    ThreadFactory threadFactory = new ThreadFactoryBuilder()
            .setNameFormat("JaversAuditableAsync-%d")
            .build();
    return Executors.newFixedThreadPool(2, threadFactory);
}
```   

See the [full test case](https://github.com/javers/javers/blob/master/javers-spring/src/test/groovy/org/javers/spring/auditable/integration/JaversAuditableAspectAsyncIntegrationTest.groovy).
  
### 5.8.10
released on 2020-02-26
* [938](https://github.com/javers/javers/pull/938)
  Fixed bug in custom TypeAdapters priorities.
  
### 5.8.9
released on 2020-02-07
* [935](https://github.com/javers/javers/issues/935)
  Fixed `ClassCastException`: MissingProperty cannot be cast to java.lang.Double<br/>
  when using `CustomValueComparator`.
  
### 5.8.8
released on 2020-01-18
* [933](https://github.com/javers/javers/pull/933)
  Extend Spring props to allow setting size or disabling the 
  latest snapshots cache for MongoDB.
  
```
javers:
  snapshotsCacheSize: 100
```  
  
### 5.8.7
released on 2019-12-13
* [921](https://github.com/javers/javers/issues/921)
Added support for deleting by Id with the `@JaversAuditableDelete` aspect:

```java
@JaversAuditableDelete(entity = DummyEntity)
void deleteById(String id) {    
    ...
}
```

### 5.8.6
released on 2019-12-06
* [925](https://github.com/javers/javers/issues/925)
  Fixed bug which caused `CustomValueComparator` not being invoked for `ZonedDateTime`.

### 5.8.5
released on 2019-11-10

* [910](https://github.com/javers/javers/issues/910)
  Fixed `ConcurrentModificationException` in MongoDB `MapKeyDotReplacer`.

### 5.8.4
released on 2019-11-04

* [897](https://github.com/javers/javers/issues/897)
 Added warning when `@TypeName` is used on a class without declaring its package name
 in `packagesToScan`. Improved javadocs for `TypeName` and `JaversBuilder.withPackagesToScan()`. 
 
```
07:12:58.253 [main] WARN  o.j.core.metamodel.type.UnknownType - Missing class definition with @TypeName 'Agreement', 
cant't properly deserialize its Snapshots from JaversRepository.
To fix this issue provide the fully-qualified package name of the class named 'Agreement' in the packagesToScan property.
``` 

### 5.8.3
released on 2019-11-02

* [878](https://github.com/javers/javers/issues/878)
 Added property to disabling Global Id cache in SQL repository
 when using JaVers Spring Boot starter:
 
```
javers:
  sqlGlobalIdCacheDisabled: true
```

* [709](https://github.com/javers/javers/issues/708)
 Added property to provide custom implementation of the `ObjectAccessHook`
 when using JaVers Spring Boot starter:
 
```
javers:
  objectAccessHook: com.example.MyObjectAccessHook
```

* [886](https://github.com/javers/javers/issues/886) Fixed bug causing
`JsonSyntaxException`: Expected BEGIN_OBJECT but was STRING.
The exception was thrown on attempt to read Shadows with a ShallowReference with EmbeddedId
(a ShallowReference with an Id-property type mapped to Value Object). 

### 5.8.2
released on 2019-10-23

* [894](https://github.com/javers/javers/issues/894) Better Shadows sorting.
 Using `SYNCHRONIZED_SEQUENCE` CommitId generator for distributed apps can cause duplicated `CommitId`.
 In this fix, Shadows sorting is unified to be
 based on `CommitDateInstant` for both CommitId generators.

* Removed throwing `CANT_SAVE_ALREADY_PERSISTED_COMMIT` in SQL repository. It was thrown
  only in some scenarios when `SYNCHRONIZED_SEQUENCE` generator was used, not ensuring
  the full protections against duplicated CommitId. <br/>
  After this fix, duplicated CommitIds when using `SYNCHRONIZED_SEQUENCE` generator
  are considered as not harmful (although not elegant).
  To ensure unique CommitIds for distributed apps 
  we recommend switching to `RANDOM` generator (when your app runs more than one Javers instance).

### 5.8.1
released on 2019-10-21

**Custom comparators reinvented**

Now, a **`CustomValueComparator`** has to implement the `toString(T value)` method,
which is used instead of `Object.hashCode()` when Values are compared in hashing contexts.
Thanks to that, Values with Custom comparators can be correctly compared anywhere, also when
they are Set items, Map keys or fields in Value Objects inside Sets. 
      
```java
public interface CustomValueComparator<T> {
     boolean equals(T a, T b);
     
     String toString(T value);
}
``` 

Existing method for registering Custom Value comparators
**<font color='red'>is deprecated</font>** and left only
for backward compatibility. Please switch to the new method. 

```java
/**
 * <b>Deprecated</b>, use {@link #registerValue(Class, CustomValueComparator)}.
 *
 * <br/><br/>
 *
 * Since this comparator is not aligned with {@link Object#hashCode()},
 * it calculates incorrect results when a given Value is used in hashing context
 * (when comparing Sets with Values or Maps with Values as keys).
 *
 * @see CustomValueComparator
 */
@Deprecated
public <T> JaversBuilder registerValue(Class<T> valueClass, BiFunction<T, T, Boolean> equalsFunction) {
    Validate.argumentsAreNotNull(valueClass, equalsFunction);

    return registerValue(valueClass, new CustomValueComparator<T>() {
        @Override
        public boolean equals(T a, T b) {
            return equalsFunction.apply(a,b);
        }

        @Override
        public String toString(@Nonnull T value) {
            return value.toString();
        }
    });
}
```     

The same applies to **`CustomPropertyComparator`**, it also have to implement
`toString(T value)` because it extends `CustomValueComparator`.
 
This is the **<font color='red'>breaking change</font>**,
if you are using a `CustomPropertyComparator` you have add `toString(T value)` implementation.

```java
public interface CustomPropertyComparator<T, C extends PropertyChange>
    extends CustomValueComparator<T> 
{
    Optional<C> compare(T left, T right, PropertyChangeMetadata metadata, Property property);
} 
```

Since this version, we stop recommending `CustomPropertyComparators` and Custom Types.
This warning is added to docs: 


    Custom Types are not easy to manage, use it as a last resort,<br/>
    only for corner cases like comparing custom Collection types.</b>
    
    In most cases, it's better to customize the Javers' diff algorithm using
    much more simpler `CustomValueComparator`.

See updated documentation of [Custom comparators](/documentation/diff-configuration/#custom-property-comparators).

### 5.7.7
released on 2019-10-03
* [888](https://github.com/javers/javers/issues/888) Fixed bug 
  (introduced in 5.2.5) when comparing `SortedSet` and `SortedMap`.

### 5.7.6
released on 2019-09-28
* [887](https://github.com/javers/javers/issues/887) Fixed bug (introduced in 
  5.7.2) which was causing `SQL_EXCEPTION` ORA-00917: missing comma while inserting to jv_snapshot
  on Oracle.

### 5.7.5
released on 2019-09-25
* Dependencies bumped to the latest versions:
    
  ```
  springVersion           =5.1.9.RELEASE
  springBootVersion       =2.1.8.RELEASE
  springDataCommonsVersion=2.1.10.RELEASE
  springDataMongoVersion  =2.1.10.RELEASE
  springDataJPAVersion    =2.1.10.RELEASE
  springSecurityVersion   =5.1.6.RELEASE
  mongoDbDriverVersion    =3.8.2
  hibernateVersion        =5.3.11.Final
  guavaVersion            =28.1-jre
  gsonVersion             =2.8.5
  classgraphVersion       =4.8.47
  jodaVersion             =2.9.7
  polyjdbcVersion         =0.7.6
  aspectjweaverVersion    =1.9.4
  slf4jApiVersion         =1.7.28
  jbossTransactionApiVersion=1.1.1.Final
  ``` 

### 5.7.4
released on 2019-09-19
* [832](https://github.com/javers/javers/issues/832) 
  Added possibility to use `CustomPropertyComparator` together with `ListCompareAlgorithm`.`AS_SET`.
  A custom `equals()` methods is used to compare two Lists without paying attention
  to ordering and duplicates. <b>Warning!</b> The list comparing algorithm would be slow in this case
  for large lists because it has n<sup>2</sup> complexity.

### 5.7.2
released on 2019-09-11

* [877](https://github.com/javers/javers/issues/877) 
  Fixed issue with the `jv_snapshot` table primary key sequence for clustered applications.
  The *sequence allocation trick* for the `jv_snapshot` table is discontinued.
  To maintain backward compatibility, since this version,
  numbers genereted by the `jv_snapshot` primary key sequence are multiplied by 100.

### 5.7.0
released on 2019-09-03

* [870](https://github.com/javers/javers/issues/870) 
  Added possibility to provide object-specific properties via
  [`CommitPropertiesProvider`]({{ site.github_spring_main_url }}/org/javers/spring/auditable/CommitPropertiesProvider.java).
  No-arg `provide()` is deprecated. These three methods are added:
  
  ```java 
    public interface CommitPropertiesProvider {
    
        default Map<String, String> provideForCommittedObject(Object domainObject) {
            return Collections.emptyMap();
        }
        
        default Map<String, String> provideForDeletedObject(Object domainObject) {
            return provideForCommittedObject(domainObject);
        }
        
        default Map<String, String> provideForDeleteById(Class<?> domainObjectClass, Object domainObjectId) {
            return Collections.emptyMap();
        }
      
        ...
  ``` 
  
### 5.6.3
released on 2019-08-02

* [864](https://github.com/javers/javers/issues/864) 
  All Spring dependencies are updated. This update is forced by security vulnerability issues in `spring-security` 
  and `spring-data-jpa`.

* [860](https://github.com/javers/javers/issues/860) 
  Fixed `SNAPSHOT_STATE_VIOLATION` exception when a getter was inherited both from a superclass and an interface.

* [774](https://github.com/javers/javers/issues/774) 
  Added more descriptive message for `SNAPSHOT_STATE_VIOLATION` exception.
  
### 5.6.2
released on 2019-07-06

* [826](https://github.com/javers/javers/issues/826) 
  Fixed bug in SQL JaversRepository when DB schema name was configured.
  The bug was causing: `Error on PostgreSQL: relation "jv_commit" already exists`.

### 5.6.1
released on 2019-07-01

* [855](https://github.com/javers/javers/issues/855) 
  Fixed bug in `RANDOM` `CommitIdGenerator`.
  
### 5.6.0
released on 2019-06-13

* [694](https://github.com/javers/javers/issues/694) 
  Added possibility in JaVers MongoDB starter
  to configure a dedicated Mongo database, which is used by Javers.
  See [JaversRepository configuration](/documentation/spring-boot-integration/#starter-repository-configuration).
  
* [775](https://github.com/javers/javers/issues/775)
  Fixed issue: Spring Boot stops when SQL Schema Manager can't establish the connection.
  
* [851](https://github.com/javers/javers/issues/851)
  Fixed exception: java.lang.ClassCastException: class org.javers.core.metamodel.property.MissingProperty cannot be cast to class java.util.List.

### 5.5.2
released on 2019-05-23

* [842](https://github.com/javers/javers/issues/842) 
  Fixed bug in query with CommitId on Oracle.

### 5.5.1
released on 2019-05-18

* [839](https://github.com/javers/javers/pull/839)  Fixed NPE in `OptionalType.items()`.

### 5.5.0
released on 2019-05-18

* <span style="color:red"><b>Breaking changes</b></span> in [CustomPropertyComparator](/documentation/diff-configuration/#custom-comparators)
  and constructors of all `PropertyChange` subclasses. `CustomPropertyComparator` interface is changed from:
  
  ```java 
  public interface CustomPropertyComparator<T, C extends PropertyChange> {
  
      Optional<C> compare(T left, T right, GlobalId affectedId, Property property);
            
      ...
  }
  ```
    
  to: 
  
  ```java 
  public interface CustomPropertyComparator<T, C extends PropertyChange> {
    
      Optional<C> compare(T left, T right, PropertyChangeMetadata metadata, Property property);
      
      ...
  }
  ```
  
  `PropertyChange` objects that are produced by comparators now accept `PropertyChangeMetadata` in constructors,
  for example:
  
  ```java
  public class CustomBigDecimalComparator implements CustomPropertyComparator<BigDecimal, ValueChange> {
  ...

  @Override
  public Optional<ValueChange> compare(BigDecimal left, BigDecimal right, PropertyChangeMetadata metadata, Property property)
  {
      if (equals(left, right)){
          return Optional.empty();
      }
 
      return Optional.of(new ValueChange(metadata, left, right));
  }

  ...
  }
  ```
  
* [830](https://github.com/javers/javers/pull/830) & [834](https://github.com/javers/javers/pull/834)
  Important new feature in [PropertyChange](https://github.com/javers/javers/blob/master/javers-core/src/main/java/org/javers/core/diff/changetype/PropertyChange.java).
  It gained the new enum, which allows to distinguish between ordinary `null` values
  and the case when a property is added/removed after refactoring:
  
   ```java
  /**
    * When two objects being compared have different classes,
    * they can have different sets of properties.
    * <br/>
    * When both objects have the same class, all changes have PROPERTY_VALUE_CHANGED type.
    */
   public enum PropertyChangeType {
   
       /**
        * When a property of the right object is absent in the left object.
        */
       PROPERTY_ADDED,
   
       /**
        * When a property of the left object is absent in the right object.
        */
       PROPERTY_REMOVED,
   
       /**
        * Regular value change &mdash; when a property is present in both objects.
        */
       PROPERTY_VALUE_CHANGED
   }
   
   ```  

  The new enum can be checked using these four new methods in `PropertyChange`:
  ```java
  public abstract class PropertyChange extends Change {
      ...
      
      public PropertyChangeType getChangeType() {
          return changeType;
      }
  
      public boolean isPropertyAdded() {
          return changeType == PropertyChangeType.PROPERTY_ADDED;
      }
  
      public boolean isPropertyRemoved() {
          return changeType == PropertyChangeType.PROPERTY_REMOVED;
      }
  
      public boolean isPropertyValueChanged() {
          return changeType == PropertyChangeType.PROPERTY_VALUE_CHANGED;
      }
  }
  ```

* [837](https://github.com/javers/javers/pull/837)
 Fixed bug in SQL `JaversRepository` for Oracle and MS SQL databases.

### 5.4.0
released on 2019-05-11

* [625](https://github.com/javers/javers/issues/625)
 Composite-Id is now available in JaVers. Multiple properties can be mapped with `@Id`,
 and the `localId` is constructed as a Map.
 
```groovy
    class Person {
        @Id String name
        @Id String surname
        @Id LocalDate dob
        int data
    }

    def "should support Composite Id assembled from Values"(){
        given:
        def first  = new Person(name: "mad", surname: "kaz", dob: LocalDate.of(2019,01,01), data: 1)
        def second = new Person(name: "mad", surname: "kaz", dob: LocalDate.of(2019,01,01), data: 2)

        when:
        javers.commit("author", first)
        javers.commit("author", second)
        def snapshot = javers.getLatestSnapshot(
                [
                    name: "mad",
                    surname: "kaz",
                    dob: LocalDate.of(2019,01,01)
                ],
                Person).get()

        then:
        snapshot.globalId.value().endsWith("Person/2019,1,1,mad,kaz")
        snapshot.globalId.cdoId == "2019,1,1,mad,kaz"
        snapshot.getPropertyValue("name") == "mad"
        snapshot.getPropertyValue("surname") == "kaz"
        snapshot.getPropertyValue("dob") == LocalDate.of(2019,01,01)
        snapshot.getPropertyValue("data") == 2
        snapshot.changed == ["data"]
    }
```
 
### 5.3.6
released on 2019-04-10

* [820](https://github.com/javers/javers/issues/820)
 Fixed NPE in Levenshtein distance diff algorithm.
 
### 5.3.5
released on 2019-04-08

* [821](https://github.com/javers/javers/issues/821)
 Added basic support for mapping Entity Id-property as ValueObject.
 
### 5.3.4
released on 2019-03-29

* [815](https://github.com/javers/javers/issues/815)
 Fixed `UnsupportedOperationException` thrown by `Sets.xor()` function.

### 5.3.3
released on 2019-03-26

* [798](https://github.com/javers/javers/issues/798)
 Fixed error when inferring Javers type of an Id-property as Value.
 
### 5.3.2
released on 2019-03-20

* [810](https://github.com/javers/javers/issues/810)
 Fixed issue when comparing Sets with nested Value Objects with `@DiffIgnore`.

* [806](https://github.com/javers/javers/issues/806)
 Fixed bug in schema management on MS SQL Server.
 
### 5.3.1
released on 2019-03-16

* [799](https://github.com/javers/javers/issues/799)
 Fixed NPE when passing nulls to `javers.compare()`.

### 5.3.0 
released on 2019-03-16

* [528](https://github.com/javers/javers/issues/528)
 Added support for `@ShallowReference` on Collections and Maps.

### 5.2.6 
released on 2019-03-12

* [801](https://github.com/javers/javers/issues/801),
  [796](https://github.com/javers/javers/issues/796)
  Fixed issues when querying for `anyDomainObject` on Oracle and MS SQL. 
  
### 5.2.5 
released on 2019-03-10

* [795](https://github.com/javers/javers/issues/795)
  Fixed issue when comparing Sets with nested Value Objects.

### 5.2.4 
released on 2019-02-26

* [788](https://github.com/javers/javers/issues/788) 
  Added experimental support for [Amazon DocumentDB](https://aws.amazon.com/documentdb/), 
  a document database compatible with MongoDB.   
  If you are using our [MongoDB Starter](/documentation/spring-boot-integration/), enable 
  DocumentDB flavour in your `application.yml`:
  
```yml
javers:
  documentDbCompatibilityEnabled: true
``` 

### 5.2.2 
released on 2019-02-23

* [789](https://github.com/javers/javers/issues/789) Fixed "error calling Constructor for CustomType"
  when CustomPropertyComparator is registered for Value's parent class.

### 5.2.0 
released on 2019-02-16

* [751](https://github.com/javers/javers/issues/751) New aspect annotation `@JaversAuditableDelete`
  for triggering `commitShallowDelete()` with each method argument. 

* [784](https://github.com/javers/javers/pull/784) Fixed bug in handling `SortedSet`.

* [753](https://github.com/javers/javers/issues/753)
  Fixed `MANAGED_CLASS_MAPPING_ERROR` after refactoring Entity type to Value type.

* [769](https://github.com/javers/javers/issues/769) Fixed NPE in `CustomBigDecimalComparator`.

* [782](https://github.com/javers/javers/issues/782) Fixes NPE after upgrading Javers to 5.1.
  NPE was thrown when committing entities created prior to 5.1.
   
### 5.1.3 
released on 2019-01-25

* [777](https://github.com/javers/javers/pull/777) Fixed bug
  in persisting `commitDateInstant` on modern JVM's where `Instant` has microseconds precision.
  Removed dependency on `javax.annotation.PostConstruct` annotation, which is not available
  on OpenJDK. 

### 5.1.2
released on 2019-01-07

* [765](https://github.com/javers/javers/issues/765) Fixed bug in persisting 
  `commitDateInstant` in SQL database.
  
### 5.1.0
released on 2018-12-30

* [743](https://github.com/javers/javers/issues/743) `commitDateInstant` added to `CommitMetadata`:

```java
/**
 * Commit creation timestamp in UTC.
 * <br/><br/>
 *
 * Since 5.1, commitDateInstant is persisted in JaversRepository
 * to provide reliable chronological ordering, especially when {@link CommitIdGenerator#RANDOM}
 * is used.
 *
 * <br/><br/>
 *
 * Commits persisted by JaVers older then 5.1
 * have commitDateInstant guessed from commitDate and current {@link TimeZone}
 *
 * @since 5.1
 */
public Instant getCommitDateInstant() {
    return commitMetadata.getCommitDateInstant();
}
```

* [761](https://github.com/javers/javers/issues/761) Fixed `DateTimeParseException`
 when deserializing Snapshots of a refactored class.

* [762](https://github.com/javers/javers/pull/762) Fixed Snapshots sorting in MongoRepository when
 `CommitIdGenerator.RANDOM` is used.
 
### 5.0.3
released on 2018-12-23

* [45](https://github.com/polyjdbc/polyjdbc/pull/45) Fixed bug in SQL `SchemaInspector` in `polyjdbc`
 when JaVers’ tables are created in public schema.  

* Added more descriptive message in `NOT_INSTANCE_OF` exception.

### 5.0.1
released on 2018-12-05

* Fixes for `CustomPropertyComparator` combined with `LEVENSHTEIN_DISTANCE` and `AS_SET` algorithms.

### <font color="red">5.0.0</font>
released on 2018-12-01

* JaVers’ Spring integration modules are upgraded to be fully compatible with 
  **Spring 5.1** and **Spring Boot 2.1**.<br/>
  
  If you are using Spring 5.x,
  it’s recommended to use JaVers 5.x. Otherwise you can fall into dependencies version conflict.<br/> 
  
  Current versions of dependencies:

```
springVersion            = 5.1.2.RELEASE
springBootVersion        = 2.1.0.RELEASE
springDataCommonsVersion = 2.1.2.RELEASE
springDataMongoVersion   = 2.1.2.RELEASE
springDataJPAVersion     = 2.1.2.RELEASE
springSecurityVersion    = 5.1.1.RELEASE
mongoDbDriverVersion     = 3.8.2
hibernateVersion         = 5.3.7.Final   
```

  Since now, the last JaVers version compatible with **Spring 4** is 3.14.0.   

* [747](https://github.com/javers/javers/issues/747)
  Two **breaking changes** in `CustomPropertyComparator`. Now, it has to 
  implement `boolean equals(a, b)` method, which is used by JaVers 
  to calculate collection-to-collection diff.
  Return type of `compare(...)` method is changed to `Optional`.
  See updated [examples and doc](/documentation/diff-configuration/#custom-comparators). 
              
```java
public interface CustomPropertyComparator<T, C extends PropertyChange> {
    /**
     * This comparator is called by JaVers to calculate property-to-property diff.
     */
    Optional<C> compare(T left, T right, GlobalId affectedId, Property property);

    /**
     * This comparator is called by JaVers to calculate collection-to-collection diff.
     */
    boolean equals(T a, T b);
}

```  

* [746](https://github.com/javers/javers/issues/746) 
  Added default comparator for raw `Collections`. Previously, raw `Collections` were ignored by JaVers,
  now, they are converted to Lists and then compared as Lists. 
  
* [738](https://github.com/javers/javers/pull/738)
  Added `DBRefUnproxyObjectAccessHook` to support lazy `@DBRef` from Spring Data MongoDB.
  The hook is registered automatically in `javers-spring-boot-starter-mongo`.

### 3.14.0
released on 2018-11-10 

* All SQL queries are rewritten using the new, faster JaVers SQL framework.
  Poly JDBC is no longer used for queries (but is still used to schema management).
  Thanks to that, **performance of JaVers commits with SQL repo is significantly better**,
  especially when committing large object graphs.
     
* Experimental support for DB2 and DB2400 is discontinued.

### 3.12.4
released on 2018-10-27 

* [690](https://github.com/javers/javers/issues/690) Fixed &mdash; missing property in *.yml to set SQL database schema name. 


### 3.12.3
released on 2018-10-25 

* [688](https://github.com/javers/javers/issues/688) Fixed &mdash; missing property in *.yml to set CommitIdGenerator. 

### 3.12.1
released on 2018-10-19 

* [724](https://github.com/javers/javers/issues/724) Fixed issue when deserializing Diff from JSON. 

### 3.12.0
released on 2018-10-19 

* [593](https://github.com/javers/javers/issues/593) Asynchronous commit:

```
CompletableFuture<Commit> commitAsync(String author, Object currentVersion, Executor executor);
```

### 3.11.7
released on 2018-10-11

* [723](https://github.com/javers/javers/issues/723)
Added possibility to load Snapshots even if user's class is removed. 
Prevents JaversException TYPE_NAME_NOT_FOUND.

### 3.11.6
released on 2018-09-29

* [712](https://github.com/javers/javers/issues/712) Fixed issue with
auto-audit aspect for JPA CRUD repositories for entities with Id generated 
by Hibernate (`@GeneratedValue`).

### 3.11.5
released on 2018-09-19

* [717](https://github.com/javers/javers/pull/717) Added index on `global_id` SQL table to speed up
queries by Value Object ID.  

### 3.11.4
released on 2018-08-27

* [705](https://github.com/javers/javers/issues/705) Dependency update. FastClasspathScanner updated to the latest ClassGraph. 

### 3.11.3
released on 2018-08-22
* Fixed JaversException PROPERTY_NOT_FOUND
  reported [here](https://stackoverflow.com/questions/51634751/javersexception-property-not-found-property-in-derived-class-not-found-in-abstr).
  
* Fixed bugs in Maps and Multimaps serialization.   

### 3.11.2
released on 2018-08-14
* [697](https://github.com/javers/javers/issues/697) Fixed issue with Numbers.

### 3.11.1
released on 2018-08-09
* [692](https://github.com/javers/javers/issues/692) Guava issue is finally fixed.

### 3.11.0
released on 2018-08-04

* [511](https://github.com/javers/javers/pull/511)
 Added handling of property type changes in domain classes.
 Now JaVers is able to load a Snapshot from JaversRepository,
 even if property types are different in a current domain class. 
  
* [692](https://github.com/javers/javers/issues/692)
 Fixed bug in javers-core dependencies. Guava is a truly optional dependency.   

### 3.10.2
released on 2018-07-10

* [687](https://github.com/javers/javers/pull/687)
  Additional advices for Spring Data Jpa Aspect.

### 3.10.1
released on 2018-07-07

* [682](https://github.com/javers/javers/issues/682) 
  Fixed JaVers bootstrap error &mdash;
  COMPONENT_NOT_FOUND: JaVers bootstrap error - component of type 'org.javers.core.CommitIdGenerator'

### 3.10.0
released on 2018-06-22

* **Stream API for Shadow queries** &mdash; `javers.findShadowsAndStream()`.
  Using `Stream.skip()` and `Stream.limit()` is the only correct way for paging Shadows
  (see [658](https://github.com/javers/javers/issues/658)).
  See the example in [ShadowStreamExample.java](https://github.com/javers/javers/blob/master/javers-core/src/test/java/org/javers/core/examples/ShadowStreamExample.java).
  
```
Stream<Shadow<Employee>> shadows = javers.findShadowsAndStream(
        QueryBuilder.byInstanceId("Frodo", Employee.class).build());

//then
Employee employeeV5 = shadows.filter(shadow -> shadow.getCommitId().getMajorId() == 5)
       .map(shadow -> shadow.get())
       .findFirst().orElse(null);
```
  

* [650](https://github.com/javers/javers/issues/650)
  `@DiffIgnore` and `@DiffInclude` annotations can mixed now in one class.
  When `@DiffInclude` is used in a class, JaVers ignores `@DiffIgnore` or `@Transient` annotations in that class. 

### 3.9.7
released on 2018-05-17

* [677](https://github.com/javers/javers/issues/677) Added support for `saveAll(Iterable)` from Spring Data 2.x
  
### 3.9.6
released on 2018-05-11

* [676](https://github.com/javers/javers/issues/676) Fixed NPE when comparing
  List of Value Objects containing nulls. 
  
### 3.9.5
released on 2018-05-09

* [669](https://github.com/javers/javers/issues/669) Fixed issue with Value Objects stored in Lists and compared
  using AS_SET algorithm.

### 3.9.4
released on 2018-05-01

* [666](https://github.com/javers/javers/issues/666) Fixed compatibility with Java9 modulepath. 

### 3.9.3
released on 2018-04-26

* [664](https://github.com/javers/javers/issues/664) Fixed commidDate persistence in MySql. 
Column type is changed from `timestamp` to `timestamp(3)` &mdash; milliseconds precision. 

### 3.9.2
released on 2018-04-22

* [660](https://github.com/javers/javers/issues/660) Fixed bug in Shadow query runner.

### 3.9.1
released on 2018-04-19

* [657](https://github.com/javers/javers/issues/657)
  Fixed implementaton of `RANDOM` [`CommitIdGenerator`]({{ site.github_core_main_url }}org/javers/core/CommitIdGenerator.java).
  You can use it in distributed applications:   
  
```java
Javers javers = javers().withCommitIdGenerator(CommitIdGenerator.RANDOM)
                        .build();
```

### 3.9.0
released on 2018-04-11

* New API for processing Changes, convenient for formatting a change log. 
Now you can group changes by commits and by objects. 
See [`Changes.groupByCommit()`]({{ site.github_core_main_url }}org/javers/core/Changes.java).
For example:

```java
Changes changes = javers.findChanges(QueryBuilder.byClass(Employee.class)
        .withNewObjectChanges().build());
     
changes.groupByCommit().forEach(byCommit -> {
  System.out.println("commit " + byCommit.getCommit().getId());
  byCommit.groupByObject().forEach(byObject -> {
    System.out.println("  changes in " + byObject.getGlobalId().value() + " : ");
    byObject.get().forEach(change -> {
      System.out.println("  - " + change);
    });
  });
});
```

* Fixed bug in `queryForChanges()`, which could cause NPE in some corner cases.
Especially, for complex graphs with multiple levels of nested Value Objects.   

### 3.8.5
released on 2018-03-27

* [648](https://github.com/javers/javers/issues/648) Mongo driver upgrade to 3.6.3

```
springVersion=4.3.14.RELEASE
springBootVersion=1.5.10.RELEASE
springDataCommonsVersion=1.13.10.RELEASE
springDataJPAVersion=1.11.10.RELEASE
guavaVersion=23.0
gsonVersion=2.8.2
fastClasspathScannerVersion=2.18.1
jodaVersion=2.9.7
mongoDbDriverVersion=3.6.3
hibernateVersion=5.0.12.Final
polyjdbcVersion=0.7.2
aspectjweaverVersion=1.8.13
```

* Added support for customizing date formats in the Diff pretty print.
See [JaVers Core configuration](/documentation/spring-boot-integration/#javers-configuration-properties).

### 3.8.4
released on 2018-03-04

* [638](https://github.com/javers/javers/issues/638) Fixed NPE in EdgeBuilder.

### 3.8.3
released on 2018-03-02

* [645](https://github.com/javers/javers/issues/645)
Added support for Entity as an Id of another Entity.

### 3.8.2
released on 2018-02-28

* [640](https://github.com/javers/javers/issues/640)
 Added scanning of gettres declared in interfaces. See [this Spec](https://github.com/javers/javers/blob/master/javers-core/src/test/groovy/org/javers/core/cases/Case640InterfaceGettersInheritance.groovy).
 

### 3.8.1
released on 2018-02-25

* [542](https://github.com/javers/javers/issues/542) 
Added possibility to disable SQL schema auto creation. <br/>
The flag `withSchemaManagementEnabled()`
is added to `SqlRepositoryBuilder`. The flag is also available in the
[Spring Boot starter](/documentation/spring-boot-integration/#javers-configuration-properties) for SQL.

### 3.8.0
released on 2018-02-06

* [616](https://github.com/javers/javers/issues/616) New annotation &mdash; `@DiffInclude` &mdash;
 for properties whitelisting. See [property level annotations](/documentation/domain-configuration/#property-level-annotations).

### 3.7.9
released on 2018-01-14

* [558](https://github.com/javers/javers/issues/558) Performance improvement in
Hibernate unproxy hook. Now, ShallowReferences can be created without 
initializing Hibernate proxies.

### 3.7.8
released on 2018-01-05

* [Marvin Diaz](https://github.com/marvindaviddiaz) added 
 [support](https://github.com/javers/javers/pull/624/commits) for DB2 and DB2400 (beta).

* Fixed comparing of complex ID values in `ValueChangeAppender`. 
  Now their `equals()` is not used. 

### 3.7.7
released on 2017-12-20

* [596](https://github.com/javers/javers/issues/596)
  Fixed NullPointerException when commit property value is null (by Sergey Rozhnov).
  
* [519](https://github.com/javers/javers/issues/519) Added index on Entity typeName in MongoDB.

### 3.7.6
released on 2017-12-09

* [614](https://github.com/javers/javers/issues/614) Custom `toString` function.
[Ismael Gomes Costa](https://github.com/ismaelgomescosta)
contributed the method for registering `toString` function for complex `ValueTypes` used as Entity Id.
See javadoc for [`JaversBuilder.registerValueWithCustomToString()`]({{ site.github_core_main_url }}org/javers/core/JaversBuilder.java). 

### 3.7.5
released on 2017-12-01

* **Shadow queries performance optimization**. Less DB queries executed for 
each **Deep+** query.

* Changes in Shadow Scopes. Now, JaVers always loads child ValueObjects owned by selected Entities.
So there is no need to call `QueryBuilder.withChildValueObjects()`.
See javadoc for [`ShadowScope`]({{ site.github_core_main_url }}org/javers/repository/jql/ShadowScope.java). 

* Shadow queries execution statistics logger. Enable it: 

```
    <logger name="org.javers.JQL" level="DEBUG"/>
```      

and you will get detailed logs from query execution, for example: 

```text
DEBUG org.javers.JQL - SHALLOW query: 1 snapshots loaded (entities: 1, valueObjects: 0)
DEBUG org.javers.JQL - DEEP_PLUS query for '...SnapshotEntity/2' at commitId 3.0, 1 snapshot(s) loaded, gaps filled so far: 1
DEBUG org.javers.JQL - warning: object '...SnapshotEntity/3' is outside of the DEEP_PLUS+1 scope, references to this object will be nulled. Increase maxGapsToFill and fill all gaps in your object graph.
DEBUG org.javers.JQL - queryForShadows executed:
JqlQuery {
  IdFilter{ globalId: ...SnapshotEntity/1 }
  QueryParams{ aggregate: true, limit: 100 }
  ShadowScopeDefinition{ shadowScope: DEEP_PLUS, maxGapsToFill: 1 }
  Stats{
    executed in millis: 12
    DB queries: 2
    all snapshots: 2
    SHALLOW snapshots: 1
    DEEP_PLUS snapshots: 1
    gaps filled: 1
    gaps left!: 1
  }
}
```

Statistics are also available in `Stats` object that you can get from
an executed query:
 
```java
Stats stats = jqlQuery.stats();
```

### 3.7.0
released on 2017-11-24

* [605](https://github.com/javers/javers/issues/605) Compare Lists as Sets.
  New List comparing algorithm contributed by [drakin](https://github.com/drakin).
  See [List comparing algorithms](/documentation/diff-configuration/#list-algorithms)

* [601](https://github.com/javers/javers/issues/601)
  Fixed bug in the type mapping algorithm. In this case, an Entity with complex inheritance structure
  was mapped as Value.  

### 3.6.3
released on 2017-11-13

* Changes in Shadow Scopes. **Commit-deep+** is renamed to **Deep+**. 
  See javadoc for [`ShadowScope`]({{ site.github_core_main_url }}org/javers/repository/jql/ShadowScope.java).
  Now, deep+ scope doesn't include commit-deep scope. They are independent scopes.

* [597](https://github.com/javers/javers/issues/597)
  Second fix for MySQL error: Specified key was too long; max key length is 767 bytes.
    
### 3.6.2
released on 2017-11-01

* New `SnapshotType` filter in JQL.
  Allows selecting snapshots by type: `INITIAL`, `UPDATE`, `TERMINAL`. See
  `QueryBuilder.withSnapshotType()`.

* Improved exception handling in `byInstance` query.

### 3.6.1
released on 2017-10-29

* Fix for ValueObject loading in Shadow queries.
See [updated docs of Shadow scopes](/documentation/jql-examples/#shadow-scopes). 

### 3.6.0
released on 2017-10-05

* [431](https://github.com/javers/javers/issues/431)
 Auto-audit aspect also on [JpaRepository.saveAndFlush()](https://docs.spring.io/spring-data/jpa/docs/current/api/org/springframework/data/jpa/repository/JpaRepository.html).
 
<span style="color:red">This task forced a major refactoring</span>.

`Javers-spring` module was split into two parts:
 
* `javers-spring` with general purpose auto-audit aspect and
  auto-audit aspect for Spring Data CrudRepository.
* `javers-spring-jpa` &mdash; a superset of `javers-spring` &mdash; with
   JPA & Hibernate integration, so:
   auto-audit aspect for Spring Data JpaRepository,
   HibernateUnproxyObjectAccessHook, JpaHibernateConnectionProvider,
   and JaversTransactionalDecorator.
   
If you are using <span style="color:red">JaVers with MongoDB</span>, you don't need to change anything.

If you are using <span style="color:red">JaVers with SQL</span> but without Spring Boot,
you need to change the `javers-spring` dependency to `javers-spring-jpa`.
If you are using Spring Boot with our starter (`javers-spring-boot-starter-sql`), 
you don't need to change anything. Our starters always provide the right configuration. 

### 3.5.2
released on 2017-10-05 <br/>

* [574](https://github.com/javers/javers/issues/574)
 Added missing support for `@PropertyName` in Shadows.

### 3.5.1
released on 2017-09-24 <br/>

* Dependencies versions update:

```
springVersion=4.3.11.RELEASE
springBootVersion=1.5.7.RELEASE
guavaVersion=23.0
gsonVersion=2.8.1
fastClasspathScannerVersion=2.4.7
jodaVersion=2.9.7
mongoDbDriverVersion=3.5.0
hibernateVersion=5.0.12.Final
polyjdbcVersion=0.7.1
aspectjweaverVersion=1.8.6
```

### 3.5.0
released on 2017-07-30 <br/>

* [568](https://github.com/javers/javers/issues/568)
 Added the new scope for Shadow queries &mdash; <b>commit-depth+</b>.
 In this scope, JaVers tries to restore an original object graph
 with (possibly) all object references resolved.
 See [Shadow Scopes](/documentation/jql-examples/#shadow-scopes).

### 3.3.5
released on 2017-07-14 <br/>
                       
* [565](https://github.com/javers/javers/issues/565)
 Fixed error when executing query byInstance with HibernateUnproxyObjectAccessHook. 

### 3.3.4
released on 2017-07-04 <br/>
                       
* [560](https://github.com/javers/javers/issues/560)
 Fixed NPE when getting empty list of Shadows.

### 3.3.3
released on 2017-06-29 <br/>
                       
* [548](https://github.com/javers/javers/issues/548)
 Added support for classes generated by Google [@AutoValue](https://github.com/google/auto/tree/master/value).

### 3.3.2
released on 2017-06-25 <br/>
                       
* [546](https://github.com/javers/javers/issues/546)
 Arrays on Value position are now compared using `Arrays.equals()`.

### 3.3.1
released on 2017-06-25 <br/>
                       
* [497](https://github.com/javers/javers/issues/497)
 Fix in PolyJDBC for MsSql, deprecated `TEXT` column type changed to `VARCHAR(MAX)` 

### 3.3.0
released on 2017-06-21 at Devoxx PL, Cracow <br/>

* Added possibility to register
 a [`CustomValueComparator`]({{ site.github_core_main_url }}org/javers/core/diff/custom/CustomValueComparator.java)
 function for comparing ValueTypes
 (it works also for Values stored in Lists, Arrays and Maps).
 Solved issues: [492](https://github.com/javers/javers/issues/492),
                [531](https://github.com/javers/javers/issues/531).
 
 For example, BigDecimals are (by default) ValueTypes
 compared using `BigDecimal.equals()`.
 Now, you can compare them in the smarter way, ignoring trailing zeros:
 
```java 
 javersBuilder.registerValue(BigDecimal.class, (a,b) -> a.compareTo(b) == 0);
```

### 3.2.1
released on 2017-06-12 <br/>

* [32](https://github.com/polyjdbc/polyjdbc/pull/32)
  Fix in PolyJDBC for MySql INSERTS with autoincrement.

### <font color="red">3.2.0</font>
released on 2017-05-26 <br/>

* [133](https://github.com/javers/javers/issues/133) New JQL queries &mdash; **Shadows**. 
  See [Shadow query examples](/documentation/jql-examples#query-for-shadows). 

* [455](https://github.com/javers/javers/issues/455)
 Fixed error in schema creation on MySQL database with non UTF-8 encoding &mdash;
 MySQL error: Specified key was too long; max key length is 767 bytes 

### 3.1.1
released on 2017-05-07 <br/>

* [532](https://github.com/javers/javers/issues/532)
 Added the method to clear sequence allocation in PolyJDBC.
 See JaversSqlRepository<wbr/>evictSequenceAllocationCache().
 
* [539](https://github.com/javers/javers/issues/539)
 Added annotation priorities.
 Now, Javers' annotations have priority over JPA annotations. 

### 3.1.0
released on 2017-03-27 <br/>

* [403](https://github.com/javers/javers/issues/403)
 Added `@PropertyName` annotation.
 Now, property names can be customized which means easier domain classes refactoring.

* [27](https://github.com/polyjdbc/polyjdbc/issues/27)
 Fixed resource leak in PolyJDBC.

### 3.0.5
released on 2017-03-24 <br/>

* [524](https://github.com/javers/javers/pull/524)
 Fixed version conflict between Hibernate and Spring Boot. Hibernate version downgraded 
 to 5.0.11.Final

### 3.0.4
released on 2017-03-14 <br/>

* [505](https://github.com/javers/javers/issues/505)
 Empty commits (with zero snapshots) are no longer persisted.
 
### 3.0.3
released on 2017-03-05 <br/>

* [507](https://github.com/javers/javers/issues/507)
 BigInteger added to the list of well known Value types.

### 3.0.2
released on 2017-03-02 <br/>

* [501](https://github.com/javers/javers/issues/501)
 Fixed exception (Don't know how to extract Class from type)
 for complex class hierarchies with generic type variables.
 
* [499](https://github.com/javers/javers/issues/499) 
 Fixed problem with hash collision for some method names. 

### <font color="red">3.0.0 &mdash; Java 8 release</font>
released on 2017-02-01 <br/>

**We rewrote whole JaVers' code base from Java 7 to 8.**<br/>
  Now, JaVers is lighter, faster, and more friendly for Java 8 users.  
  
**Breaking changes**
  
* All javers-core classes like:
 `Change`, `Commit`, or `CdoSnapshot` now use 
 standard Java 8 types `java.util.Optional` and `java.time.LocalDateTime`.
 
* The old good Joda Time is no longer used in javers-core but still supported in users’ objects.

* JaVers’ `Optional` is removed.
  
* All `@Deprecated` methods in public API are removed.  
  
* **Since 3.0, JaVers is not runnable on Java 7 Runtime.**
  If you still use Java 7, stay with {{site.javers_java7_version}} version,
  which will be maintained for a while, but only for bug fixing.  

Misc 

* All JaVers’ dependencies are bumped to the latest versions:
  
```
gson :                   2.8.0
mongo-java-driver :      3.4.2
picocontainer :          2.15
fast-classpath-scanner : 2.0.13
spring :                 4.3.6.RELEASE
spring-boot :            1.4.4.RELEASE
hibernate :              5.2.7.Final
joda :                   2.9.7 (optional)
guava :                  21.0  (optional)

```  

* SQL Repository schema migration scripts for JaVers 1.x are removed.
  Upgrade from JaVers 1.x to 3.0 is still possible,
  but first run 2.9.x to perform overdue SQL Repository schema migration.

### 3.0.0-RC
released on 2017-01-28 <br/>

### 2.9.2 &mdash; the last version runnable on Java 7 Runtime
released on 2017-01-25 <br/>

* [494](https://github.com/javers/javers/issues/494)
 Fixed bug in MongoRepository introduced in 2.9.1 (IllegalArgumentException for Boolean JsonPrimitive).

### 2.9.1
released on 2017-01-17 <br/>

* [489](https://github.com/javers/javers/issues/489)
 MongoRepository performance optimization.

### 2.9.0
released on 2017-01-14 <br/>

* [#132](https://github.com/javers/javers/issues/132)
 Implemented support for Guava's Multiset and Multimap.

### 2.8.2
released on 2017-01-03 <br/>

* [#485](https://github.com/javers/javers/pull/485)
 Fixed MySQLSyntaxErrorException: Specified key was too long; max key length is 767 bytes
 when creating indexes on MySQL. 

### 2.8.1
released on 2016-12-13 <br/>

* [#475](https://github.com/javers/javers/issues/475)
 Fixed concurrency issue in SQL sequence generator resulting in
 SequenceLimitReachedException: [SEQUENCE_LIMIT_REACHED]

### 2.8.0
released on 2016-12-09 <br/>

* [#476](https://github.com/javers/javers/issues/476)
  Added support in `javers-spring` for multiple Spring Transaction Managers. <br/>
  Since now, `transactionManager` bean should be explicitly provided 
  when configuring `javers` bean:
  
```java
    @Bean
    public Javers javers(PlatformTransactionManager txManager) {
        JaversSqlRepository sqlRepository = SqlRepositoryBuilder
                .sqlRepository()
                .withConnectionProvider(jpaConnectionProvider())
                .withDialect(DialectName.H2)
                .build();

        return TransactionalJaversBuilder
                .javers()
                .withTxManager(txManager)
                .withObjectAccessHook(new HibernateUnproxyObjectAccessHook())
                .registerJaversRepository(sqlRepository)
                .build();
    }
```

  See full example of [Spring configuration](/documentation/spring-integration#spring-jpa-example).
  

* [#461](https://github.com/javers/javers/issues/461)
  Fix for `CANT_DELETE_OBJECT_NOT_FOUND` excepting throw from 
  `@JaversSpringDataAuditable` aspect when deleted object not exists in JaversRepository. 

### 2.7.2
released on 2016-11-29 <br/>

* [#467](https://github.com/javers/javers/issues/467)
  Fixed bug in GlobalId PK cache in SQl Repository.
  Now, when Spring Transaction Manager rolls back a transaction, 
  the cache is automatically evicted.

* [#462](https://github.com/javers/javers/issues/462)
  Fixed problem with commit property column size in SQL databases. Max length increased from 200 to 600
  characters.

### 2.7.1
released on 2016-11-17 <br/>

* [#457](https://github.com/javers/javers/issues/457)
  Fixed problem with Bean Mapping Style due to Type Erasure.  

### 2.7.0
released on 2016-11-10 <br/>

* [#452](https://github.com/javers/javers/pull/452)
 New `@IgnoreDeclaredProperties` annotation, 
 see [class annotations](/documentation/domain-configuration#class-level-annotations).
 
### 2.6.0
released on 2016-10-30 <br/>

* [#411](https://github.com/javers/javers/issues/411)
 New commitId generator for distributed applications.
 Now you can use cluster-friendly `CommitIdGenerator#RANDOM`,
 see [`JaversBuilder.withCommitIdGenerator()`]({{ site.github_core_main_url }}org/javers/core/JaversBuilder.java)
 
* [#209](https://github.com/javers/javers/issues/209) 
 Added multi-class query &mdash; `QueryBuilder.byClass(Class... requiredClasses)`.
       
* [#435](https://github.com/javers/javers/issues/435)
 Added flags for deactivating auto-audit aspects
 in Spring Boot starters.
       
```
javers:
  auditableAspectEnabled: false
  springDataAuditableRepositoryAspectEnabled: false
```

### 2.5.0
released on 2016-10-26 <br/>

* [#412](https://github.com/javers/javers/issues/412)
  `@ShallowReference` annotation can now be used for properties.

* Empty snapshots for `@ShallowReference` Entities are no longer created.

* [#443](https://github.com/javers/javers/pull/443)
  Fix for Gson stackoverflow exception when using complex Value types (with circular references).

### 2.4.1
released on 2016-10-18 <br/>

* [#441](https://github.com/javers/javers/issues/441) UUID added to list of well known ValueTypes.

### 2.4.0
released on 2016-10-12 <br/>

* [#398](https://github.com/javers/javers/pull/398)
 [Ian Agius](https://github.com/ianagius) contributed a schema support for SQL databases.

### 2.3.0
released on 2016-09-21 <br/>

* [#263](https://github.com/javers/javers/issues/263) 
 `@TypeName` annotation scanner implemented.
  Now you can easily register your classes with the `@TypeName` annotation
  in order to use them in all kinds of JQL queries<br/>
  (without getting TYPE_NAME_NOT_FOUND exception). See
  `JaversBuilder.withPackagesToScan(String packagesToScan)`.

### 2.2.2
released on 2016-09-09 <br/>

* [#430](https://github.com/javers/javers/pull/430)
 Added `@ConditionalOnMissingBean` on javers bean.

### 2.2.1
released on 2016-09-06 <br/>

* [#417](https://github.com/javers/javers/issues/417)
  Fixed dependency management in `javers-spring`.
  Now `spring-data-commons` dependency is optional
  and should be on an application's classpath only when you are using the `@JaversSpringDataAuditable` annotation.
  <br/>
  The aspect class `JaversAuditableRepositoryAspect` was removed and split into two aspects:
  `JaversAuditableAspect` and `JaversSpringDataAuditableRepositoryAspect`.
  <br/>
  First one should be enabled when you are using `@JaversAuditable`.
  Second one should be enabled when you are using `@JaversSpringDataAuditable`.
  <br/>
  If you are using `javers-spring-boot-starter-*`,
  both aspects are enabled by default so you don’t have to change anything.
  <br/>
  See [auto-audit aspects documentaton](/documentation/spring-integration#auto-audit-aspect).

* [#425](https://github.com/javers/javers/pull/425)
  Fixed some bugs in ShallowReference type handling.

### 2.1.2
released on 2016-08-28 <br/>

* [#416](https://github.com/javers/javers/issues/416)
Added map key dot replacement in MongoRepository.

* [#415](https://github.com/javers/javers/pull/415)
Key in `TypeMapperState.mappedTypes` changed from `Type` to `Type.toString()`.

### 2.1.1
released on 2016-07-30 <br/>

* [#395](https://github.com/javers/javers/issues/395)
Spring Boot version bumped to 1.4.0-RELEASE, fixed MongoDB Driver version conflict
between JaVers and spring-data-mongodb.

### 2.1.0
released on 2016-07-28 <br/>

* [#220](https://github.com/javers/javers/pull/220) New aggregate filter in JQL.
Now child ValueObjects can be selected when querying for Entity changes.
See [childValueObjects filter example](/documentation/jql-examples#child-value-objects-filter).

* [#408](https://github.com/javers/javers/pull/408)
Added equals() and hashCode() in ContainerElementChange and EntryChange classes.

### 2.0.4
released on 2016-07-23 <br/>

* [#407](https://github.com/javers/javers/pull/407)
Fixed bug that causes PropertyChange.equals() to always return false.

* [#394](https://github.com/javers/javers/issues/394)
Error message enhancement.

### 2.0.3
released on 2016-06-29 <br/>

* [#396](https://github.com/javers/javers/issues/396)
Fixed javers-spring integration problem:
cannot access its superclass org.javers.spring.jpa.<wbr/>JaversTransactionalDecorator.

### 2.0.2
released on 2016-06-17 <br/>

* [#388](https://github.com/javers/javers/issues/388) Fixed ORA-00972 when creating the JaVers schema in Oracle 12c


### 2.0.1
released on 2016-06-15 <br/>

* [#384](https://github.com/javers/javers/issues/384) Value-based equals() and hashCode() implemented in concrete Change types
* [#380](https://github.com/javers/javers/issues/380) Fixed CLASS_EXTRACTION_ERROR for non-concrete array types (like T[])


### <font color="red">2.0.0</font>
released on 2016-06-09 <br/>

JaVers 2.0 comes with major improvements and new features in JQL.

**Unified semantics of changes and snapshot queries** <br/>
In JaVers 2.0, change queries work in the same way as snapshot queries
and change queries accept all filters.

For example, in JaVers 1.x, this change query:

```
javers.findChanges(QueryBuilder.byInstanceId(Person.class,1).withVersion(5).build());
```

returns empty list, which is not very useful.

In JaVers 2.0 this query returns changes introduced by the selected snapshot,
so changes between versions 4 and 5 of a given object.

JaVers implements change queries on the top of snapshot queries.
Change sets are recalculated as a difference between subsequent pairs of snapshots fetched from
a JaversRepository.
In 1.x, only explicitly selected snapshots are involved in the recalculation algorithm.
In 2.0, for each snapshot selected by a user query, JaVers implicitly fetches *previous* snapshot (if needed).
Thanks to that, change queries are far more useful and they work as you could expect.

**New features**<br/>

* New query for any domain object.
See [any domain object query example](/documentation/jql-examples#any-domain-object-query).

* [#334](https://github.com/javers/javers/issues/334)
New JQL `author()` filter.
See [author filter example](/documentation/jql-examples#author-filter).

* [#305](https://github.com/javers/javers/issues/305)
New JQL `commitProperty()` filter.
See [commit property filter example](/documentation/jql-examples#commit-property-filter).

* [#375](https://github.com/javers/javers/issues/375) Added support for commit properties in auto-audit aspect.
See [CommitPropertiesProvider](/documentation/spring-integration#commit-properties-provider-bean).

**SQL Schema migration**<br/>

JaVers 2.0 comes with the new database schema for SQL repository:

* table `jv_cdo_class` is no longer used
* new column `jv_global_id.type_name`
* new column `jv_snapshot.managed_name`
* new table `jv_commit_property`

JaVers automatically launches a data migration script when old schema is detected.
Data from `jv_cdo_class` are copied to new columns (`jv_global_id.type_name` and `jv_snapshot.managed_name`).
It should take a few seconds for medium size tables but for very large tables it could be time consuming.

**Breaking changes**<br/>
The only one breaking change is new semantics of changes query which is actually an improvement.

If you are using SQL repository, and your `jv_snapshot` table is large (millions of records),
run JaVers 2.0 on your test environment for the first time and check if data migrations is done correctly.

### 1.6.7
released on 2016-05-06 <br/>

* [#368](https://github.com/javers/javers/pull/368)
Improvements in Spring Boot starters. `SpringSecurityAuthorProvider` bean
is created by default when SpringSecurity is detected on classpath.

### 1.6.4
released on 2016-04-26 <br/>

* [#362](https://github.com/javers/javers/issues/362)
Default behaviour for non-parametrized Collections instead of throwing
JaversException: GENERIC_TYPE_NOT_PARAMETRIZED.

### 1.6.3
released on 2016-04-17 <br/>

* [#361](https://github.com/javers/javers/issues/361)
Fixed bug in schema migration for MsSql Server.

### 1.6.2
released on 2016-04-13 <br/>

* [#355](https://github.com/javers/javers/issues/355)
Fixed exception handling in JaversAuditableRepositoryAspect.

* [#216](https://github.com/javers/javers/issues/216)
JQL - added basic support for nested ValuObjects queries.

### 1.6.1
released on 2016-04-12 <br/>

* [#353](https://github.com/javers/javers/issues/353)
Fixed misleading error message for raw Collections fields.

* [#18](https://github.com/polyjdbc/polyjdbc/pull/18)
Fixed resource leak in PolyJDBC, resulting in ORA-01000: maximum open cursors exceeded (Oracle).

### 1.6.0
released on 2016-03-16 <br/>

* [#191](https://github.com/javers/javers/issues/191)
Added support for sets of ValueObjects, SET_OF_VO_DIFF_NOT_IMPLEMENTED exception should
not appear anymore.

### 1.5.1
released on 2016-03-04 <br/>

* [#344](https://github.com/javers/javers/issues/344)
Fixed bug in Spring Boot starter for SQL. Dialect autodetection now works properly.

### 1.5.0
released on 2016-02-28 <br/>

* New JaVers Spring Boot starter for SQL and Spring Data
  &mdash; `javers-spring-boot-starter-sql`.
  See [Spring Boot integration](/documentation/spring-boot-integration).

* Starting from this version we use [SemVer](http://semver.org/) scheme for JaVers version numbers.

### 1.4.12
released on 2016-02-25 <br/>

* [#341](https://github.com/javers/javers/issues/341)
Fixed bug TyeMapper &mdash; infinite loop for certain Type cycles in user classes.

### 1.4.11
released on 2016-02-12 <br/>

* [#333](https://github.com/javers/javers/issues/333)
GroovyObjects support. Now JaVers can be used in Groovy applications.
See [Groovy diff example](/documentation/diff-examples#groovy-diff-example).

* `@DiffIgnore` can be used on class level
(for example, GroovyObjects support is implemented by
ignoring all properties with `groovy.lang.MetaClass` type).
See [class annotations](/documentation/domain-configuration#class-level-annotations).

* [#211](https://github.com/javers/javers/issues/211)
New annotation `@ShallowReference` added.
It can be used as the less radical alternative to `@DiffIgnore`.
See [ignoring things](/documentation/domain-configuration#ignoring-things).

### 1.4.10
released on 2016-02-02 <br/>

* [#325](https://github.com/javers/javers/issues/325)
Fixed bug in persisting commitDate in SQL repository.

* [#249](https://github.com/javers/javers/issues/249)
Fixed bug in JSON deserialization of Id property with Type tokens.

* [#192](https://github.com/javers/javers/issues/192)
Added support for well-known Java util types: `UUID`, `File` and `Currency`.

* [#16](https://github.com/polyjdbc/polyjdbc/issues/16)
Fixed bug in PolyJDBC sequence generating algorithm.

### 1.4.7
released on 2016-01-29 <br/>

* [#322](https://github.com/javers/javers/issues/322)
New JQL `withVersion()` filter for snapshot queries.
See [Snapshot version filter example](/documentation/jql-examples#version-filter).


### 1.4.5
released on 2016-01-25 <br/>

* [#309](https://github.com/javers/javers/issues/309)
New JQL `withCommitId()` filter for snapshot queries.
See [CommitId filter example](/documentation/jql-examples#commit-id-filter).

### 1.4.4
released on 2016-01-20 <br/>

* [#286](https://github.com/javers/javers/issues/286)
  New properties in [`ReferenceChange`]({{ site.github_core_main_url }}org/javers/core/diff/changetype/ReferenceChange.java): 
  `getLeftObject()` and `getRightObject()`.

* [#294](https://github.com/javers/javers/pull/294)
  Added version number to Snapshot metadata:
  [`CdoSnapshot.getVersion()`]({{ site.github_core_main_url }}org/javers/core/metamodel/object/CdoSnapshot.java).

  <font color="red">Warning!</font>
  All snapshots persisted in JaversRepository before release  1.4.4 have version 0.
  If it isn't OK for you, run DB update manually.

  For SQL database:

  ```sql
  UPDATE jv_snapshot s SET version = (
  SELECT COUNT(*) + 1 FROM jv_snapshot s2
  WHERE s.global_id_fk = s2.global_id_fk and s2.snapshot_pk < s.snapshot_pk)
  ```

### 1.4.3
released on 2016-01-18 <br/>

* [#179](https://github.com/javers/javers/issues/179)
New JQL `skip()` filter, useful for pagination.
See [Skip filter example](/documentation/jql-examples#skip-filter).

### 1.4.2
released on 2016-01-15 <br/>

* [#243](https://github.com/javers/javers/issues/243) New JQL filters by createDate `from()` and `to()`.
  See [CommitDate filter example](/documentation/jql-examples#commit-date-filter).

### 1.4.1
released on 2016-01-08 <br/>

* New JaVers module &mdash; `javers-spring-boot-starter-mongo`.
  See [Spring Boot integration](/documentation/spring-boot-integration).

### 1.4.0
released on 2015-12-18 <br/>

* Added @TypeName annotation and support for domain classes refactoring,
  see
  [Entity refactoring](/documentation/jql-examples#entity-refactoring) example.
  Fixed issues:
  [#178](https://github.com/javers/javers/issues/178),
  [#232](https://github.com/javers/javers/issues/232).
* [#192](https://github.com/javers/javers/issues/192)
  Fixed bug in persisting large numbers in MongoDB.
* [#188](https://github.com/javers/javers/pull/188) Diff is now `Serializable`.

**Breaking changes:**

* Most of `@Deprecated` API removed.
* Slight API changes in few places.
* `GlobalId` is now decoupled from `ManagedType`,
  reference from globalId to concrete managedType is replaced with `typeName` String field.
* `PropertyChange` is now decoupled from `Property`,
  reference from propertyChange to concrete property is replaced with `propertyName` String field.
* Visibility of `ManagedClass` is reduced to `package private`.

### 1.3.22
released on 2015-11-27 <br/>

* [#250](https://github.com/javers/javers/pull/250)
  Added missing mapping for `CharSequence`.

### 1.3.21
released on 2015-11-13 <br/>

* [#247](https://github.com/javers/javers/pull/247)
  Fixed bug while querying for a ValueObject stored as a Map value.

### 1.3.20
released on 2015-11-08 <br/>

* [#177](https://github.com/javers/javers/pull/177)
  Added long-awaited `javers.compareCollections()` feature.
  See [compare top-level collections](/documentation/diff-examples#compare-collections) example.

* [#240](https://github.com/javers/javers/pull/240)
  Fixed NPE in `LevenshteinListChangeAppender`.

### 1.3.18
released on 2015-11-04 <br/>

* [#244](https://github.com/javers/javers/pull/244)
 Added support for upper-bounded wildcard types, like `List<? extends Something>`.
 Contributed by [dbevacqua](https://github.com/dbevacqua).

### 1.3.17
released on 2015-10-17 <br/>

* [#224](https://github.com/javers/javers/issues/224)
 Fixed bug in `org.javers.common.collections.Optional.equals()`
 which caused strange ClassCastException.

### 1.3.16
released on 2015-10-14 <br/>

* [#221](https://github.com/javers/javers/issues/221)
 Fixed `JaversException.CANT_SAVE_ALREADY_PERSISTED_COMMIT` thrown when concurrent writes
 happened to hit JaversSqlRepository.

### 1.3.15
released on 2015-10-13 <br/>

* Fixed Java 7 compatibility problem introduced in the previous version.

### 1.3.14
released on 2015-10-13 <br/>

* [#218](https://github.com/javers/javers/issues/218)
 Fixed concurrency issue in TypeMapper which caused ClassCastExceptions, i.e.:
 java.lang.ClassCastException: com.example.MyObject cannot be cast to org.javers.core.metamodel.object.<wbr/>GlobalId

### 1.3.13
released on 2015-10-09 <br/>

* [#207](https://github.com/javers/javers/issues/207)
 Fixed bug in serialization ValueObject arrays.
 Fixed bug in comparing deserialized primitive arrays.

### 1.3.12
released on 2015-10-03 <br/>

* [#208](https://github.com/javers/javers/issues/208)
 Added support for legacy date types: `java.util.Date`, `java.sql.Date`, `java.sql.Timestamp` and `java.sql.Time`.
 Added milliseconds to JSON datetime format.
 All local datetimes are now serialized using ISO format `yyyy-MM-dd'T'HH:mm:ss.SSS`.

### 1.3.11
released on 2015-10-01 <br/>

* [#213](https://github.com/javers/javers/issues/213)
 Fixed bug in calculating changed properties list in `CdoSnapshot.getChanged()`
 for nullified values.

### 1.3.10
released on 2015-09-30 <br/>

* [#206](https://github.com/javers/javers/issues/206)
 Fixed NPE when reading ValueObject changes from SQL repository.
 It was caused by error in serializing ValueObjectId to JSON.

### 1.3.9
released on 2015-09-24 <br/>

* [#205](https://github.com/javers/javers/issues/205)
 Fixed `AFFECTED_CDO_IS_NOT_AVAILABLE JaVers runtime error` when serializing `Changes` to JSON using Jackson.

### 1.3.8
released on 2015-09-21 <br/>

* [#126](https://github.com/javers/javers/issues/126)
 Added support for Java 8 `java.util.Optional` and types from Java 8 Date and Time API
 (like `java.time.LocalDateTime`).
 JaVers can still run on JDK 7.
* [#197](https://github.com/javers/javers/issues/197)
 Added JSON prettyPrint switch &mdash; `JaversBuilder.withPrettyPrint()`
* [#199](https://github.com/javers/javers/issues/199)
Added support for comparing top-level Arrays, i.e.:
`javers.compare(new int[]{1}, new int[]{1,2})`.
Contributed by [Derek Miller](https://github.com/dmmiller612).

### 1.3.5
released on 2015-09-15 <br/>

* [#195](https://github.com/javers/javers/issues/195)
 Added support for JPA @EmbeddedId annotation.

### 1.3.4
released on 2015-08-24 <br/>

* [#190](https://github.com/javers/javers/issues/190)
 Fixed bug in ManagedClassFactory, Id property can be registered even if it has @Transient annotation.

### 1.3.3
released on 2015-08-12 <br/>

* Javers-hibernate module merged to javers-spring.
* [#186](https://github.com/javers/javers/issues/186)
  Fixed another concurrency issue in CommitSequenceGenerator.

### 1.3.2
released on 2015-08-09 <br/>

* [#186](https://github.com/javers/javers/issues/186) fixed concurrency issue in CommitSequenceGenerator

### 1.3.1
released on 2015-08-03 <br/>

* [#182](https://github.com/javers/javers/issues/182) fixed ConcurrentModificationException in TypeMapper

### 1.3.0
released on 2015-07-17 <br/>

* [#100](https://github.com/javers/javers/issues/100) MS SQL support in JaversSQLRepository
* Oracle support in JaversSQLRepository

### 1.2.11
released on 2015-06-30<br/>

* Added `On Access Hook`
* [#172](https://github.com/javers/javers/issues/91) Hibernate support enabled using `On Access Hook` feature

### 1.2.10
released on 2015-06-12<br/>

* [#172](https://github.com/javers/javers/issues/172) Fixed bug when registering more than one CustomPropertyComparator
* [#167](https://github.com/javers/javers/issues/167) Fixed bug in Levenshtein algorithm (comparing lists of Entities)

### 1.2.9
released on 2015-06-10<br/>

* Pretty-print feature: `javers.getTypeMapping(Clazz.class).prettyPrint()` describes given user's class in the context of JaVers domain model mapping.

### 1.2.8
released on 2015-05-31<br/>

* [#142](https://github.com/javers/javers/issues/142)
  Fixed bug when mapping Entity hierarchies with custom idProperty.

### 1.2.7
released on 2015-05-29<br/>

* Fixed problem with build 1.2.6, which wasn't built from the master branch

### 1.2.6
released on 2015-05-26<br/>

* [#157](https://github.com/javers/javers/issues/157)
  Fixed JsonIOExcpetion when trying to deserialize property with nested generic type.
  Contributed  by [Dieler](https://github.com/Dieler).

### 1.2.5
released on 2015-05-24<br/>

* [#146](https://github.com/javers/javers/issues/146)
  [#156](https://github.com/javers/javers/issues/156)
  MongoDB Java Driver updated to 3.0. Thanks to that, JaVers is compatible with MongoDB versions: 2.4, 2.6 and 3.0.

### 1.2.1
released on 2015-05-18<br/>

* [#127](https://github.com/javers/javers/issues/127)
  Implemented tolerant comparing strategy for ValueObjects when one has more properties than another.
  For example, now you can compare `Bicycle` with `Mountenbike extends Bicycle`.

### 1.2.0 JQL
released on 2015-04-20<br/>

* [#36](https://github.com/javers/javers/issues/36) Javers Query Language.
  New fluent API for querying JaversRepository.
  New query types: by class, by property and more, See [JQL examples](/documentation/jql-examples).
* [#98](https://github.com/javers/javers/issues/98) Track changes in collection. Tracking VO changes while looking at master Entity.
* [#118](https://github.com/javers/javers/issues/118) API to get change history for a given property.
* [#128](https://github.com/javers/javers/issues/128) Changes of a set of entities.
* [#129](https://github.com/javers/javers/issues/129) Lists: newObject and ValueChange?

### 1.1.1
released on 2015-03-17<br/>

* [#97](https://github.com/javers/javers/issues/97) Levenshtein distance algorithm for smart list compare.
  Contributed by [Kornel Kiełczewski](https://github.com/Kornel).

### 1.1.0
released on 2015-03-13<br/>

* [#67](https://github.com/javers/javers/issues/67) JaversSQLRepository with support for MySQL, PostgreSQL and H2.
* [#89](https://github.com/javers/javers/issues/89) Spring JPA Transaction Manager integration for Hibernate.

### 1.0.7
released on 2015-02-25

* [#47](https://github.com/javers/javers/issues/47)
  Spring integration. Added `@JaversAuditable` aspect for auto-committing
  changed done in Repositories. <br/>
  [gessnerfl](https://github.com/gessnerfl) contributed `@JaversSpringDataAuditable`,
  which gives a support for Spring Data Repositories.

### 1.0.6
released on 2015-02-10

* [#94](https://github.com/javers/javers/issues/94)
  Specifying ignored properties without annotations.
  <br/>Reported by [Chuck May](https://github.com/ctmay4).

### 1.0.5
released on 2015-02-01

* [#76](https://github.com/javers/javers/issues/76)
  AddedSupport for nested generic types like `List<List<String>>` or `List<ThreadLocal<String>>`.
  Reported by [Chuck May](https://github.com/ctmay4)
* Fixed NPE in MongoRepository.

### 1.0.4
released on 2015-01-20

* [#80](https://github.com/javers/javers/issues/80)
  Added custom comparators support.
  This allows you to register comparators for non-standard collections like Guava Multimap.

### 1.0.3
released on 2015-01-12

* [#47](https://github.com/javers/javers/issues/47)
  Spring integration. Added `@JaversAuditable` annotation for repository methods.

* [#77](https://github.com/javers/javers/issues/77)
  Added missing feature in Generics support.
  <br/>Reported by [Bryan Hunt](https://github.com/binarytemple).

* [#71](https://github.com/javers/javers/issues/71)
  Tracking a top-level object deletion.
  <br/>Reported by [Chuck May](https://github.com/ctmay4).

### 1.0.2
released on 2015-01-08

* [#78](https://github.com/javers/javers/issues/78)
  NullPointerException at ReflectionUtil.getAllFields() when using interface as a variable type.

### 1.0.1
released on 2015-01-03

* [#73](https://github.com/javers/javers/issues/73) Listing newObject event on change history.
  <br/>Reported by [Chuck May](https://github.com/ctmay4).


### 1.0.0
released on 2014-12-25

* Production-ready release with stable API.
