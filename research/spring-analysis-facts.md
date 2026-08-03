# Spring analysis facts and limitations

Status: research conclusion for [issue #3](https://github.com/Nihad74/AI-Diff-Viewer/issues/3)  
Research date: 2026-08-03  
Confidence: **high** for the classification framework and conventional annotation-driven cases; **medium** for exact coverage across unpinned Spring, Java, build-tool, and database versions.

## Decision summary

For the agreed product boundary, static analysis can report **declarations and resolved source relationships** as facts when all required sources, generated sources, dependencies, compiler settings, and literal configuration inputs are available. It can also report a narrower set of Spring facts: literal MVC mappings, bean candidates and qualifiers, declared security and transaction metadata, repository domain types and statically parseable queries, entity mapping metadata, migration operations, and explicit test references.

It must not turn those declarations into unconditional runtime claims. Effective bean selection, proxy interception, authorization outcomes, transaction boundaries, SQL issued, schema state, and exercised test coverage depend on runtime context or dynamic behavior. An HTTP-to-persistence path is therefore deterministic only as a **static source path under stated assumptions**; “this request reaches this table/query at runtime” generally requires runtime evidence.

This asset does not select an analysis foundation. It establishes the evidence classes and constraints that a later support contract must use.

## Scope

Included:

- conventional single-repository Spring Boot REST services;
- Java and Spring MVC;
- annotation-driven Spring bean wiring;
- Spring Security method annotations;
- imperative Spring transactions;
- Spring Data JPA repositories and JPA entities;
- relational schema migrations using Liquibase or Flyway;
- JUnit/Spring Boot/MockMvc-style tests.

Explicit non-goals:

- WebFlux, Batch, messaging, and cross-repository flows;
- proving production database contents, request identity, external policy decisions, or deployed configuration;
- executing application code as part of a claim labelled “static fact.”

## Reliability vocabulary

| Class | Meaning | Permitted presentation |
|---|---|---|
| **D — deterministic static fact** | Directly present in, or uniquely resolvable from, the analyzed inputs under Java/Spring rules. | “Declares,” “resolves to,” or “contains,” with source location and input assumptions. |
| **C — conditional fact** | Deterministic only after explicit assumptions are satisfied, such as a complete classpath, active profile, resolved property set, unique bean candidate, or selected migration context. | “Resolves to X if A, B, and C.” Never suppress the conditions. |
| **H — heuristic** | A useful candidate or possible relationship produced by call-graph, naming, parsing, or convention-based reasoning, but not uniquely proved. | “May reach,” “candidate,” or “possible.” Include why confidence is limited. |
| **R — runtime evidence required** | Depends on runtime values, framework state, proxy behavior, database dialect/state, reflection, or executed control flow. | Do not claim statically. Link runtime evidence if it later exists. |

A relationship inherits the weakest class of every edge in its chain. A controller-to-repository path containing one heuristic edge is heuristic; a path containing a runtime-only edge cannot be promoted by otherwise deterministic edges.

## Fact-by-fact reliability matrix

### Java symbols and calls

| Proposed fact | Class | What can be asserted | Failure mechanisms and boundary |
|---|---:|---|---|
| A Java type, method, field, annotation, or source location is declared | D | Exact declaration and syntax in a successfully parsed compilation unit. | Generated sources absent from the analyzed inputs, preprocessing, unsupported language level, or parse errors make the input incomplete. |
| A name or method invocation has a compile-time declaration | D/C | D when compiler-equivalent binding succeeds; C when it depends on a complete source path, generated source set, dependency classpath, module path, language level, and compiler options. Eclipse JDT requires binding resolution to be requested and describes recovery for missing types; Spoon returns `null` declarations in no-classpath mode. [JDT AST/bindings](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.isv/guide/jdt_api_manip.htm) [Spoon resolution modes](https://github.com/INRIA/spoon/blob/master/doc/launcher.md#resolution-of-elements-and-classpath) | Missing or wrong dependency versions, annotation-generated types, Lombok or other compiler plugins, split packages, and build profiles can change or prevent resolution. A recovered/guessed binding is not D. |
| A static, private, final, constructor, or `super` call resolves to a specific declared target | D/C | The compile-time target is a fact when binding is complete. | The target body may still invoke dynamic code; bytecode weaving or agents can alter behavior after compilation. |
| A virtual/interface call invokes one concrete implementation | H/R | The statically selected declaration is D; a set of compatible overrides may be H. CodeQL explicitly distinguishes `getCallee` from possible runtime overrides via `polyCalls`. [CodeQL call graph](https://codeql.github.com/docs/codeql-language-guides/navigating-the-call-graph/) | Actual dispatch depends on the receiver object. Dependency injection, factories, proxies, subclassing, and deserialization can determine its runtime class. |
| A method is unused because no static caller exists | H | At most, no modeled static/poly-call edge was found. | JUnit and framework callbacks are invoked indirectly; reflection is “in general very hard to identify,” according to CodeQL’s Java call-graph guidance. [CodeQL reflection limitation](https://codeql.github.com/docs/codeql-language-guides/navigating-the-call-graph/#example-finding-unused-methods) |
| A reflective, method-handle, JNI, script, proxy, or dynamically loaded call reaches a target | R, occasionally C | C only for narrowly modeled constant cases such as an exact class/method string and known API semantics. | Computed strings, custom class loaders, `ServiceLoader`, native code, bytecode generation, agents, and runtime proxies require runtime evidence. |

### Spring MVC and bean wiring

| Proposed fact | Class | What can be asserted | Failure mechanisms and boundary |
|---|---:|---|---|
| A controller method declares a literal MVC request mapping | D | Literal class- and method-level paths, HTTP methods, params, headers, consumes, and produces conditions can be combined according to documented MVC rules. Composed annotations must be expanded. [Spring MVC request mapping](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html) | Multiple mappings on the same element are not additive; custom meta-annotations must be resolved. Pattern precedence means a declaration alone does not prove that it wins for a concrete request. |
| A concrete request is handled by one method | C/R | C only with the complete handler set, path-matching configuration, content negotiation, servlet context path, and resolved mapping values. | `${...}` placeholders can come from local, system, environment, or other property sources; `#{...}` SpEL and programmatic `registerMapping` are supported; custom `RequestCondition` logic can be installed. Those cases are R unless all inputs/logic are safely modeled. [Spring MVC dynamic mappings](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html#mvc-ann-requestmapping-registration) |
| A component or `@Bean` method is a bean candidate | D/C | Its declared stereotype/producer metadata is D. Inclusion is C on component-scan roots, imports, exclusions, profiles, and conditions. Spring supports composed/meta-annotations for component roles. [Spring classpath scanning](https://docs.spring.io/spring-framework/reference/core/beans/classpath-scanning.html) | `@Conditional`, `@Profile`, auto-configuration, registrars, XML, parent contexts, `FactoryBean`, and programmatic registration can add, replace, or omit beans. |
| One injection point is wired to one bean | C | Can be a conditional fact when the complete candidate set is known and type, `@Qualifier`, `@Primary`, `@Fallback`, bean-name fallback, generics, and collection semantics yield one result. [Spring qualifier semantics](https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/autowired-qualifiers.html) | Active profiles/properties, bean overriding, runtime registrars, optional/provider/collection injection, custom `AutowireCandidateResolver`, and test configuration can change the result. A Java interface call plus a guessed implementation name is H, not a wiring fact. |
| An injected object’s runtime class is the declared implementation | R | The target bean definition may be C. | JDK/CGLIB proxies, scoped proxies, decorators, AOP advisors, and `FactoryBean#getObject()` mean runtime identity can differ from the target definition. |

### Security

| Proposed fact | Class | What can be asserted | Failure mechanisms and boundary |
|---|---:|---|---|
| A method/class/interface declares `@PreAuthorize`, `@PostAuthorize`, `@PreFilter`, `@PostFilter`, `@Secured`, JSR-250, or a resolvable meta-annotation | D | Annotation location, literal attributes, inheritance/meta-annotation relationships, and whether enabling metadata is declared in analyzed configuration. Spring Security searches the object hierarchy and meta-annotations. [Spring Security method security](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html) | Presence does not prove enforcement: method security must be enabled and the invocation must pass through the applicable AOP interceptor or AspectJ weaving. Unannotated methods are not secured by method security. |
| A simple literal security expression requires a named authority/role | D as metadata; C as semantic summary | For recognized built-ins such as `hasAuthority('x')`, the declared requirement can be summarized, explicitly labelled as annotation semantics. | Role prefixes and hierarchies, custom expression handlers, meta-annotations, and version-specific expression semantics affect interpretation. |
| A caller is authorized or denied | R | Never infer an outcome from annotation text alone. | The decision can depend on `Authentication`, method arguments, return values, bean calls inside SpEL, permission evaluators, role hierarchy, custom `AuthorizationManager`, fallback/denial handlers, interceptor order, and request-level `HttpSecurity`. Spring documents evaluation using runtime `Authentication`, `MethodInvocation`, and SpEL context. [Method-security architecture](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html#method-security-architecture) |
| An endpoint is effectively protected | C/R | C only as “declared protection” when mapping, enabled method security, proxy interception assumptions, and request-level rules are complete. Effective protection is R. | Request-level and method-level authorization are separate; self-invocation and direct object construction can bypass proxy-based advice; custom filters and multiple security chains are runtime context. |

### Transactions

| Proposed fact | Class | What can be asserted | Failure mechanisms and boundary |
|---|---:|---|---|
| Transaction metadata is declared for a method | D | Resolved `@Transactional` metadata, including composed annotations, type/method precedence, propagation, isolation, read-only, timeout, rollback rules, and transaction-manager qualifier. [Spring transaction annotations](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html) | Placeholder-based values or custom metadata sources make interpretation conditional. Annotation presence is metadata, not activation. |
| An invocation is intercepted transactionally | C/R | C only when the bean is managed, transaction management mode and manager are known, method visibility is eligible, and the call crosses the proxy (or known AspectJ weaving applies). | Spring’s default proxy mode intercepts external calls only; self-invocation does not start the annotated transaction. Context boundaries, proxy type, AspectJ mode, advisor order, and initialization calls affect behavior. [Spring proxy/self-invocation limitation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html#transaction-declarative-annotations) |
| A transaction commits or rolls back | R | Declared rollback policy is D metadata; an outcome is runtime-only. | Thrown exception type, caught exceptions, rollback-only flags, propagation, database/driver behavior, transaction-manager choice, and global defaults determine outcome. |
| Several persistence calls share one transaction | C/R | C as a modeled boundary only with a complete resolved invocation path and known proxy/propagation semantics. | Branching, async work, self-invocation, multiple transaction managers, `REQUIRES_NEW`, and exceptions require execution evidence for the actual request. |

### JPA repositories and entities

| Proposed fact | Class | What can be asserted | Failure mechanisms and boundary |
|---|---:|---|---|
| A Spring Data repository manages domain type `E` and id type `K` | D/C | D when generic inheritance resolves completely; repository method declarations and direct callsites are facts. | Raw types, unresolved generic substitutions, repository fragments, generated code, or custom factory configuration make the result conditional. |
| A repository method has a derived query interpretation | C | The parsed subject, predicates, property traversals, order, and limit are conditional on the selected Spring Data module/version and repository query lookup strategy. The default strategy checks declared queries first, then derives by name. [Spring Data query lookup and derivation](https://docs.spring.io/spring-data/jpa/reference/repositories/query-methods-details.html) | Reserved base-method names and ambiguous nested property parsing can change interpretation; Spring documents underscore disambiguation. Custom repository fragments can supply behavior instead. |
| A literal `@Query` references particular entities/attributes or tables/columns | D/C | The literal query text is D. Parsed JPQL entity/attribute references or native-SQL identifiers are C on a matching grammar/dialect and complete entity/schema metadata. [Spring Data JPA query methods](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html) | SpEL, dynamic `Sort`/`Pageable`, named queries from external metadata, query rewriting, projections, native dialect features, and runtime query construction can alter executable SQL. |
| A repository invocation issues one exact SQL statement | R | Static analysis may report the repository operation and candidate mapped entities/tables, not exact SQL. | Hibernate/provider version, dialect, fetch plan, entity graph, batching, dirty checking, cascades, converters, listeners, generated values, pagination, and database metadata determine SQL and statement count. |
| A class declares a JPA entity and explicit table/column/association metadata | D | Annotation/XML mapping declarations and entity relationships in available inputs. The Jakarta Persistence specification defines these mappings. [Jakarta Persistence 3.2 specification](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2) | Access type, mapped superclasses, embeddables, overrides, converters, XML overrides, and provider extensions must all be composed before a conditional effective mapping is stated. |
| An entity maps to a physical table/column name | C/R | C when explicit names or the exact implicit/physical naming strategies and configuration are known. | Custom naming strategies, quoted identifiers, schemas/catalogs, tenancy, environment placeholders, and provider defaults can change physical names. Whether the deployed schema actually contains them is R. |
| A controller-to-repository path proves a table was read/written | H/R | A fully resolved path may prove that source code can call a repository operation under stated conditions. It does not prove execution or a physical read/write. | Branches, exceptions, polymorphism, proxies, transaction behavior, JPA flush timing, caches, derived/custom queries, and runtime data determine the effect. |

### Liquibase and Flyway

| Proposed fact | Class | What can be asserted | Failure mechanisms and boundary |
|---|---:|---|---|
| A migration/changelog file declares a version, changeset, include, or SQL operation | D | File identity, literal ordering metadata, checksums derivable from the analyzed content, and statically parsed DDL/DML operations. Flyway distinguishes migration files and supports versioned/repeatable and Java-based migrations; Liquibase changesets are units tracked by id, author, and file path. [Flyway migration concepts](https://documentation.red-gate.com/flyway/flyway-concepts/migrations) [Liquibase changesets](https://docs.liquibase.com/concepts/changelogs/changeset.html) | Duplicate/discovered locations, include ordering, encoding, unsupported SQL dialect, and missing files make the input incomplete. |
| A selected set of migrations will run in a known order | C | Conditional on tool/version, configured locations, installed history table, target version, active contexts/labels, database type, baseline, and full resolved placeholders. | Liquibase contexts select changesets at runtime; preconditions can halt, warn, continue, or mark ran. Flyway configuration and installed state determine pending migrations. [Liquibase contexts](https://docs.liquibase.com/concepts/changelogs/attributes/contexts.html) |
| A migration’s SQL has fixed text and schema effect | C/R | C for literal SQL/structured changes under a pinned database dialect and known starting schema. | Flyway placeholders are replaced in SQL and script migrations; environment-specific values can change statements. [Flyway placeholders](https://documentation.red-gate.com/flyway/reference/configuration/flyway-namespace/flyway-placeholders-namespace) Preconditions, procedural SQL, dynamic SQL, database functions, permissions, and existing data/state affect results. |
| A Java/custom migration or callback has a statically known schema effect | H/R | Its Java calls can be analyzed like other Java, but the database effect is not a migration fact unless narrowly modeled. | Flyway Java migrations exist specifically for changes such as BLOB/CLOB work and advanced bulk transformations; custom resolvers/callbacks can run arbitrary code. [Flyway Java migrations](https://documentation.red-gate.com/flyway/flyway-concepts/migrations/java-based-migrations) Liquibase custom changes likewise execute extension code. |
| The deployed database schema equals the replayed migration model | R | Never claim from repository state alone. | Out-of-band DDL, failed/partial deployments, repaired checksums, baselines, manual changes, permissions, branching histories, tool configuration, and environment-specific selection require database history/introspection. |

### Tests and coverage linkage

| Proposed fact | Class | What can be asserted | Failure mechanisms and boundary |
|---|---:|---|---|
| A test class/method declares JUnit or Spring test metadata | D | Test annotations, explicit `classes`, imports, active profiles/properties, mocks, and directly referenced production symbols. | Meta-annotations, custom extensions, parameter sources, dynamic tests, suites, inheritance, and generated tests must be resolved before test discovery is complete. |
| A `@WebMvcTest` names a controller or a test directly constructs/calls a class | D/C | The explicit reference is D. The effective slice/context is C on Boot version and all imports/customizations. Spring Boot warns that explicit component scanning and user configuration alter slice behavior. [Spring Boot testing and slices](https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html#testing.spring-boot-applications.autoconfigured-tests) | `@MockBean`/test doubles, nested or imported test configuration, exclusions, context customizers, and conditional beans mean a source link is not full-stack coverage. |
| A MockMvc/HTTP test declares a request to a literal URI/method | D | The test contains that request specification and assertions. MockMvc exercises MVC request handling without starting a server in the documented mock environment. [Spring Boot mock-environment tests](https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html#testing.spring-boot-applications.with-mock-environment) | URI builders, parameterized tests, helpers, dynamic properties, security setup, filters, and mocks may make the effective request or downstream path conditional. |
| A test covers a controller-to-database relationship or passes | R | Only executed test/coverage/trace evidence can establish exercise and outcome. Static links may be reported separately as candidate linkage. | A test can call a symbol without executing a branch, replace a dependency with a mock, use a slice that excludes persistence, or fail before the relevant operation. `@SpringBootTest` web environments also have different server and transaction behavior; with a real server, client and server transactions are separate. [Spring Boot transactional test caveat](https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html) |

## HTTP-to-persistence conclusions

### Relationships that can be deterministic static facts

Subject to complete, successfully resolved inputs:

1. A literal MVC mapping is declared on a specific controller method.
2. A controller/service method contains a call whose Java compile-time declaration resolves to a specific method.
3. A particular injection point has a specific declared candidate only when the full bean candidate set and relevant configuration are fixed and the resolution is unique; this remains a **conditional** Spring fact, not an unconditional runtime identity claim.
4. A method calls a particular repository declaration.
5. A repository declaration manages a particular entity/id type.
6. An entity declares particular table, column, id, and association metadata.
7. A literal repository query or migration contains particular entity, attribute, table, column, or SQL tokens.
8. A test directly references a production symbol or declares a literal MVC request.

These facts may be composed into a deterministic **source relationship** only when every edge is D. In practice, injection and framework proxy edges commonly make the composed result C.

### Relationships that are conditional or heuristic

1. Which handler wins for a request once placeholders, patterns, headers, media types, servlet configuration, and programmatic mappings are considered.
2. Which implementation an injected interface reaches under profiles, conditions, qualifiers, auto-configuration, test overrides, and proxies.
3. Possible targets of interface/virtual calls.
4. Whether security or transaction advice intercepts a call.
5. The interpretation of a derived repository method, effective entity physical names, and likely tables touched.
6. Which migrations are selected and what schema they would produce from a stated initial schema/configuration.
7. Which tests are candidates for a changed endpoint/service/repository/entity based on direct calls, configured slices, or literal URIs.

### Relationships that generally require runtime evidence

1. The controller selected for an actual deployed request.
2. The concrete runtime bean/proxy/receiver and actual virtual-dispatch target.
3. The authorization decision for a principal, arguments, and returned object.
4. The actual transaction start/suspend/commit/rollback behavior.
5. The exact SQL statements, count/order of statements, rows read/written, cache behavior, and flush effects.
6. The deployed migration history and current schema.
7. Whether a test ran, passed, traversed a branch, and reached a real database rather than a mock.
8. Any flow whose decisive edge uses reflection, dynamic class loading, generated bytecode, arbitrary SpEL/Java/custom migration code, or environment-dependent configuration that is not fixed as an input.

## Known failure mechanisms

The following mechanisms must explicitly downgrade or block claims rather than being silently ignored:

- incomplete build model: missing modules, generated sources, annotation processors, compiler plugins, dependency versions, module path, language level, or test source sets;
- Java dynamic behavior: reflection, method handles, JNI/native methods, `ServiceLoader`, custom class loaders, serialization callbacks, scripts, runtime proxies, bytecode generation, instrumentation, and weaving;
- control/data flow: virtual dispatch, aliases, callbacks, exceptions, branch conditions, recursion, asynchronous execution, and values computed from request/database state;
- Spring configuration: component scan boundaries, `@Import`, `@Profile`, `@Conditional`, auto-configuration, externalized properties, SpEL, registrars, XML, parent/child contexts, bean overriding, `FactoryBean`, scoped/AOP proxies, and test context overrides;
- MVC extensions: property/SpEL paths, programmatic mapping registration, custom handler mappings/conditions, custom path matching, servlet context configuration, and content negotiation;
- Security extensions: custom expression handlers, bean calls in SpEL, permission evaluators, role hierarchies, security filter chains, custom authorization managers, denial handlers, advisor ordering, and authentication state;
- transaction extensions: self-invocation, proxy type/mode, AspectJ, method visibility, multiple managers, propagation, rollback-only state, exception handling, and advisor order;
- persistence extensions: custom repository fragments, `EntityManager`/Criteria/Querydsl construction, named/external queries, query rewriters, entity graphs, listeners, converters, naming strategies, dialects, lazy loading, dirty checking, cascades, batching, and caches;
- migration dynamics: placeholders, contexts, labels, preconditions, includes, callbacks, Java/custom changes, database-specific or procedural SQL, installed history, baselines/repairs, and out-of-band DDL;
- test dynamics: meta-annotations, engines/extensions, suites, dynamic/parameterized tests, helper-built URIs, mocks/spies, test slices/imports, profiles/properties, containers, and separate server/client threads.

## Viable analysis foundations (no selection)

All candidates need a separate Spring semantic model; none of their primary documentation claims automatic reconstruction of Spring’s full runtime application context.

| Foundation | Source-verified strengths | Material limitations for this ticket | Fit to evaluate later |
|---|---|---|---|
| **Eclipse JDT Core DOM/AST and Java model** | Parses source or class files and can request compiler bindings; binding recovery can preserve partial information for missing types. [JDT AST/bindings](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.isv/guide/jdt_api_manip.htm#Creating%20an%20AST%20From%20Existing%20Source%20Code) | Correct environment/project setup is required; bindings are costly and may be missing/recovered. Spring, SpEL, JPA, migration, and test semantics remain custom domain work. | Compiler-aligned symbol facts, mature Java tooling, incremental/project-aware analysis. |
| **JavaParser + JavaSymbolSolver** | Produces a traversable AST; the project states that JavaSymbolSolver relates an AST element to its declaration and current releases parse modern Java. [JavaParser repository](https://github.com/javaparser/javaparser) | Resolution quality depends on correctly configured source/dependency solvers; no documented full Spring context or whole-program runtime model. Completeness must be measured on target builds and generated-code patterns. | Embeddable source analysis with a direct AST API and lower framework overhead. |
| **Spoon** | Builds a Java source metamodel for analysis/transformation and supports source/binary references. Its documentation precisely distinguishes full-classpath, binary shadow, and no-classpath cases. [Spoon repository](https://github.com/INRIA/spoon) [Spoon resolution modes](https://github.com/INRIA/spoon/blob/master/doc/launcher.md#resolution-of-elements-and-classpath) | In no-classpath mode, declarations/types for unavailable code can be `null`; binary models are partial shadow objects. Its “complete and sound” design goal applies to its program model, not to proving Spring runtime behavior. | Rich source metamodel, annotations and reference navigation, explicit degraded mode. |
| **CodeQL Java/Kotlin libraries** | Offers a queryable code database and explicit call/callee abstractions; `polyCalls` models possible overrides, and libraries recognize test classes. [About CodeQL](https://codeql.github.com/docs/codeql-overview/about-codeql/) [Java call graph](https://codeql.github.com/docs/codeql-language-guides/navigating-the-call-graph/) | Static callee differs from runtime override; reflection is explicitly hard. Build extraction/database creation and custom Spring modeling are separate concerns, and operational/licensing constraints need evaluation for the intended distribution. | Relational cross-file queries, reusable data-flow/call-graph libraries, auditable query results. |
| **SootUp (bytecode/Jimple)** | Transforms JVM bytecode to Jimple and provides class hierarchy, multiple call-graph precisions, and interprocedural IDE/IFDS analysis. [SootUp repository](https://github.com/soot-oss/SootUp) [SootUp call graphs](https://soot-oss.github.io/SootUp/latest/callgraphs/) | Bytecode availability improves visibility into compiled/generated behavior but loses or complicates source/configuration intent; call-graph precision still does not resolve reflection or Spring runtime choices by itself. Spring annotations/config files/migrations need additional modeling and source mapping. | Whole-program bytecode reachability and data flow, especially when generated/compiled classes matter. |

The comparison establishes options, not a recommendation. A later decision needs representative-corpus measurements for parse/binding success, false deterministic claims, missing-edge rates, throughput, memory, source-location quality, supported Java/build versions, licensing, and extension cost.

## Constraints for the later support-contract ticket

The later support contract should make the following constraints explicit:

1. **Pin supported inputs.** Name Java language versions, Spring Boot/Framework/Security/Data JPA ranges, JPA provider assumptions, Maven/Gradle models, and Liquibase/Flyway formats. “Spring Boot” without versions is not a stable semantic contract.
2. **Define completeness gates.** D/C relationship claims require successful parsing, dependency resolution, generated-source discovery, compiler-option capture, and explicit reporting of unresolved symbols. Partial analysis must not look complete.
3. **Separate evidence layers.** Preserve source declaration, Java binding, Spring interpretation, persistence/migration interpretation, heuristic reachability, and runtime evidence as distinct typed edges with provenance.
4. **Use monotone confidence.** Composition can only retain or reduce reliability; no heuristic/framework edge may be upgraded because surrounding Java calls resolve.
5. **Require assumptions on C facts.** Record active profiles, property sources/values, scan roots, imports, bean candidates, proxy/transaction mode, query strategy, naming strategy, database dialect, migration contexts/labels/target, and test configuration when relevant.
6. **Fail closed on dynamic mechanisms.** Reflection, unresolved SpEL/placeholders, programmatic bean/handler registration, custom conditions, custom repository/migration code, and unmodeled extensions must yield H/R or “unknown,” not a deterministic path.
7. **Phrase product output precisely.** Prefer “declares,” “compile-time target,” “candidate bean,” “possible runtime target,” and “may access.” Reserve “handles,” “is authorized,” “runs in a transaction,” “queries table,” and “is covered” for evidence that actually establishes those claims.
8. **Keep physical and logical persistence separate.** Repository method, JPQL entity/attribute, JPA logical mapping, physical identifier, migration model, deployed schema, and observed SQL are different facts.
9. **Treat tests as code plus evidence.** Static test linkage is not coverage. A coverage claim needs an executed test identity and trace/coverage result tied to the analyzed revision and configuration.
10. **Expose exclusions.** WebFlux, Batch, messaging, cross-repository flows, custom frameworks, unsupported build layouts, and unavailable runtime configuration must be visible, not silently omitted.
11. **Version every semantic rule.** Framework defaults change. Evidence should identify the analyzer rule version and the Spring/tool documentation version or compatibility range it implements.
12. **Retain source locations and reasons.** Every edge needs origin locations, reliability class, assumptions, and downgrade reason so users can audit why a path is or is not a fact.

## Observed facts versus research inference

### Observed from primary documentation

- Spring MVC combines type- and method-level request mappings, supports composed annotations, external placeholders, SpEL, custom conditions, and programmatic registration.
- Spring autowiring selects by type with qualifier/primary/fallback/name and collection rules rather than by Java type alone.
- Spring Security method authorization is AOP/interceptor based and evaluates SpEL against runtime authentication, invocation arguments, and results.
- `@Transactional` is metadata; default proxy mode intercepts external calls and not self-invocation.
- Spring Data repositories support declared and name-derived queries, with a configurable lookup strategy and documented property-name ambiguities.
- Spring Boot test context and slice configuration can differ from the production application; MockMvc mock environments and real-server transactions have materially different behavior.
- Liquibase/Flyway selection and migration text can depend on contexts, configuration, placeholders, custom/Java migrations, and database state.
- JDT, JavaParser/SymbolSolver, Spoon, CodeQL, and SootUp expose different forms of syntax, symbol, call-graph, or data-flow analysis, but their documented models do not by themselves prove Spring runtime behavior.

### Research inference

- **Inference:** the only safe public “fact” for an end-to-end HTTP-to-persistence relationship is a chain whose individual edges are each stored with their own evidence class and whose aggregate confidence equals its weakest edge.
- **Inference:** most useful conventional Spring controller-to-repository paths will be C or H rather than D because bean selection, proxying, and virtual dispatch sit between direct Java calls.
- **Inference:** exact table access, authorization outcome, transaction outcome, test coverage, and deployed schema should be reserved for runtime evidence; static approximations can still be useful if labelled as candidates and never phrased as observed execution.

## Unresolved questions

1. Which exact Java, Spring Boot, Spring Framework, Spring Security, Spring Data JPA, Hibernate, Liquibase, and Flyway versions will the support contract pin?
2. Must analysis consume a successfully compiled build, or may it operate in a partial/no-classpath mode? If partial mode is allowed, which result classes remain visible?
3. Which annotation processors and compiler plugins (especially Lombok and generated metamodel/code tools) are in scope, and are their generated sources or compiled outputs guaranteed available?
4. Which Spring configuration features will be supported as C facts: profiles, Boot conditions, configuration properties, XML, custom composed annotations, registrars, and test overrides?
5. How much SpEL, JPQL, native SQL, Criteria/Querydsl, and migration SQL/dialect parsing is within the product boundary?
6. What runtime evidence, if any, may later be ingested (test coverage, traces, application-context reports, Hibernate SQL, migration history, database introspection), and how will it be tied to revision/configuration?
7. What measured false-positive/false-negative thresholds will distinguish a supported deterministic rule from a heuristic rule?
8. Which analysis foundation satisfies product distribution, licensing, performance, incremental-analysis, and source-location requirements on a representative corpus? This research intentionally does not answer that selection question.

## Primary sources

- [Eclipse JDT: Manipulating Java code and resolving AST bindings](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.isv/guide/jdt_api_manip.htm)
- [JavaParser and JavaSymbolSolver](https://github.com/javaparser/javaparser)
- [Spoon repository](https://github.com/INRIA/spoon) and [classpath/resolution documentation](https://github.com/INRIA/spoon/blob/master/doc/launcher.md#resolution-of-elements-and-classpath)
- [CodeQL: Navigating the Java/Kotlin call graph](https://codeql.github.com/docs/codeql-language-guides/navigating-the-call-graph/)
- [SootUp repository](https://github.com/soot-oss/SootUp) and [call-graph documentation](https://soot-oss.github.io/SootUp/latest/callgraphs/)
- [Spring Framework: MVC request mapping](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html)
- [Spring Framework: Classpath scanning and managed components](https://docs.spring.io/spring-framework/reference/core/beans/classpath-scanning.html)
- [Spring Framework: Autowiring qualifiers](https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/autowired-qualifiers.html)
- [Spring Security: Method security](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html)
- [Spring Framework: Declarative transaction annotations](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)
- [Spring Data Commons: Repository query derivation](https://docs.spring.io/spring-data/jpa/reference/repositories/query-methods-details.html)
- [Spring Data JPA: JPA query methods](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)
- [Jakarta Persistence 3.2 specification](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2)
- [Spring Boot: Testing Spring Boot applications](https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html)
- [Liquibase: Changesets](https://docs.liquibase.com/concepts/changelogs/changeset.html) and [contexts](https://docs.liquibase.com/concepts/changelogs/attributes/contexts.html)
- [Flyway: Migration concepts](https://documentation.red-gate.com/flyway/flyway-concepts/migrations), [placeholders](https://documentation.red-gate.com/flyway/reference/configuration/flyway-namespace/flyway-placeholders-namespace), and [Java migrations](https://documentation.red-gate.com/flyway/flyway-concepts/migrations/java-based-migrations)
