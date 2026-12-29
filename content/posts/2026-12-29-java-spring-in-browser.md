---
title: Running a Java Spring App with PostgreSQL in the Browser
tags: [java, spring-boot, spring-aot, graalvm, webassembly, postgresql]
images: [/images/java-spring-in-browser.png]
---
I was looking for a way to quickly demo and experiment more with different transaction scenarios in the [ledger I built recently](/2026/11/22/sdd-ai/). But deploying and hosting a web server is not free, and besides that, the app is not stateless. Adding safeguards against abuse is a bit of overkill for a demo. So it got me thinking if there is a way to ship and run Java the same way a front-end engineer does - in the browser. It seems there is: GraalVM Web Image and WebAssembly.

Live demo: <https://adrian.md/ledger/>

The biggest challenge for me was to continuously evolve the ledger and keep this demo image up to date with little to no manual intervention on each merge to main. Also, not to change the codebase for the sole benefit of the demo app.

After some thorough research, it seems I can do it mostly out of the box, including Java with the Spring stack and even a PostgreSQL database, but Kafka and CDC had to go. Again, this is only meant as a quick way to play with the ledger, not to migrate a server-side architecture to the client side.

Some other challenges along the way:

* GraalVM decides everything at build time. It starts at `main` and follows direct calls, so most of the magic done by frameworks is not visible, including my own classes. I had to work around it with the deprecated `spring-context-indexer` and with the `-H:Preserve=package=ledger.*` argument.
* `@Transactional` was of course an issue right at the beginning. I initially went with `TransactionTemplate` as a replacement, and later switched to AspectJ, which weaves the transaction logic at build time.
* In the end I switched to Spring AOT, to get rid of the deprecated indexer and some wacky workarounds to load the classes.

There are also Spring alternatives like Micronaut or Quarkus worth considering, but that's too big a detour for the purpose of this exercise.

The full steps to make it work:

1. Compiled Java to WebAssembly with GraalVM Web Image.
2. Added Postgres ([PGlite](https://pglite.dev/)).
3. Connected the two with a custom socket that passes the Java Postgres driver's messages to PGlite, with no network.
4. Replaced Tomcat. Spring's `MockMvc` passes each request to the real controllers (yep, no longer a web service).
5. Simulated Kafka and change data capture with a database trigger.
6. Swapped Avro for JSON.
7. Saved data in the browser in IndexedDB, so it survives a reload.

This is how the demo is built:

```mermaid
flowchart LR
   subgraph services[services/]
   contracts[Migrations, OpenAPI]
   java[Java source]
   end
   libs[Libraries<br/>Spring, Jackson, Postgres driver]
   subgraph demo[web-demo/]
   adapters[Java source]
   page[Page<br/>HTML, CSS, JavaScript]
   end
   pglite[PGlite<br/>Postgres, already compiled to WebAssembly]
   aot[Spring AOT<br/>generates startup code and proxies]
   graal[GraalVM Web Image]
   subgraph dist[dist/]
   sql[migrations.sql<br/>openapi/]
   wasm[ledger.js.wasm<br/>ledger.js]
   html[index.html<br/>main.js]
   pg[pglite/]
   end
   contracts -- "copied" ----> sql
   java -- "javac" --> aot
   libs --> graal
   adapters -- "javac" --> aot
   aot --> graal
   graal -- "used methods as WebAssembly" --> wasm
   page -- "copied" ----> html
   pglite -- "npm" ----> pg
```

When you open the page, the following happens:

```mermaid
flowchart LR
    user([User])
    subgraph browser[Browser]
        page[Page]
        subgraph java[Java as WebAssembly]
            journal[journal<br/>validates, records]
            query[query<br/>ingests, searches]
        end
        subgraph postgres[Postgres as WebAssembly]
            journaldb[(journal tables)]
            events[[events table<br/>stands in for Kafka]]
            querydb[(query tables)]
        end
    end
    user --> page
    page -- "post" --> journal --> journaldb
    page -- "search" --> query --> querydb
    journaldb -- "trigger" --> events
    query -- "consumes" --> events
```

The original ledger services are still deployable as regular web services. The web demo is a separate module built automatically as described above. Of course, this is not an orthodox way to demo Java apps (is it even Java after this butchering?), but it was a fun way for me to experiment. And I got a nice animation to show how money moves in the ledger.

![Money moving between accounts, from card hold to clearing](/images/ledger-card-hold-to-clearing.gif)

Check out the [full PR](https://github.com/apulbere/ledger/pull/12) in the original ledger repo.

### Links
* [GraalVM Web Image](https://www.graalvm.org/latest/reference-manual/web-image/)
* [WebAssembly](https://webassembly.org/)
