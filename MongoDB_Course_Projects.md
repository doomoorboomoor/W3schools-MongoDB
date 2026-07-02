---
title: W3Schools MongoDB Course Projects
certificate: MongoDB Course
provider: W3Schools
track: Databases
document_type: certificate-projects
status: active
priority: high
course_order: 2
total_projects: 16
completed_projects: 0
open_projects: 16
progress_percent: 0
dashboard: true
dataview: true
tags:
  - w3schools
  - certificate
  - mongodb
  - databases
  - nosql
  - project-tracker
created: 2026-07-02
updated: 2026-07-02
---
# W3Schools MongoDB Course Projects

### Project Progress

```dataviewjs
const tasks = dv.current().file.tasks;

let projects = tasks.where(t => /#project\/mongodb-\d+/.test(t.text));

if (projects.length === 0) {
  projects = tasks.where(t => /^Project\s+\d+\s+—/.test(t.text));
}

const total = projects.length;
const completed = projects.where(t => t.completed).length;
const open = total - completed;
const progress = total ? Math.round((completed / total) * 100) : 0;

const barLength = 16;
const filledLength = total ? Math.round((completed / total) * barLength) : 0;
const progressBar = "█".repeat(filledLength) + "░".repeat(barLength - filledLength);

dv.table(
  ["Metric", "Value"],
  [
    ["Total projects", total],
    ["Completed projects", completed],
    ["Open projects", open],
    ["Progress", `${progress}%`],
    ["Progress bar", `\`${progressBar}\``]
  ]
);
```

---

## Project Index

- [ ] Project 01 — MongoDB Lab Setup: Atlas Cluster + mongosh Workbench `status: open`
- [ ] Project 02 — Document Modeling Blueprint: Query API + BSON Data Contract `status: open`
- [ ] Project 03 — Provisioning Lab: Databases and Collections in mongosh `status: open`
- [ ] Project 04 — Dataset Seeding Engine: insertOne and insertMany `status: open`
- [ ] Project 05 — Query Workshop: find, Projection, and Cursor Control `status: open`
- [ ] Project 06 — Query Operator Gauntlet `status: open`
- [ ] Project 07 — Update Factory: Targeted Mutations, Upserts, and Array Surgery `status: open`
- [ ] Project 08 — Deletion and Lifecycle Control `status: open`
- [ ] Project 09 — Aggregation Analytics I: Pipeline Shaping `status: open`
- [ ] Project 10 — Aggregation Analytics II: Grouping, Joins, and Materialized Views `status: open`
- [ ] Project 11 — Performance Lab: Indexing, explain(), and Atlas Search `status: open`
- [ ] Project 12 — Data Integrity Lab: Schema Validation `status: open`
- [ ] Project 13 — Application Integration: Drivers, Node.js CRUD API, and an HTTPS Data Layer `status: open`
- [ ] Project 14 — Visualization: MongoDB Charts Dashboard `status: open`
- [ ] Project 15 — W3Schools Practice and Exam Prep Tracker `status: open`
- [ ] Project 16 — Final Capstone: Full-Stack MongoDB Application `status: open`

## Projects

## Certificate Project Task Flow

### Project 01 - MongoDB Lab Setup: Atlas Cluster + mongosh Workbench

- [ ] Project 01 — MongoDB Lab Setup: Atlas Cluster + mongosh Workbench #task #w3schools/mongodb #certificate/mongodb #project/mongodb-01 #category/mongodb-lab-setup-atlas-cluster-mongosh-workbench [course:: W3Schools MongoDB Course] [certificate:: W3Schools MongoDB Certificate] [project:: MDB-01] [category:: MongoDB Lab Setup: Atlas Cluster + mongosh Workbench] [status:: not-started] [priority:: high] [created:: 2026-07-02]
  - Project ID:: MDB-01
  - Category:: MongoDB Lab Setup: Atlas Cluster + mongosh Workbench
  - Work type:: build-aware-project
  - Dashboard group:: W3Schools Certificates
  - Dashboard category:: MongoDB
  - Completion rule:: Mark the parent project complete only after all nested project tasks are complete.
  - Objective: Stand up the complete MongoDB working environment every later project will reuse — a free Atlas cluster, a secured database user, a working mongosh connection, a GUI inspection tool, and a written SQL-to-document translation sheet — proving you can go from zero to a live, queryable cluster on demand.
  - Scenario: You are the first data engineer at a startup with no infrastructure. Before any feature work begins, you must deliver a reproducible database environment: any teammate following your setup log must reach a connected `mongosh` prompt in under 30 minutes.
  - Build:
    - Atlas free-tier cluster `learn-mongo`
    - `setup-log.md`
    - `sql-vs-mongodb-cheatsheet.md`
  - Covered W3Schools topics:
    - [MongoDB HOME](https://www.w3schools.com/mongodb/index.php)
    - [MongoDB Get Started](https://www.w3schools.com/mongodb/mongodb_get_started.php)
    - Supplementary references:
      - [MongoDB Atlas Getting Started (official)](https://www.mongodb.com/docs/atlas/getting-started/)
      - [Install mongosh (official)](https://www.mongodb.com/docs/mongodb-shell/install/)
      - [MongoDB Compass (official)](https://www.mongodb.com/docs/compass/)
      - [MongoDB Manual](https://www.mongodb.com/docs/manual/)
  - Tasks:
    - [ ] Step 1 — Provision the Atlas cluster.
      - [ ] Create a free MongoDB Atlas account and deploy a free-tier (M0) shared cluster named `learn-mongo`, recording the cloud provider and region chosen.
      - [ ] Create a dedicated database user with a strong password and the built-in `readWriteAnyDatabase` role — never the Atlas admin account.
      - [ ] Configure the IP access list with your current address, and document why `0.0.0.0/0` (allow-all) is acceptable only for throwaway learning clusters.
    - [ ] Step 2 — Install and connect mongosh.
      - [ ] Install `mongosh` locally and verify the installation with `mongosh --version`.
      - [ ] Copy the cluster's connection string from Atlas, connect with `mongosh "mongodb+srv://..."`, and authenticate as the database user.
      - [ ] Record the anatomy of the connection string (scheme, credentials, host, options) in `setup-log.md` with the password redacted.
    - [ ] Step 3 — Run the shell orientation drill.
      - [ ] Execute and explain `db`, `show dbs`, `use <db>`, `show collections`, `help`, and `exit`.
      - [ ] Confirm which database you land in by default and why it does not appear in `show dbs` while empty.
      - [ ] Run one throwaway `db.test.insertOne({hello: "world"})` + `db.test.find()` round-trip, then `db.test.drop()` — the smallest possible full data lifecycle.
    - [ ] Step 4 — Install the GUI inspection tool.
      - [ ] Install MongoDB Compass, connect it to the same cluster, and locate the test database created in Step 3.
      - [ ] Perform one insert and one filtered find through Compass, then verify both from mongosh — proof the shell and GUI see the same data.
      - [ ] Note in the setup log when you will reach for Compass (visual inspection, schema exploration) versus mongosh (scriptable, exam-relevant).
    - [ ] Step 5 — Write the SQL-to-document translation sheet.
      - [ ] Build a table in `sql-vs-mongodb-cheatsheet.md` mapping: database→database, table→collection, row→document, column→field, primary key→`_id`, JOIN→`$lookup`/embedding.
      - [ ] Add a section contrasting rigid SQL schemas with MongoDB's flexible documents, including one concrete example of two valid documents with different fields in the same collection.
      - [ ] State the three cases from the course where MongoDB's document model wins (hierarchical data, evolving schemas, horizontal scale) with one sentence of justification each.
  - Acceptance Criteria:
    - [ ] A teammate following `setup-log.md` alone can reach an authenticated `mongosh` prompt on the cluster.
    - [ ] The insert→find→drop round-trip works from both mongosh and Compass against the same cluster.
    - [ ] The database user follows least-privilege (no Atlas admin credentials used for data work).
    - [ ] The cheatsheet maps every SQL term to its MongoDB counterpart and justifies the document model with concrete examples.

### Project 02 - Document Modeling Blueprint: Query API + BSON Data Contract

- [ ] Project 02 — Document Modeling Blueprint: Query API + BSON Data Contract #task #w3schools/mongodb #certificate/mongodb #project/mongodb-02 #category/document-modeling-blueprint-query-api-bson-data-contract [course:: W3Schools MongoDB Course] [certificate:: W3Schools MongoDB Certificate] [project:: MDB-02] [category:: Document Modeling Blueprint: Query API + BSON Data Contract] [status:: not-started] [priority:: high] [created:: 2026-07-02]
  - Project ID:: MDB-02
  - Category:: Document Modeling Blueprint: Query API + BSON Data Contract
  - Work type:: build-aware-project
  - Dashboard group:: W3Schools Certificates
  - Dashboard category:: MongoDB
  - Completion rule:: Mark the parent project complete only after all nested project tasks are complete.
  - Objective: Design the complete data model that Projects 03–16 will build on: a five-collection bookstore schema with every embed-versus-reference decision written down and defended, sample documents exercising the full BSON type system, and a Query API method map connecting every CRUD verb to its mongosh and driver form.
  - Scenario: "NovaReads", an online bookstore, has hired you to design its database before a single line of application code exists. Your deliverable is the data contract: any developer reading it must know exactly what a book, author, customer, order, and review document looks like — and why.
  - Build:
    - `data-model.md`
    - `sample-documents.json`
  - Covered W3Schools topics:
    - [MongoDB Query API](https://www.w3schools.com/mongodb/mongodb_query_api.php)
    - Supplementary references:
      - [BSON Types (official)](https://www.mongodb.com/docs/manual/reference/bson-types/)
      - [Data Modeling (official)](https://www.mongodb.com/docs/manual/data-modeling/)
      - [Embedded Data vs References (official)](https://www.mongodb.com/docs/manual/data-modeling/concepts/embedding-vs-references/)
      - [MongoDB CRUD Operations (official)](https://www.mongodb.com/docs/manual/crud/)
  - Tasks:
    - [ ] Step 1 — Define the collection inventory.
      - [ ] Specify five collections — `books`, `authors`, `customers`, `orders`, `reviews` — with a one-sentence purpose statement each.
      - [ ] For each collection, list its fields with name, BSON type, required/optional flag, and one example value.
      - [ ] Choose the `_id` strategy per collection (default ObjectId everywhere except where a natural key like ISBN is defensible) and record the reasoning.
    - [ ] Step 2 — Make and defend every embed-versus-reference decision.
      - [ ] Embed where data is always read together (e.g. order line-items inside `orders`, address inside `customers`) and record the rule that justifies it.
      - [ ] Reference where data is shared or unbounded (e.g. `books.author_id` → `authors`, `reviews.book_id` → `books`) and record that rule too.
      - [ ] Write the trade-off note: what each embedding decision costs at update time and what each reference costs at read time (`$lookup` in Project 10).
    - [ ] Step 3 — Exercise the full BSON type system in sample documents.
      - [ ] Author `sample-documents.json` with at least one realistic document per collection, collectively using: ObjectId, String, 32-bit Int, Double, Boolean, Date, Array, embedded Document, and Null.
      - [ ] Annotate (in `data-model.md`) which JSON types BSON extends and why Date and ObjectId cannot round-trip through plain JSON.
      - [ ] Include one document with a nested array of embedded documents (an order with multiple line-items) — the shape later dot-notation and `$unwind` work depends on.
    - [ ] Step 4 — Map the Query API surface.
      - [ ] Build the CRUD method table: Create (`insertOne`, `insertMany`), Read (`find`, `findOne`), Update (`updateOne`, `updateMany`), Delete (`deleteOne`, `deleteMany`), plus `aggregate` — one row each with purpose and the project in this tracker where it gets drilled.
      - [ ] Note for each method that the same name is used from mongosh and from language drivers, and what changes (callbacks/promises) when called from code.
      - [ ] List the two ways to interact with MongoDB covered by the course (shell/drivers and HTTPS data layer) and forward-link Projects 13.
    - [ ] Step 5 — Stress-test the model on paper.
      - [ ] Walk five real product questions ("top-selling category this month", "all reviews for a book", "a customer's order history", "books by one author", "average rating per book") and confirm the model answers each without restructuring.
      - [ ] Identify the one query your model makes expensive, and record it as a known trade-off to revisit in the indexing lab (Project 11).
      - [ ] Freeze the model: later projects may extend fields but not change embed/reference decisions without a written change note.
  - Acceptance Criteria:
    - [ ] All five collections are specified field-by-field with BSON types and an `_id` strategy.
    - [ ] Every embed and reference decision cites a written rule, not taste.
    - [ ] The sample documents collectively demonstrate at least nine distinct BSON types, including nested arrays of documents.
    - [ ] The Query API table covers all nine core methods and forward-links where each is drilled.
    - [ ] All five paper-test questions are answerable against the frozen model.

### Project 03 - Provisioning Lab: Databases and Collections in mongosh

- [ ] Project 03 — Provisioning Lab: Databases and Collections in mongosh #task #w3schools/mongodb #certificate/mongodb #project/mongodb-03 #category/provisioning-lab-databases-and-collections-in-mongosh [course:: W3Schools MongoDB Course] [certificate:: W3Schools MongoDB Certificate] [project:: MDB-03] [category:: Provisioning Lab: Databases and Collections in mongosh] [status:: not-started] [priority:: high] [created:: 2026-07-02]
  - Project ID:: MDB-03
  - Category:: Provisioning Lab: Databases and Collections in mongosh
  - Work type:: build-aware-project
  - Dashboard group:: W3Schools Certificates
  - Dashboard category:: MongoDB
  - Completion rule:: Mark the parent project complete only after all nested project tasks are complete.
  - Objective: Provision the `novareads` database from the Project 02 blueprint entirely in mongosh, proving command of lazy database creation, explicit versus implicit collection creation, collection options, naming rules, and clean teardown — captured as a re-runnable provisioning script.
  - Scenario: NovaReads greenlights the data model. You must stand the database up on the `learn-mongo` cluster — and because environments get rebuilt, the entire provisioning must live in a script that can recreate the empty structure on any cluster in one paste.
  - Build:
    - `scripts/01-provision.mongodb.js`
    - `provisioning-notes.md`
  - Covered W3Schools topics:
    - [MongoDB mongosh Create Database](https://www.w3schools.com/mongodb/mongodb_mongosh_create_database.php)
    - [MongoDB mongosh Create Collection](https://www.w3schools.com/mongodb/mongodb_mongosh_create_collection.php)
    - Supplementary references:
      - [db.createCollection() (official)](https://www.mongodb.com/docs/manual/reference/method/db.createCollection/)
      - [Naming Restrictions (official)](https://www.mongodb.com/docs/manual/reference/limits/#naming-restrictions)
      - [Capped Collections (official)](https://www.mongodb.com/docs/manual/core/capped-collections/)
  - Tasks:
    - [ ] Step 1 — Prove lazy database creation.
      - [ ] Run `use novareads`, then `show dbs` — record that the empty database is absent from the list.
      - [ ] Insert one temporary document, re-run `show dbs`, and record its appearance — databases exist only once they hold data.
      - [ ] Remove the temporary document and write the "lazy creation" rule in `provisioning-notes.md` in your own words.
    - [ ] Step 2 — Create collections both ways.
      - [ ] Create `books` and `authors` explicitly with `db.createCollection()`.
      - [ ] Create `customers` implicitly by inserting its first document, then delete that document.
      - [ ] Document the rule: explicit creation is required only when options (validation, capped) are needed — otherwise insertion is idiomatic.
    - [ ] Step 3 — Use collection options deliberately.
      - [ ] Create an `activity_log` capped collection with a fixed size, insert past its capacity, and observe the oldest entries being evicted.
      - [ ] Record when a capped collection is appropriate (logs, recent-events feeds) and when it is dangerous (anything you cannot lose).
      - [ ] Leave `orders` and `reviews` uncreated on purpose — they will be born via validated creation in Project 12 and inserts in Project 04; note this in the script comments.
    - [ ] Step 4 — Audit naming rules.
      - [ ] Attempt collection names that break the rules (empty string, `$` character, one over the length limit) and record each error message.
      - [ ] Write the project naming convention: lowercase, plural nouns, snake_case for multi-word names.
      - [ ] Verify every planned collection name from Project 02 passes both MongoDB's restrictions and your convention.
    - [ ] Step 5 — Script the teardown and rebuild.
      - [ ] Demonstrate `db.collection.drop()` on a throwaway collection and `db.dropDatabase()` on a throwaway database — and record exactly what each destroys.
      - [ ] Assemble `scripts/01-provision.mongodb.js` so a single load recreates the empty `novareads` structure from scratch.
      - [ ] Run the script twice in a row to prove it is idempotent (second run must not error or duplicate).
  - Acceptance Criteria:
    - [ ] The lazy-creation behavior is demonstrated and written up with before/after `show dbs` evidence.
    - [ ] Both creation paths (explicit `createCollection`, implicit insert) are demonstrated and the decision rule recorded.
    - [ ] The capped collection demonstrably evicts oldest documents at capacity.
    - [ ] The provisioning script rebuilds the empty database structure idempotently on a clean cluster.

### Project 04 - Dataset Seeding Engine: insertOne and insertMany

- [ ] Project 04 — Dataset Seeding Engine: insertOne and insertMany #task #w3schools/mongodb #certificate/mongodb #project/mongodb-04 #category/dataset-seeding-engine-insertone-and-insertmany [course:: W3Schools MongoDB Course] [certificate:: W3Schools MongoDB Certificate] [project:: MDB-04] [category:: Dataset Seeding Engine: insertOne and insertMany] [status:: not-started] [priority:: high] [created:: 2026-07-02]
  - Project ID:: MDB-04
  - Category:: Dataset Seeding Engine: insertOne and insertMany
  - Work type:: build-aware-project
  - Dashboard group:: W3Schools Certificates
  - Dashboard category:: MongoDB
  - Completion rule:: Mark the parent project complete only after all nested project tasks are complete.
  - Objective: Build the reference dataset every later query, update, aggregation, index, and chart runs against: scripted `insertOne`/`insertMany` seeding of five collections with realistic volume and variety, plus deliberate `_id` collision and ordered-versus-unordered failure experiments so bulk-insert semantics hold no surprises.
  - Scenario: NovaReads needs believable inventory before launch. Marketing wants queries to return interesting answers, so the seed data must vary: multiple genres, price points, countries, order sizes, and ratings — all reproducible from scripts because staging gets wiped weekly.
  - Build:
    - `scripts/02-seed.mongodb.js`
    - `data/books-import.json`
    - `seeding-notes.md`
  - Covered W3Schools topics:
    - [MongoDB mongosh Insert](https://www.w3schools.com/mongodb/mongodb_mongosh_insert.php)
    - Supplementary references:
      - [db.collection.insertMany() (official)](https://www.mongodb.com/docs/manual/reference/method/db.collection.insertMany/)
      - [mongoimport (official)](https://www.mongodb.com/docs/database-tools/mongoimport/)
      - [ObjectId (official)](https://www.mongodb.com/docs/manual/reference/method/ObjectId/)
  - Tasks:
    - [ ] Step 1 — Seed single documents and study `_id`.
      - [ ] `insertOne` a single book and inspect the returned `insertedId` and the auto-generated ObjectId on the stored document.
      - [ ] Decode the ObjectId's embedded timestamp with `.getTimestamp()` and record what else the value encodes.
      - [ ] Insert one document with an explicit custom `_id`, then attempt a second insert with the same `_id` and record the duplicate-key error verbatim.
    - [ ] Step 2 — Bulk-load the catalog with insertMany.
      - [ ] Seed at least 25 `books` across 5+ genres with varying prices, page counts, stock levels, publication dates, and a `tags` array.
      - [ ] Seed at least 10 `authors` (some with multiple books) and 15 `customers` across 4+ countries with embedded address documents.
      - [ ] Seed at least 30 `orders` with embedded line-item arrays referencing real book `_id`s and at least 40 `reviews` with ratings 1–5 referencing real books and customers.
    - [ ] Step 3 — Probe ordered versus unordered bulk semantics.
      - [ ] Build a batch with a deliberate duplicate `_id` in the middle; run it default (ordered) and record which documents made it in before the failure stopped the batch.
      - [ ] Re-run the same batch with `{ordered: false}` and record how many documents landed this time.
      - [ ] Write the operational rule for when unordered inserts are the right call (idempotent re-seeds, imports with known duplicates).
    - [ ] Step 4 — Import from file.
      - [ ] Export 10 additional books as `data/books-import.json` and load them with `mongoimport` (or a scripted `insertMany` fallback if database tools are unavailable — label which path you used).
      - [ ] Verify the imported documents carry correct BSON types, especially dates — record any type coercion surprises.
      - [ ] Document the command line used and what `--jsonArray` changes.
    - [ ] Step 5 — Verify the seed and freeze the counts.
      - [ ] Verify every collection's document count with `countDocuments()` and record the expected totals in `seeding-notes.md`.
      - [ ] Spot-check referential integrity: every `orders` line-item and every review points at a real book/customer `_id`.
      - [ ] Run drop-and-reseed end-to-end (Project 03 provision script + this seed script) to prove the full environment rebuilds in one sitting.
  - Acceptance Criteria:
    - [ ] All five collections are seeded to at least the stated volumes with realistic variety, entirely from scripts.
    - [ ] The duplicate-key experiment shows different landed-document counts for ordered versus unordered batches, with both recorded.
    - [ ] The file-import path works and lands correctly-typed documents.
    - [ ] `countDocuments()` totals match the frozen expected counts after a clean drop-and-reseed.
    - [ ] No orphaned references exist in `orders` or `reviews`.

### Project 05 - Query Workshop: find, Projection, and Cursor Control

- [ ] Project 05 — Query Workshop: find, Projection, and Cursor Control #task #w3schools/mongodb #certificate/mongodb #project/mongodb-05 #category/query-workshop-find-projection-and-cursor-control [course:: W3Schools MongoDB Course] [certificate:: W3Schools MongoDB Certificate] [project:: MDB-05] [category:: Query Workshop: find, Projection, and Cursor Control] [status:: not-started] [priority:: high] [created:: 2026-07-02]
  - Project ID:: MDB-05
  - Category:: Query Workshop: find, Projection, and Cursor Control
  - Work type:: build-aware-project
  - Dashboard group:: W3Schools Certificates
  - Dashboard category:: MongoDB
  - Completion rule:: Mark the parent project complete only after all nested project tasks are complete.
  - Objective: Master read operations end to end — `find` versus `findOne`, exact-match filters on top-level, embedded, and array fields, disciplined projections, and full cursor control (`sort`, `limit`, `skip`) — culminating in a working paginated product-listing query set.
  - Scenario: The NovaReads storefront team needs its read queries: product detail lookup, filtered category listings, "customers from country X", and a paginated, sorted catalog browser — every query returning exactly the fields the UI needs and nothing more.
  - Build:
    - `queries/find-cookbook.mongodb.js`
    - `queries/pagination-spec.md`
  - Covered W3Schools topics:
    - [MongoDB mongosh Find](https://www.w3schools.com/mongodb/mongodb_mongosh_find.php)
    - Supplementary references:
      - [Project Fields to Return (official)](https://www.mongodb.com/docs/manual/tutorial/project-fields-from-query-results/)
      - [cursor.sort() (official)](https://www.mongodb.com/docs/manual/reference/method/cursor.sort/)
      - [cursor.limit() (official)](https://www.mongodb.com/docs/manual/reference/method/cursor.limit/)
      - [cursor.skip() (official)](https://www.mongodb.com/docs/manual/reference/method/cursor.skip/)
      - [Query on Embedded/Nested Documents (official)](https://www.mongodb.com/docs/manual/tutorial/query-embedded-documents/)
  - Tasks:
    - [ ] Step 1 — Distinguish find from findOne.
      - [ ] Fetch one book by `_id` with `findOne` (the product-detail query) and the same filter with `find`, recording the return-shape difference (document versus cursor).
      - [ ] Run `find()` with an empty filter and explain when a full-collection read is legitimate versus a smell.
      - [ ] Show what `findOne` returns on no match, and how application code must handle it.
    - [ ] Step 2 — Filter on every document shape.
      - [ ] Write exact-match filters on a top-level field (genre), a numeric field (price), and a boolean field (in stock).
      - [ ] Query embedded documents with dot notation (`"address.country"`) — the customers-by-country feature.
      - [ ] Query array fields by single value (`tags: "bestseller"`) and record how MongoDB matches scalar filters against arrays.
    - [ ] Step 3 — Project with discipline.
      - [ ] Build the listing projection: title, price, genre only — and confirm `_id` sneaks in until excluded explicitly.
      - [ ] Demonstrate the inclusion/exclusion mixing error by attempting `{title: 1, price: 0}` and recording the error.
      - [ ] Project a field out of an embedded document (only the customer's city) to prove dot notation works in projections too.
    - [ ] Step 4 — Take control of the cursor.
      - [ ] Sort the catalog by price ascending and descending, then by a two-key sort (genre, then price) — record how sort direction values 1/-1 read.
      - [ ] Cap results with `limit(5)` for a "top picks" strip.
      - [ ] Count result sets with `countDocuments(filter)` and contrast it with `estimatedDocumentCount()`.
    - [ ] Step 5 — Ship the paginated catalog browser.
      - [ ] Implement page N of the catalog with `sort + skip + limit` and document the formula (`skip = (page-1) * pageSize`).
      - [ ] Walk three consecutive pages and verify no document repeats or goes missing across page boundaries (stable sort key required — explain why sorting on a non-unique field alone breaks this).
      - [ ] Record skip-based pagination's cost on large offsets and name the range-based alternative for the capstone.
  - Acceptance Criteria:
    - [ ] The cookbook contains working queries for detail lookup, category listing, embedded-field, and array-field filters.
    - [ ] Projections return exactly the specified fields, including the explicit `_id` exclusion and the documented mixing error.
    - [ ] Sort, limit, skip, and count each appear in at least one purposeful query.
    - [ ] Three-page pagination walk shows no duplicates or gaps, and the stable-sort requirement is written up.

### Project 06 - Query Operator Gauntlet

- [ ] Project 06 — Query Operator Gauntlet #task #w3schools/mongodb #certificate/mongodb #project/mongodb-06 #category/query-operator-gauntlet [course:: W3Schools MongoDB Course] [certificate:: W3Schools MongoDB Certificate] [project:: MDB-06] [category:: Query Operator Gauntlet] [status:: not-started] [priority:: high] [created:: 2026-07-02]
  - Project ID:: MDB-06
  - Category:: Query Operator Gauntlet
  - Work type:: build-aware-project
  - Dashboard group:: W3Schools Certificates
  - Dashboard category:: MongoDB
  - Completion rule:: Mark the parent project complete only after all nested project tasks are complete.
  - Objective: Exhaust the query operator families — comparison, logical, evaluation, array, and element — with every operator answering a genuine business question against the NovaReads dataset, compiled into a 25-query cookbook that doubles as the exam's query-writing drill sheet.
  - Scenario: NovaReads' merchandising team submits a backlog of data questions: price-band searches, multi-genre filters, "not available in your region" exclusions, fuzzy title search, and data-quality sweeps for missing fields. Every question must be answered by exactly one well-chosen operator expression.
  - Build:
    - `queries/operator-cookbook.mongodb.js`
  - Covered W3Schools topics:
    - [MongoDB Query Operators](https://www.w3schools.com/mongodb/mongodb_query_operators.php)
    - Supplementary references:
      - [Query and Projection Operators (official)](https://www.mongodb.com/docs/manual/reference/operator/query/)
      - [$regex (official)](https://www.mongodb.com/docs/manual/reference/operator/query/regex/)
      - [$elemMatch (official)](https://www.mongodb.com/docs/manual/reference/operator/query/elemMatch/)
      - [$type (official)](https://www.mongodb.com/docs/manual/reference/operator/query/type/)
  - Tasks:
    - [ ] Step 1 — Run the comparison-operator circuit.
      - [ ] Answer one real question each with `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte` (e.g. books under $15, published on/after a date, stock above threshold).
      - [ ] Answer a set-membership question with `$in` (genre in [fantasy, sci-fi]) and its exclusion with `$nin`.
      - [ ] Combine two comparisons on one field (price between 10 and 25) and note that implicit AND within a field expression needs no `$and`.
    - [ ] Step 2 — Run the logical-operator circuit.
      - [ ] Write an `$and` query whose conditions span different fields, and rewrite it in implicit-AND form — record when explicit `$and` is actually required (same field, same operator).
      - [ ] Write an `$or` (cheap OR highly rated) and a `$nor` (neither cheap nor highly rated) over the same clauses and verify the result sets partition sensibly.
      - [ ] Use `$not` to negate an operator expression and record how it treats documents missing the field — versus `$ne`.
    - [ ] Step 3 — Run the evaluation-operator circuit.
      - [ ] Implement case-insensitive title search with `$regex` (contains, starts-with, ends-with variants).
      - [ ] Record the performance warning: unanchored case-insensitive regex cannot use an index efficiently — forward-link the Project 11 text/Atlas Search alternatives.
      - [ ] Use `$mod` or `$expr` for one computed-condition query (e.g. stock divisible by case-pack size, or price greater than a per-document discount threshold) and explain what `$expr` unlocks.
    - [ ] Step 4 — Run the array-operator circuit.
      - [ ] Use `$all` to find books tagged with every tag in a list, versus `$in`'s any-of semantics — show one query where the two return different results.
      - [ ] Use `$size` to find orders with exactly N line-items.
      - [ ] Use `$elemMatch` to find orders containing a single line-item that satisfies quantity ≥ 2 AND price > 20 simultaneously — and show the non-`$elemMatch` version that wrongly matches across different array elements.
    - [ ] Step 5 — Run the element-operator data-quality sweep.
      - [ ] Use `$exists` to find documents missing an expected field (books without `tags`) — seed one such document if needed.
      - [ ] Use `$type` to find fields holding the wrong type (a price stored as string) — seed one offender, find it, and fix it.
      - [ ] Compile all queries into the cookbook: business question as a comment, the query, and the expected-result summary — 25 entries minimum.
  - Acceptance Criteria:
    - [ ] Every operator from all five families ($eq $ne $gt $gte $lt $lte $in $nin, $and $or $nor $not, $regex $expr, $all $size $elemMatch, $exists $type) appears in a purposeful query.
    - [ ] The `$elemMatch` versus plain-array-match trap is demonstrated with both queries and their differing results.
    - [ ] The regex performance caveat and its indexed alternatives are documented.
    - [ ] The cookbook holds ≥25 annotated question→query→result entries and every query runs clean against the seeded dataset.

### Project 07 - Update Factory: Targeted Mutations, Upserts, and Array Surgery

- [ ] Project 07 — Update Factory: Targeted Mutations, Upserts, and Array Surgery #task #w3schools/mongodb #certificate/mongodb #project/mongodb-07 #category/update-factory-targeted-mutations-upserts-and-array-surgery [course:: W3Schools MongoDB Course] [certificate:: W3Schools MongoDB Certificate] [project:: MDB-07] [category:: Update Factory: Targeted Mutations, Upserts, and Array Surgery] [status:: not-started] [priority:: high] [created:: 2026-07-02]
  - Project ID:: MDB-07
  - Category:: Update Factory: Targeted Mutations, Upserts, and Array Surgery
  - Work type:: build-aware-project
  - Dashboard group:: W3Schools Certificates
  - Dashboard category:: MongoDB
  - Completion rule:: Mark the parent project complete only after all nested project tasks are complete.
  - Objective: Command the full mutation toolkit — `updateOne`/`updateMany` with every field-update operator, upsert semantics, array-update operators with the positional `$`, and the replace/find-and-modify variants — with every mutation verified by a before/after read so no change is taken on faith.
  - Scenario: NovaReads operations floods you with change requests: a price correction, a storewide category discount, restocks, tag cleanups, appending reviews, and a "create-or-update" inventory sync from a supplier feed. Each request becomes one precisely-scoped update — no full-document rewrites where an operator will do.
  - Build:
    - `scripts/03-updates.mongodb.js`
    - `update-log.md`
  - Covered W3Schools topics:
    - [MongoDB mongosh Update](https://www.w3schools.com/mongodb/mongodb_mongosh_update.php)
    - [MongoDB Update Operators](https://www.w3schools.com/mongodb/mongodb_update_operators.php)
    - Supplementary references:
      - [Update Operators Reference (official)](https://www.mongodb.com/docs/manual/reference/operator/update/)
      - [db.collection.replaceOne() (official)](https://www.mongodb.com/docs/manual/reference/method/db.collection.replaceOne/)
      - [db.collection.findOneAndUpdate() (official)](https://www.mongodb.com/docs/manual/reference/method/db.collection.findOneAndUpdate/)
      - [Positional $ Operator (official)](https://www.mongodb.com/docs/manual/reference/operator/update/positional/)
  - Tasks:
    - [ ] Step 1 — Execute targeted field updates.
      - [ ] Fix one book's price with `updateOne` + `$set`, reading the document before and after, and interpret the `matchedCount`/`modifiedCount` result.
      - [ ] Run `updateOne` against a filter matching many documents and confirm only the first match changed — the core one-versus-many distinction.
      - [ ] Apply a 10% discount to every book in one genre with `updateMany` + `$mul`, and restock with `$inc`.
    - [ ] Step 2 — Tour the remaining field operators.
      - [ ] Use `$rename` to fix a misnamed field, `$unset` to remove a deprecated field, and `$currentDate` to stamp `last_modified`.
      - [ ] Use `$min` and `$max` to apply "only lower the price / only raise the rating floor" conditional writes, including one no-op case proving the condition held.
      - [ ] Record in `update-log.md` when `$set` on a missing field creates it — updates can reshape documents, not just revalue them.
    - [ ] Step 3 — Master upsert semantics.
      - [ ] Run the supplier inventory sync as `updateOne(filter, {$set: ...}, {upsert: true})` twice: first run inserts, second run updates — capture `upsertedId` from the first.
      - [ ] Demonstrate `$setOnInsert` for fields that must be written only at creation time (e.g. `created_at`).
      - [ ] Write the rule for when upsert replaces a separate find-then-insert dance and why it is safer under concurrency.
    - [ ] Step 4 — Perform array surgery.
      - [ ] Append with `$push` (a new review comment into a book's `recent_comments`), enforce uniqueness with `$addToSet` (tags), and observe the difference on a duplicate value.
      - [ ] Remove with `$pull` (a specific tag by value) and `$pop` (trim the oldest/newest element).
      - [ ] Update one element inside an array of embedded documents using the positional `$` operator (correct a quantity on a specific line-item matched in the filter).
    - [ ] Step 5 — Use the replace and find-and-modify variants.
      - [ ] `replaceOne` a whole document and record what got lost versus a `$set` — the argument for operator-based updates as the default.
      - [ ] Use `findOneAndUpdate` with `returnDocument: "after"` for an atomic read-modify-return (order status transition) and explain the race it prevents.
      - [ ] Close the log: every change request from the scenario mapped to its operator, each verified by a post-update find.
  - Acceptance Criteria:
    - [ ] Field operators `$set $unset $rename $inc $mul $min $max $currentDate` and array operators `$push $addToSet $pull $pop` plus positional `$` all appear in verified updates.
    - [ ] The upsert sync runs idempotently: insert on first run, clean update on second, with `$setOnInsert` fields untouched.
    - [ ] The `replaceOne` data-loss hazard and the `findOneAndUpdate` atomicity win are both demonstrated and written up.
    - [ ] Every update in the script pairs with a before/after read; no mutation is unverified.

### Project 08 - Deletion and Lifecycle Control

- [ ] Project 08 — Deletion and Lifecycle Control #task #w3schools/mongodb #certificate/mongodb #project/mongodb-08 #category/deletion-and-lifecycle-control [course:: W3Schools MongoDB Course] [certificate:: W3Schools MongoDB Certificate] [project:: MDB-08] [category:: Deletion and Lifecycle Control] [status:: not-started] [priority:: high] [created:: 2026-07-02]
  - Project ID:: MDB-08
  - Category:: Deletion and Lifecycle Control
  - Work type:: build-aware-project
  - Dashboard group:: W3Schools Certificates
  - Dashboard category:: MongoDB
  - Completion rule:: Mark the parent project complete only after all nested project tasks are complete.
  - Objective: Handle destructive operations like a professional: precisely-scoped `deleteOne`/`deleteMany`, a verified backup taken before every irreversible step, a soft-delete alternative pattern, collection drop semantics, and a full drop-and-restore drill proving the environment is never more than one script away from recovery.
  - Scenario: NovaReads must purge discontinued titles, remove a customer's data on request (with their order history anonymized, not destroyed), clear test artifacts, and retire the staging database — all without ever being in a state where a slipped filter destroys unrecoverable data.
  - Build:
    - `scripts/04-deletes.mongodb.js`
    - `backups/` (export dumps)
    - `deletion-runbook.md`
  - Covered W3Schools topics:
    - [MongoDB mongosh Delete](https://www.w3schools.com/mongodb/mongodb_mongosh_delete.php)
    - Supplementary references:
      - [db.collection.deleteMany() (official)](https://www.mongodb.com/docs/manual/reference/method/db.collection.deleteMany/)
      - [mongodump (official)](https://www.mongodb.com/docs/database-tools/mongodump/)
      - [mongoexport (official)](https://www.mongodb.com/docs/database-tools/mongoexport/)
      - [TTL Indexes (official)](https://www.mongodb.com/docs/manual/core/index-ttl/)
  - Tasks:
    - [ ] Step 1 — Establish the backup reflex.
      - [ ] Export the `novareads` collections with `mongodump` or `mongoexport` into `backups/` before any deletion work, and verify the dump files are non-empty and re-importable.
      - [ ] Write the runbook rule: no `deleteMany`, `drop`, or `dropDatabase` without a same-day backup and a count of documents expected to be affected.
      - [ ] Practice one restore into a scratch database and confirm counts match the source.
    - [ ] Step 2 — Delete with precision.
      - [ ] `deleteOne` a single discontinued book targeted by `_id` — the only filter shape that can never over-delete.
      - [ ] Run the same-filter safety drill: before any `deleteMany`, run `countDocuments(filter)` and record the expected kill count; then delete and confirm `deletedCount` matches.
      - [ ] `deleteMany` all reviews below a spam-score threshold and verify surviving counts.
    - [ ] Step 3 — Understand the empty-filter hazard.
      - [ ] On a scratch copy of a collection, run `deleteMany({})` and record that it removes every document but keeps the collection and its indexes.
      - [ ] Contrast with `drop()`, which removes documents, indexes, and the collection itself — then demonstrate it on the scratch copy.
      - [ ] Record the rule of thumb: `deleteMany({})` to empty-but-keep, `drop()` to remove wholesale (and why drop is faster).
    - [ ] Step 4 — Implement the soft-delete alternative.
      - [ ] Handle the customer-erasure request the GDPR-realistic way: anonymize the customer document's personal fields, and flag their reviews `{deleted: true}` instead of destroying order history.
      - [ ] Update the standard read queries from Project 05 to exclude `deleted: true` documents.
      - [ ] Document when soft delete beats hard delete (audit trails, referential integrity, undo) and its costs (query complexity, storage).
    - [ ] Step 5 — Automate expiry and run the final drill.
      - [ ] Create a `sessions` scratch collection with a TTL index and prove documents auto-expire after the configured seconds — deletion without a delete statement.
      - [ ] Retire a scratch database with `dropDatabase()` and confirm its disappearance from `show dbs`.
      - [ ] Run the full recovery drill: drop `novareads`, rebuild via the Project 03 provision + Project 04 seed scripts, and reconcile every collection count against the frozen totals.
  - Acceptance Criteria:
    - [ ] Every destructive operation in the script is preceded by a verified backup and an expected-count check that matches `deletedCount`.
    - [ ] `deleteOne` by `_id`, filtered `deleteMany`, `deleteMany({})`, `drop()`, and `dropDatabase()` are each demonstrated with their differing scopes recorded.
    - [ ] The soft-delete flow anonymizes without destroying history, and standard reads exclude soft-deleted documents.
    - [ ] TTL-based auto-expiry is observed working, and the full drop-and-restore drill ends with counts matching the frozen seed totals.

### Project 09 - Aggregation Analytics I: Pipeline Shaping

- [ ] Project 09 — Aggregation Analytics I: Pipeline Shaping #task #w3schools/mongodb #certificate/mongodb #project/mongodb-09 #category/aggregation-analytics-i-pipeline-shaping [course:: W3Schools MongoDB Course] [certificate:: W3Schools MongoDB Certificate] [project:: MDB-09] [category:: Aggregation Analytics I: Pipeline Shaping] [status:: not-started] [priority:: high] [created:: 2026-07-02]
  - Project ID:: MDB-09
  - Category:: Aggregation Analytics I: Pipeline Shaping
  - Work type:: build-aware-project
  - Dashboard group:: W3Schools Certificates
  - Dashboard category:: MongoDB
  - Completion rule:: Mark the parent project complete only after all nested project tasks are complete.
  - Objective: Internalize the aggregation pipeline as staged document transformation: filter with `$match`, order with `$sort`, page with `$limit`/`$skip`, reshape with `$project` and `$addFields`, and tally with `$count` — proving with experiments that stage order changes both results and performance.
  - Scenario: NovaReads merchandising wants its first analytics: "top 5 priciest fantasy titles", "catalog page views reshaped for the mobile API", and "how many books sit below our margin floor" — each a pipeline, each documented stage by stage so a junior analyst can read what flows between stages.
  - Build:
    - `pipelines/shaping-pipelines.mongodb.js`
    - `pipelines/stage-notes.md`
  - Covered W3Schools topics:
    - [MongoDB Aggregation Pipelines (intro)](https://www.w3schools.com/mongodb/mongodb_aggregations_intro.php)
    - [MongoDB Aggregation $match](https://www.w3schools.com/mongodb/mongodb_aggregations_match.php)
    - [MongoDB Aggregation $sort](https://www.w3schools.com/mongodb/mongodb_aggregations_sort.php)
    - [MongoDB Aggregation $limit](https://www.w3schools.com/mongodb/mongodb_aggregations_limit.php)
    - [MongoDB Aggregation $project](https://www.w3schools.com/mongodb/mongodb_aggregations_project.php)
    - [MongoDB Aggregation $addFields](https://www.w3schools.com/mongodb/mongodb_aggregations_addfields.php)
    - [MongoDB Aggregation $count](https://www.w3schools.com/mongodb/mongodb_aggregations_count.php)
    - Supplementary references:
      - [Aggregation Pipeline Stages Reference (official)](https://www.mongodb.com/docs/manual/reference/operator/aggregation-pipeline/)
      - [$skip (official)](https://www.mongodb.com/docs/manual/reference/operator/aggregation/skip/)
      - [$set / $unset stages (official)](https://www.mongodb.com/docs/manual/reference/operator/aggregation/set/)
  - Tasks:
    - [ ] Step 1 — Build the mental model.
      - [ ] Write (in `stage-notes.md`) the pipeline-as-assembly-line definition: each stage receives documents, transforms them, and passes them on.
      - [ ] Run a single-stage `aggregate([{$match: ...}])` and its `find()` equivalent side by side — same results, different machinery.
      - [ ] List which pipeline stages have find-world cousins ($match→filter, $sort→sort, $limit→limit, $project→projection) and which do not.
    - [ ] Step 2 — Filter and order the flow.
      - [ ] Build the "top 5 priciest fantasy titles" pipeline: `$match` genre → `$sort` price desc → `$limit` 5.
      - [ ] Reorder the stages ($limit before $sort) and record how the answer silently changes — the flagship stage-order lesson.
      - [ ] Add `$skip` between sort and limit to produce page 2 of the ranking, mirroring Project 05's pagination in pipeline form.
    - [ ] Step 3 — Reshape documents mid-flight.
      - [ ] Build the mobile-API shape with `$project`: title, price, and a renamed `genre`→`category`, `_id` excluded.
      - [ ] Compute a new field inside `$project` (price with tax) using an arithmetic expression operator like `$multiply`.
      - [ ] Show inclusion versus exclusion projection in pipelines, and that a `$project` dropping fields early can starve later stages — demonstrate one broken pipeline and fix it.
    - [ ] Step 4 — Enrich with $addFields.
      - [ ] Use `$addFields` to attach a computed `discount_price` while keeping every existing field — contrast with `$project`'s keep-only-what-you-name behavior.
      - [ ] Chain `$addFields` → `$match` on the new field (books whose discounted price still exceeds $20) proving later stages see computed fields.
      - [ ] Note `$set` as the modern alias for `$addFields` and `$unset` for targeted field removal.
    - [ ] Step 5 — Tally and document.
      - [ ] End a filtered pipeline with `$count` to answer the margin-floor question, and compare against `countDocuments()`.
      - [ ] For each of the three scenario pipelines, write the stage-by-stage data-flow note: what a sample document looks like entering and leaving every stage.
      - [ ] Record the performance rule of thumb — `$match` (and `$limit` where possible) as early as the logic allows — with the stage-order experiment as evidence.
  - Acceptance Criteria:
    - [ ] All seven course stages ($match, $sort, $limit, $skip, $project, $addFields, $count) run in purposeful pipelines against the seeded data.
    - [ ] The stage-order experiment documents two orderings of the same stages producing different results.
    - [ ] The $project-starvation failure is demonstrated and fixed, and $addFields-then-$match proves computed fields flow downstream.
    - [ ] Every scenario pipeline has an entering/leaving sample-document trace in the stage notes.

### Project 10 - Aggregation Analytics II: Grouping, Joins, and Materialized Views

- [ ] Project 10 — Aggregation Analytics II: Grouping, Joins, and Materialized Views #task #w3schools/mongodb #certificate/mongodb #project/mongodb-10 #category/aggregation-analytics-ii-grouping-joins-and-materialized-views [course:: W3Schools MongoDB Course] [certificate:: W3Schools MongoDB Certificate] [project:: MDB-10] [category:: Aggregation Analytics II: Grouping, Joins, and Materialized Views] [status:: not-started] [priority:: high] [created:: 2026-07-02]
  - Project ID:: MDB-10
  - Category:: Aggregation Analytics II: Grouping, Joins, and Materialized Views
  - Work type:: build-aware-project
  - Dashboard group:: W3Schools Certificates
  - Dashboard category:: MongoDB
  - Completion rule:: Mark the parent project complete only after all nested project tasks are complete.
  - Objective: Deliver a real business-intelligence suite: `$group` with the full accumulator set, `$unwind` to explode embedded line-items, `$lookup` joins across collections, date-based bucketing, and `$out` materializing a reports collection — three executive reports produced end to end by pipelines alone.
  - Scenario: NovaReads leadership wants a monthly business review pack: revenue by genre, monthly sales trend with average order value, and a "top customers with their order details" join — generated repeatably and materialized into a `reports` collection the dashboard (Project 14) can read cheaply.
  - Build:
    - `pipelines/bi-reports.mongodb.js`
    - `reports` collection (materialized)
    - `pipelines/report-spec.md`
  - Covered W3Schools topics:
    - [MongoDB Aggregation $group](https://www.w3schools.com/mongodb/mongodb_aggregations_group.php)
    - [MongoDB Aggregation $lookup](https://www.w3schools.com/mongodb/mongodb_aggregations_lookup.php)
    - [MongoDB Aggregation $out](https://www.w3schools.com/mongodb/mongodb_aggregations_out.php)
    - Supplementary references:
      - [$unwind (official)](https://www.mongodb.com/docs/manual/reference/operator/aggregation/unwind/)
      - [$group Accumulators (official)](https://www.mongodb.com/docs/manual/reference/operator/aggregation/group/)
      - [Date Expression Operators (official)](https://www.mongodb.com/docs/manual/reference/operator/aggregation/dateToString/)
      - [$merge (official)](https://www.mongodb.com/docs/manual/reference/operator/aggregation/merge/)
  - Tasks:
    - [ ] Step 1 — Group with the full accumulator set.
      - [ ] Group books by genre computing `$sum` (count via `{$sum: 1}`), `$avg` price, `$min`/`$max` price, and `$push` of titles per genre.
      - [ ] Explain the `_id` field's special role in `$group` (the grouping key) including grouping by `_id: null` for whole-collection totals.
      - [ ] Use `$addToSet` versus `$push` on a field with duplicates and record the difference.
    - [ ] Step 2 — Explode embedded arrays with $unwind.
      - [ ] `$unwind` order line-items so each line becomes its own document, and trace one order's before/after shape in the report spec.
      - [ ] Compute true revenue per book: unwind → group by book id → sum quantity × price (via `$multiply`).
      - [ ] Record why revenue math on embedded arrays is wrong without unwinding (accumulators see arrays, not elements).
    - [ ] Step 3 — Bucket by time.
      - [ ] Build the monthly sales trend: group orders by month using `$dateToString` (or `$year`/`$month`) on the order date.
      - [ ] Compute orders count, total revenue, and average order value per month, sorted chronologically.
      - [ ] Verify one month's numbers by hand against a filtered `find()` — pipelines earn trust through reconciliation.
    - [ ] Step 4 — Join collections with $lookup.
      - [ ] Join `orders` to `customers` (localField/foreignField/as) and flatten the resulting single-element array with `$unwind` or `$arrayElemAt`.
      - [ ] Build the "top 5 customers by lifetime spend" report: group orders by customer → sort → limit → lookup customer profile → project a clean shape.
      - [ ] Join `books` to `authors` to produce a denormalized catalog view, and note the modeling echo: what you embed you need not lookup.
    - [ ] Step 5 — Materialize with $out and ship the pack.
      - [ ] Terminate each report pipeline with `$out` into `reports_revenue_by_genre`, `reports_monthly_trend`, and `reports_top_customers` (or one `reports` collection with a `report_type` field — choose and justify).
      - [ ] Re-run a report after new orders are seeded and confirm `$out` fully replaces the target — then note `$merge` as the incremental alternative.
      - [ ] Verify the materialized collections answer the leadership questions with a plain cheap `find()`, and freeze the three report specs.
  - Acceptance Criteria:
    - [ ] `$group` runs with `$sum`, `$avg`, `$min`, `$max`, `$push`, and `$addToSet`, including a whole-collection `_id: null` total.
    - [ ] Line-item revenue is computed correctly via `$unwind`, reconciled by hand for at least one book and one month.
    - [ ] Both `$lookup` joins work and the top-customers report chains group→sort→limit→lookup→project in one pipeline.
    - [ ] All three reports are materialized via `$out`, refresh correctly on re-run, and are readable with a plain find.
    - [ ] The report spec documents every pipeline stage-by-stage.

### Project 11 - Performance Lab: Indexing, explain(), and Atlas Search

- [ ] Project 11 — Performance Lab: Indexing, explain(), and Atlas Search #task #w3schools/mongodb #certificate/mongodb #project/mongodb-11 #category/performance-lab-indexing-explain-and-atlas-search [course:: W3Schools MongoDB Course] [certificate:: W3Schools MongoDB Certificate] [project:: MDB-11] [category:: Performance Lab: Indexing, explain(), and Atlas Search] [status:: not-started] [priority:: high] [created:: 2026-07-02]
  - Project ID:: MDB-11
  - Category:: Performance Lab: Indexing, explain(), and Atlas Search
  - Work type:: build-aware-project
  - Dashboard group:: W3Schools Certificates
  - Dashboard category:: MongoDB
  - Completion rule:: Mark the parent project complete only after all nested project tasks are complete.
  - Objective: Turn query speed from folklore into measurement: capture COLLSCAN baselines with `explain()`, then eliminate them with single-field, compound, and unique indexes; add text search two ways (text index and an Atlas Search index with fuzzy matching); and finish with an index audit that keeps only indexes that pay rent.
  - Scenario: NovaReads' catalog search is slow and title search cannot tolerate typos. You are given one afternoon to make the five hottest queries measurably faster and ship a typo-tolerant "search as you type" backend — with evidence, not vibes, for every index added.
  - Build:
    - `scripts/05-indexes.mongodb.js`
    - `performance-report.md`
  - Covered W3Schools topics:
    - [MongoDB Indexing & Search](https://www.w3schools.com/mongodb/mongodb_indexing_search.php)
    - Supplementary references:
      - [Indexes (official)](https://www.mongodb.com/docs/manual/indexes/)
      - [cursor.explain() (official)](https://www.mongodb.com/docs/manual/reference/method/cursor.explain/)
      - [Compound Indexes (official)](https://www.mongodb.com/docs/manual/core/indexes/index-types/index-compound/)
      - [Text Indexes (official)](https://www.mongodb.com/docs/manual/core/indexes/index-types/index-text/)
      - [Atlas Search (official)](https://www.mongodb.com/docs/atlas/atlas-search/)
  - Tasks:
    - [ ] Step 1 — Capture the baseline.
      - [ ] Pick the five hottest queries from Projects 05–06 (genre listing, price range, customer country, order-by-customer, title search) as the benchmark set.
      - [ ] Run each with `.explain("executionStats")` and record stage (COLLSCAN), documents examined, and execution time in `performance-report.md`.
      - [ ] Write the reading guide: what COLLSCAN vs IXSCAN means and why docs-examined vs docs-returned ratio is the smell to watch.
    - [ ] Step 2 — Add single-field and unique indexes.
      - [ ] `createIndex` on `books.genre` and `books.price`, re-explain the benchmark queries, and record the before/after examined-documents collapse.
      - [ ] Add a unique index on `customers.email`, then attempt a duplicate insert and record the enforcement error — indexes as constraints, not just speed.
      - [ ] List every index with `getIndexes()` and note the always-present `_id` index.
    - [ ] Step 3 — Design a compound index.
      - [ ] Build the compound index serving the "genre filtered, price sorted" catalog query, and show via explain that one index covers both the filter and the sort.
      - [ ] Demonstrate prefix behavior: the compound index also serves genre-only queries but not price-only — verify both with explain.
      - [ ] Record the field-order rule you followed (equality fields before sort/range fields) and the evidence.
    - [ ] Step 4 — Ship text search two ways.
      - [ ] Create a classic text index on title/description, query with `$text` + `$search`, and sort by `textScore` — record its exact-token limitation (no typo tolerance).
      - [ ] Create an Atlas Search index in the Atlas UI, then run a `$search` aggregation with fuzzy options and prove a misspelled title ("harry poter" style) still finds its book.
      - [ ] Write the decision note: classic text index versus Atlas Search versus `$regex` — capability, infrastructure requirements, and when each wins.
    - [ ] Step 5 — Audit and right-size.
      - [ ] Measure one write-path cost: time bulk inserts before and after adding several indexes, recording that every index taxes writes.
      - [ ] Drop any index the benchmark set does not use (`dropIndex`) and justify each keep/drop in the report.
      - [ ] Close the report: final index inventory, per-query before/after table, and the fuzzy-search demo transcript.
  - Acceptance Criteria:
    - [ ] Every benchmark query has recorded before/after explain stats, and all five run as IXSCAN (or $search) afterward.
    - [ ] The unique index demonstrably rejects duplicates, and compound-index prefix behavior is verified in both directions.
    - [ ] Fuzzy Atlas Search returns correct results for a misspelled query; the three-way search decision note is written.
    - [ ] The write-cost measurement exists, and the final index inventory contains no unjustified index.

### Project 12 - Data Integrity Lab: Schema Validation

- [ ] Project 12 — Data Integrity Lab: Schema Validation #task #w3schools/mongodb #certificate/mongodb #project/mongodb-12 #category/data-integrity-lab-schema-validation [course:: W3Schools MongoDB Course] [certificate:: W3Schools MongoDB Certificate] [project:: MDB-12] [category:: Data Integrity Lab: Schema Validation] [status:: not-started] [priority:: high] [created:: 2026-07-02]
  - Project ID:: MDB-12
  - Category:: Data Integrity Lab: Schema Validation
  - Work type:: build-aware-project
  - Dashboard group:: W3Schools Certificates
  - Dashboard category:: MongoDB
  - Completion rule:: Mark the parent project complete only after all nested project tasks are complete.
  - Objective: Put guardrails on the flexible document model: author `$jsonSchema` validators enforcing required fields, BSON types, ranges, enums, and nested-document rules; probe every rejection path; tune `validationAction` and `validationLevel` against legacy data; and retrofit validation onto a live collection with `collMod`.
  - Scenario: A buggy NovaReads app release wrote reviews with missing ratings and string prices. Leadership orders: no malformed document ever lands again — but the existing bad documents must stay readable until the cleanup migration finishes. Exactly the strict-versus-moderate validation problem.
  - Build:
    - `scripts/06-validation.mongodb.js`
    - `validation-policy.md`
  - Covered W3Schools topics:
    - [MongoDB Schema Validation](https://www.w3schools.com/mongodb/mongodb_schema_validation.php)
    - Supplementary references:
      - [Schema Validation (official)](https://www.mongodb.com/docs/manual/core/schema-validation/)
      - [$jsonSchema (official)](https://www.mongodb.com/docs/manual/reference/operator/query/jsonSchema/)
      - [collMod (official)](https://www.mongodb.com/docs/manual/reference/command/collMod/)
  - Tasks:
    - [ ] Step 1 — Author the reviews validator.
      - [ ] Write a `$jsonSchema` for `reviews`: required `book_id`, `customer_id`, `rating`, `created_at`; `rating` as int with `minimum: 1`, `maximum: 5`; `comment` as optional string with `maxLength`.
      - [ ] Create the collection with the validator attached via `db.createCollection("reviews", {validator: ...})` (re-provisioning from Project 03's deliberate deferral).
      - [ ] Include a `description` on every schema property — they become the error messages developers see.
    - [ ] Step 2 — Probe every rejection path.
      - [ ] Attempt inserts that violate each rule one at a time: missing required field, wrong bsonType, rating 6, over-long comment — record each rejection.
      - [ ] Insert one fully valid review proving the happy path still works.
      - [ ] Attempt an `updateOne` that would push a valid document out of compliance and record that updates are validated too.
    - [ ] Step 3 — Add an enum and nested-document rules.
      - [ ] Extend the `orders` design with a validator: `status` restricted by `enum` to `["pending", "paid", "shipped", "delivered", "cancelled"]`.
      - [ ] Validate the embedded line-items array: `bsonType: "array"`, `items` object schema requiring `book_id`, `quantity` (int ≥ 1), and `unit_price` (number ≥ 0).
      - [ ] Test both a bad status and a bad nested line-item to confirm nested enforcement.
    - [ ] Step 4 — Tune action and level against legacy data.
      - [ ] Seed a scratch collection with pre-existing invalid documents, then attach a validator with `validationLevel: "strict"` versus `"moderate"` — demonstrate that moderate lets untouched legacy documents be updated in other fields while strict blocks them.
      - [ ] Switch `validationAction` between `"error"` and `"warn"` and show the warn path accepting the write while logging.
      - [ ] Write the rollout playbook: warn → migrate → strict, mapping each phase to the scenario's cleanup migration.
    - [ ] Step 5 — Retrofit live collections with collMod.
      - [ ] Apply a validator to the existing `books` collection with `collMod` (required title, author_id, price as number ≥ 0) without recreating it.
      - [ ] Fix the string-price offender from Project 06 if it resurfaced, proving the migration path works.
      - [ ] Record every collection's final validation status in `validation-policy.md`: validator summary, level, action, and known exemptions.
  - Acceptance Criteria:
    - [ ] Reviews and orders validators enforce required fields, types, ranges, enum, and nested array-item rules — each with a captured rejection.
    - [ ] Updates, not just inserts, are shown to be validated.
    - [ ] Strict-versus-moderate and error-versus-warn behaviors are demonstrated on legacy data, and the three-phase rollout playbook is written.
    - [ ] `collMod` retrofits validation onto a live collection without data loss, and the policy doc covers every collection.

### Project 13 - Application Integration: Drivers, Node.js CRUD API, and an HTTPS Data Layer

- [ ] Project 13 — Application Integration: Drivers, Node.js CRUD API, and an HTTPS Data Layer #task #w3schools/mongodb #certificate/mongodb #project/mongodb-13 #category/application-integration-drivers-nodejs-crud-api-and-an-https-data-layer [course:: W3Schools MongoDB Course] [certificate:: W3Schools MongoDB Certificate] [project:: MDB-13] [category:: Application Integration: Drivers, Node.js CRUD API, and an HTTPS Data Layer] [status:: not-started] [priority:: high] [created:: 2026-07-02]
  - Project ID:: MDB-13
  - Category:: Application Integration: Drivers, Node.js CRUD API, and an HTTPS Data Layer
  - Work type:: build-aware-project
  - Dashboard group:: W3Schools Certificates
  - Dashboard category:: MongoDB
  - Completion rule:: Mark the parent project complete only after all nested project tasks are complete.
  - Objective: Move every skill out of the shell and into application code: survey the driver ecosystem, connect Node.js to Atlas with proper secret handling, reimplement the full CRUD + aggregation surface through the driver, expose it as a small REST/HTTPS data layer, and prove cross-language portability with a Python spot check.
  - Scenario: NovaReads finally builds its product. The storefront needs a backend: an Express API serving book listings, search, order creation, and the Project 10 reports over HTTPS — the modern replacement for the retired hosted Data API, built with the same driver methods learned in mongosh.
  - Build:
    - `app/package.json`
    - `app/db.js`
    - `app/server.js`
    - `app/.env.example`
    - `app/pycheck.py`
  - Covered W3Schools topics:
    - [MongoDB Drivers](https://www.w3schools.com/mongodb/mongodb_drivers.php)
    - [MongoDB Node.js Database Interaction](https://www.w3schools.com/mongodb/mongodb_nodejs_connect_database.php)
    - [MongoDB Data API](https://www.w3schools.com/mongodb/mongodb_data_api.php)
    - Supplementary references:
      - [Node.js Driver (official)](https://www.mongodb.com/docs/drivers/node/current/)
      - [W3Schools Node.js MongoDB Tutorial](https://www.w3schools.com/nodejs/nodejs_mongodb.asp)
      - [W3Schools Python MongoDB Tutorial](https://www.w3schools.com/python/python_mongodb_getstarted.asp)
      - [Connection String URI Format (official)](https://www.mongodb.com/docs/manual/reference/connection-string/)
  - Tasks:
    - [ ] Step 1 — Survey the driver ecosystem.
      - [ ] Build a four-language driver matrix (Node.js, Python, Java, C#): package name, install command, connect call, and one CRUD call each — from the official driver docs.
      - [ ] Record the core claim of the drivers chapter: the mongosh method vocabulary (`find`, `insertOne`, `updateOne`, `aggregate`, …) carries into every driver.
      - [ ] Note where the hosted Atlas Data API stood (HTTPS access without a driver), that it has been retired, and that this project's Express layer fills the same role.
    - [ ] Step 2 — Connect Node.js to Atlas correctly.
      - [ ] Initialize `app/` with npm, install the `mongodb` driver, and connect using `MongoClient` reading the URI from an environment variable — never a hard-coded secret; ship `.env.example` with a placeholder.
      - [ ] Implement a `ping`/connection check with clean success and failure paths (wrong password, blocked IP) — record both failure messages.
      - [ ] Structure `db.js` to reuse one client/connection pool across the app, and document why connect-per-request is an anti-pattern.
    - [ ] Step 3 — Reimplement the CRUD surface through the driver.
      - [ ] Write functions covering: insertOne + insertMany (new book intake), find with filter/projection/sort/limit (catalog listing), findOne (detail), updateOne with `$set`/`$inc` (price + stock), deleteOne (remove listing).
      - [ ] Run the driver's `aggregate()` executing the Project 10 revenue-by-genre pipeline verbatim, proving pipelines are copy-portable from mongosh.
      - [ ] Handle async correctly throughout (async/await, try/catch, `finally` close where appropriate) — no unhandled promise rejections in a full run.
    - [ ] Step 4 — Expose the HTTPS data layer.
      - [ ] Build Express routes: `GET /books` (with query-string filters for genre and price range), `GET /books/:id`, `POST /orders` (validated against Project 12 rules), and `GET /reports/revenue-by-genre` reading the materialized reports.
      - [ ] Return proper status codes: 200/201 happy paths, 400 for a malformed id or validation rejection, 404 for a missing document.
      - [ ] Exercise every route with curl or a REST client and save the request/response transcript.
    - [ ] Step 5 — Prove portability with Python.
      - [ ] Write `pycheck.py` using PyMongo: connect with the same URI, run one `find` and one aggregation, and print results matching the Node output.
      - [ ] Note the syntax deltas (dict filters, snake_case) against the identical underlying Query API.
      - [ ] Close with the integration README section: how to install, configure the env var, seed, and start the API from scratch.
  - Acceptance Criteria:
    - [ ] The driver matrix covers four languages, and the mongosh→driver method carryover is documented.
    - [ ] The Node app connects via env-var URI with a shared client, and both failure paths are captured.
    - [ ] Every CRUD verb plus a real aggregation runs through the driver with clean async handling.
    - [ ] All four REST routes work with correct status codes, evidenced by a saved transcript, and order creation respects schema validation.
    - [ ] The Python spot check returns results matching Node's for the same queries.

### Project 14 - Visualization: MongoDB Charts Dashboard

- [ ] Project 14 — Visualization: MongoDB Charts Dashboard #task #w3schools/mongodb #certificate/mongodb #project/mongodb-14 #category/visualization-mongodb-charts-dashboard [course:: W3Schools MongoDB Course] [certificate:: W3Schools MongoDB Certificate] [project:: MDB-14] [category:: Visualization: MongoDB Charts Dashboard] [status:: not-started] [priority:: high] [created:: 2026-07-02]
  - Project ID:: MDB-14
  - Category:: Visualization: MongoDB Charts Dashboard
  - Work type:: build-aware-project
  - Dashboard group:: W3Schools Certificates
  - Dashboard category:: MongoDB
  - Completion rule:: Mark the parent project complete only after all nested project tasks are complete.
  - Objective: Ship the executive dashboard on MongoDB Charts: connect the cluster as a data source, build five distinct chart types over live collections and materialized reports, add dashboard-level filtering, and embed a chart into the storefront page — closing the loop from raw documents to stakeholder-visible insight.
  - Scenario: NovaReads leadership wants the Project 10 business-review pack as a live dashboard, not a script printout: revenue by genre at a glance, the monthly trend line, customer geography, a top-books table, and one headline KPI — refreshed from real data and viewable inside the company portal page.
  - Build:
    - Charts dashboard `NovaReads Business Review`
    - `portal/dashboard-embed.html`
    - `charts-spec.md`
  - Covered W3Schools topics:
    - [MongoDB Charts](https://www.w3schools.com/mongodb/mongodb_charts.php)
    - Supplementary references:
      - [MongoDB Charts (official)](https://www.mongodb.com/docs/charts/)
      - [Embedding Charts (official)](https://www.mongodb.com/docs/charts/embedding-charts/)
      - [Charts Dashboard Filtering (official)](https://www.mongodb.com/docs/charts/dashboard-filtering/)
  - Tasks:
    - [ ] Step 1 — Activate Charts and wire the data source.
      - [ ] Activate Charts on the Atlas project, create the `NovaReads Business Review` dashboard, and add the `novareads` database as a data source.
      - [ ] Confirm which collections and materialized report collections are visible to Charts.
      - [ ] Record the access model in `charts-spec.md`: who can view, who can edit.
    - [ ] Step 2 — Build the five core charts.
      - [ ] Bar chart: revenue by genre (from `reports_revenue_by_genre` or a chart-side aggregation — record which and why).
      - [ ] Line chart: monthly order trend; Donut chart: customers by country; Table: top 10 books by revenue; Number card: total lifetime revenue KPI.
      - [ ] For each chart, document in the spec: source collection, field encodings (x/y/category/value), and the aggregation Charts applies.
    - [ ] Step 3 — Shape data inside Charts.
      - [ ] Use a chart-level filter (exclude cancelled orders) and one calculated field (order revenue if not pre-materialized).
      - [ ] Apply sorting and a top-N limit inside the chart builder for the table chart.
      - [ ] Compare chart-side aggregation versus reading Project 10's `$out` collections: freshness, duplication of logic, and load on the cluster — write the trade-off note.
    - [ ] Step 4 — Compose the dashboard.
      - [ ] Arrange the five charts with the KPI card leading, size them into a scannable grid, and title every chart in plain business language.
      - [ ] Add a dashboard-level date-range filter wired to the order-date field and verify every affected chart responds.
      - [ ] Refresh test: insert a new order via the Project 13 API, refresh the dashboard, and watch the numbers move — the end-to-end proof.
    - [ ] Step 5 — Embed and hand off.
      - [ ] Enable embedding for one chart (unauthenticated embed for the learning cluster, noting the authenticated options for production) and place its iframe in `portal/dashboard-embed.html`.
      - [ ] Verify the embedded chart renders in a local browser and documents its refresh behavior.
      - [ ] Finish `charts-spec.md`: dashboard link, per-chart spec, filter setup, embed configuration, and screenshots.
  - Acceptance Criteria:
    - [ ] Five chart types (bar, line, donut, table, number) render correct values verified against Project 10's reports.
    - [ ] The dashboard date filter drives all time-based charts, and the API-insert refresh test shows live data flow.
    - [ ] One chart is embedded and rendering in the portal HTML page.
    - [ ] `charts-spec.md` documents every chart's source, encodings, aggregation, and the chart-side-versus-materialized trade-off.

### Project 15 - W3Schools Practice and Exam Prep Tracker

- [ ] Project 15 — W3Schools Practice and Exam Prep Tracker #task #w3schools/mongodb #certificate/mongodb #project/mongodb-15 #category/w3schools-practice-and-exam-prep-tracker [course:: W3Schools MongoDB Course] [certificate:: W3Schools MongoDB Certificate] [project:: MDB-15] [category:: W3Schools Practice and Exam Prep Tracker] [status:: not-started] [priority:: high] [created:: 2026-07-02]
  - Project ID:: MDB-15
  - Category:: W3Schools Practice and Exam Prep Tracker
  - Work type:: build-aware-project
  - Dashboard group:: W3Schools Certificates
  - Dashboard category:: MongoDB
  - Completion rule:: Mark the parent project complete only after all nested project tasks are complete.
  - Objective: Convert exam preparation from passive review into a measured training program: complete every W3Schools MongoDB exercise and quiz with recorded scores, rebuild the critical command patterns from memory, drill weak chapters to closure against a full syllabus coverage matrix, and pass a self-imposed timed mock gate before booking the certification exam.
  - Scenario: The certification exam is booked for four weeks out. You run yourself like an athlete in training camp: baseline test, targeted drills, measurable score thresholds, and a final go/no-go gate — all logged in the tracker so readiness is a fact, not a feeling.
  - Build:
    - `practice-tracker.md`
    - `mongodb-summary-notes.md`
    - `/command-rebuilds`
  - Covered W3Schools topics:
    - [MongoDB Exercises](https://www.w3schools.com/mongodb/mongodb_exercises.php)
    - [MongoDB Quiz](https://www.w3schools.com/mongodb/mongodb_quiz.php)
    - [MongoDB Syllabus](https://www.w3schools.com/mongodb/mongodb_syllabus.php)
    - [MongoDB Study Plan](https://www.w3schools.com/mongodb/mongodb_study_plan.php)
    - [MongoDB Certificate Exam info](https://www.w3schools.com/mongodb/mongodb_exam.php)
    - [MongoDB Certificate (W3Schools Campus)](https://campus.w3schools.com/products/mongodb-certificate)
    - Supplementary references:
      - [MongoDB Tutorial Home](https://www.w3schools.com/mongodb/index.php)
  - Tasks:
    - [ ] Step 1 — Take the baseline and build the coverage matrix.
      - [ ] Take the full W3Schools MongoDB Quiz cold and record the score, time, and every missed question's topic in `practice-tracker.md`.
      - [ ] Build the coverage matrix: one row per syllabus chapter (Get Started, Query API, Create DB, Create Collection, Insert, Find, Update, Delete, Query Operators, Update Operators, each Aggregation stage, Indexing & Search, Validation, Data API, Drivers, Node.js, Charts) with columns for exercises done, quiz misses, rebuild file, project where practiced, and confidence (1–5).
      - [ ] Mark initial confidence per row from the baseline results.
    - [ ] Step 2 — Clear the exercise gauntlet.
      - [ ] Complete every chapter's exercises on W3Schools, logging first-attempt accuracy per chapter in the matrix.
      - [ ] Re-do from scratch any exercise set with a first-attempt miss, until each chapter clears at 100%.
      - [ ] Cross-check each chapter's exercise topics against this tracker's projects; if an exercise topic was never used in a project, add it to that project's cookbook now.
    - [ ] Step 3 — Rebuild command patterns from memory.
      - [ ] Pick the twelve most exam-relevant patterns: connect string + `use`, `createCollection` with validator, `insertMany`, `find` with projection+sort+limit, a `$in`/comparison filter, an `$and`/`$or` filter, `updateOne` with `$set`/`$inc`, an upsert, `deleteMany` with count check, a `$match`→`$group`→`$sort` pipeline, a `$lookup` join, and `createIndex` + explain.
      - [ ] Rebuild each in `/command-rebuilds` from memory first, then diff against your project scripts and the W3Schools pages, logging what you forgot.
      - [ ] Re-rebuild any pattern with a significant miss after two days' gap.
    - [ ] Step 4 — Run the weak-topic drill loop.
      - [ ] For every matrix row below confidence 4: re-drill (exercise redo + one rebuild + re-read of the chapter), then re-score confidence.
      - [ ] Write one self-invented quiz question per weak topic and answer it cold the next day.
      - [ ] Repeat the loop until no row is below 4.
    - [ ] Step 5 — Distill the summary notes.
      - [ ] Write `mongodb-summary-notes.md`: one compressed section per syllabus chapter — must-know methods, operators, and one gotcha each (e.g. `$elemMatch` trap, projection mixing, stage order, moderate vs strict validation).
      - [ ] Add an interview-prep section: SQL vs MongoDB terms, embed vs reference, find vs aggregate, index trade-offs, ObjectId anatomy, upsert semantics, `$lookup` mechanics.
      - [ ] Keep the whole file skimmable in under 15 minutes — it is the night-before review asset.
    - [ ] Step 6 — Pass the mock-exam gate.
      - [ ] Retake the full quiz under timed, closed-notes conditions; require ≥ 95% two runs in a row on different days.
      - [ ] Review the certificate-exam logistics (format, adaptive grading levels, attempts included, retake policy) on the exam and campus pages and note them in the tracker.
      - [ ] Make the go/no-go call in the tracker: every matrix row ≥ 4 and both mock runs passed → book the exam; otherwise loop back to Step 4.
  - Acceptance Criteria:
    - [ ] The coverage matrix has a completed row for every syllabus chapter with no confidence below 4.
    - [ ] All exercises are logged at 100% cleared; twelve memory-rebuilds exist in `/command-rebuilds` with diff notes.
    - [ ] Two consecutive timed quiz runs score ≥ 95% on different days.
    - [ ] `mongodb-summary-notes.md` covers every chapter and the tracker records an explicit, evidence-backed go/no-go decision.

### Project 16 - Final Capstone: Full-Stack MongoDB Application

- [ ] Project 16 — Final Capstone: Full-Stack MongoDB Application #task #w3schools/mongodb #certificate/mongodb #project/mongodb-16 #category/final-capstone-full-stack-mongodb-application [course:: W3Schools MongoDB Course] [certificate:: W3Schools MongoDB Certificate] [project:: MDB-16] [category:: Final Capstone: Full-Stack MongoDB Application] [status:: not-started] [priority:: high] [created:: 2026-07-02]
  - Project ID:: MDB-16
  - Category:: Final Capstone: Full-Stack MongoDB Application
  - Work type:: build-aware-project
  - Dashboard group:: W3Schools Certificates
  - Dashboard category:: MongoDB
  - Completion rule:: Mark the parent project complete only after all nested project tasks are complete.
  - Objective: Ship a portfolio-grade, greenfield MongoDB application that demonstrates the entire W3Schools MongoDB syllabus in production context — modeling, provisioning, validated collections, seeded data, the full query/update/delete surface, an aggregation reporting suite, an indexing strategy proven with explain plans, Atlas Search, a Node.js REST API, and a Charts dashboard — proven complete by a chapter-by-chapter coverage map and a final audit.
  - Scenario: "ShelfLife", a community library network, commissions its entire platform: catalog with typo-tolerant search, member management, loan tracking with due-date logic, review moderation, staff analytics, and a public dashboard. Built from scratch on a fresh database — no NovaReads reuse — this is the site you show employers and the practical proof you are ready for the certificate exam.
  - Build:
    - `capstone/data-model.md`
    - `capstone/scripts/provision.mongodb.js`
    - `capstone/scripts/seed.mongodb.js`
    - `capstone/scripts/indexes.mongodb.js`
    - `capstone/pipelines/reports.mongodb.js`
    - `capstone/app/server.js`
    - `capstone/app/db.js`
    - `capstone/dashboard/` (Charts dashboard + embed page)
    - `capstone/coverage-map.md`
    - `capstone/retrospective.md`
  - Covered W3Schools topics:
    - [MongoDB HOME](https://www.w3schools.com/mongodb/index.php)
    - [MongoDB Get Started](https://www.w3schools.com/mongodb/mongodb_get_started.php)
    - [MongoDB Query API](https://www.w3schools.com/mongodb/mongodb_query_api.php)
    - [MongoDB mongosh Create Database](https://www.w3schools.com/mongodb/mongodb_mongosh_create_database.php)
    - [MongoDB mongosh Create Collection](https://www.w3schools.com/mongodb/mongodb_mongosh_create_collection.php)
    - [MongoDB mongosh Insert](https://www.w3schools.com/mongodb/mongodb_mongosh_insert.php)
    - [MongoDB mongosh Find](https://www.w3schools.com/mongodb/mongodb_mongosh_find.php)
    - [MongoDB mongosh Update](https://www.w3schools.com/mongodb/mongodb_mongosh_update.php)
    - [MongoDB mongosh Delete](https://www.w3schools.com/mongodb/mongodb_mongosh_delete.php)
    - [MongoDB Query Operators](https://www.w3schools.com/mongodb/mongodb_query_operators.php)
    - [MongoDB Update Operators](https://www.w3schools.com/mongodb/mongodb_update_operators.php)
    - [MongoDB Aggregation Pipelines](https://www.w3schools.com/mongodb/mongodb_aggregations_intro.php)
    - [MongoDB Aggregation $group](https://www.w3schools.com/mongodb/mongodb_aggregations_group.php)
    - [MongoDB Aggregation $limit](https://www.w3schools.com/mongodb/mongodb_aggregations_limit.php)
    - [MongoDB Aggregation $project](https://www.w3schools.com/mongodb/mongodb_aggregations_project.php)
    - [MongoDB Aggregation $sort](https://www.w3schools.com/mongodb/mongodb_aggregations_sort.php)
    - [MongoDB Aggregation $match](https://www.w3schools.com/mongodb/mongodb_aggregations_match.php)
    - [MongoDB Aggregation $addFields](https://www.w3schools.com/mongodb/mongodb_aggregations_addfields.php)
    - [MongoDB Aggregation $count](https://www.w3schools.com/mongodb/mongodb_aggregations_count.php)
    - [MongoDB Aggregation $lookup](https://www.w3schools.com/mongodb/mongodb_aggregations_lookup.php)
    - [MongoDB Aggregation $out](https://www.w3schools.com/mongodb/mongodb_aggregations_out.php)
    - [MongoDB Indexing & Search](https://www.w3schools.com/mongodb/mongodb_indexing_search.php)
    - [MongoDB Schema Validation](https://www.w3schools.com/mongodb/mongodb_schema_validation.php)
    - [MongoDB Data API](https://www.w3schools.com/mongodb/mongodb_data_api.php)
    - [MongoDB Drivers](https://www.w3schools.com/mongodb/mongodb_drivers.php)
    - [MongoDB Node.js Database Interaction](https://www.w3schools.com/mongodb/mongodb_nodejs_connect_database.php)
    - [MongoDB Charts](https://www.w3schools.com/mongodb/mongodb_charts.php)
    - Supplementary references:
      - [MongoDB Manual](https://www.mongodb.com/docs/manual/)
      - [Transactions (official — beyond-syllabus stretch)](https://www.mongodb.com/docs/manual/core/transactions/)
  - Tasks:
    - [ ] Step 1 — Plan it like a client project.
      - [ ] Write the content brief: ShelfLife's branches, membership tiers, catalog domains, loan rules (due dates, renewals, fines), and the five questions staff analytics must answer.
      - [ ] Design the data model — `titles`, `copies`, `members`, `loans`, `reviews` — with every embed/reference decision defended per the Project 02 rules, including the copies-versus-titles split (physical inventory referencing catalog metadata).
      - [ ] Define the `_id`, naming, and BSON-type conventions, then freeze the model document.
    - [ ] Step 2 — Provision with integrity from day one.
      - [ ] Script the database and collections with `$jsonSchema` validators attached at creation: loan status enum, rating ranges, required fields, nested embedded-document rules.
      - [ ] Include one capped `events_log` collection for operational events.
      - [ ] Prove the provisioning script is idempotent and probe at least four validator rejection paths.
    - [ ] Step 3 — Seed a living library.
      - [ ] Script-seed: 40+ titles across genres, 80+ copies across 3 branches, 25+ members, 60+ loans (mix of active, returned, overdue), 50+ reviews — every reference resolving.
      - [ ] Use both `insertOne` and `insertMany`, at least one unordered bulk insert, and one file import.
      - [ ] Freeze expected counts and verify with `countDocuments()`.
    - [ ] Step 4 — Implement the full read/mutation service layer.
      - [ ] Write the query set in mongosh first: catalog browse (projection + sort + skip/limit pagination), member lookup by embedded address field, overdue-loans report using comparison + logical operators, `$elemMatch` on multi-copy holds, and `$exists`/`$type` data-quality sweeps.
      - [ ] Write the mutation set: checkout (`$set` status + `$currentDate`), return (`$set` + `$inc` on copy availability), renewal with `$max` due-date guard, review append with `$push`, member-merge upsert, and hold-queue positional `$` update.
      - [ ] Write the deletion set with the Project 08 discipline: precise filters, expected-count checks, soft-delete for members, and a TTL index expiring stale holds.
    - [ ] Step 5 — Build the analytics suite.
      - [ ] Deliver five pipelines: loans per branch per month ($match→$group with date bucketing→$sort), most-borrowed titles ($unwind→$group→$sort→$limit), member activity join ($lookup members→loans), average rating per title ($group + $avg wired via $lookup to titles), and a KPI rollup materialized with `$out` for the dashboard.
      - [ ] Reconcile at least two pipeline outputs against hand-checked `find()` counts.
      - [ ] Document every pipeline stage-by-stage in the reports script.
    - [ ] Step 6 — Engineer the performance layer.
      - [ ] Capture explain baselines for the five hottest queries, then design the index set: single-field, one compound (filter+sort), one unique (member email), TTL (holds), and re-explain to prove IXSCAN across the board.
      - [ ] Ship typo-tolerant catalog search with an Atlas Search index and a fuzzy `$search` pipeline behind the API's search endpoint.
      - [ ] Publish the before/after performance table and final index inventory with per-index justification.
    - [ ] Step 7 — Ship the API and dashboard.
      - [ ] Build the Node.js/Express API: catalog browse + search, member CRUD, checkout/return/renew endpoints, and reports endpoints — env-var connection, shared client, correct status codes, validation-aware error handling.
      - [ ] Build the Charts dashboard: KPI card, loans trend line, branch comparison bar, genre donut, and top-titles table, with a dashboard date filter; embed one chart in a portal page.
      - [ ] Run the end-to-end proof: checkout a book through the API and watch the dashboard numbers move on refresh.
    - [ ] Step 8 — Prove syllabus coverage.
      - [ ] Build `coverage-map.md`: one row per W3Schools MongoDB tutorial chapter → the capstone artifact (file + line/section) that demonstrates it.
      - [ ] For any chapter not naturally demonstrated (e.g. the retired hosted Data API), add an honest "covered by explainer" entry linking the written note.
      - [ ] Close every gap the map exposes by adding the missing demonstration to the capstone.
    - [ ] Step 9 — Audit, ship, and retrospect.
      - [ ] Run the final audit: full teardown-and-rebuild from scripts on a clean database, every API route exercised, every pipeline re-run, every explain plan re-verified, zero validator or console errors.
      - [ ] Write `retrospective.md`: what each earlier project contributed, the weakest area going into the exam, and the plan to close it.
      - [ ] Confirm Project 15's tracker shows exam-ready status, then mark the capstone — and the course — complete.
  - Acceptance Criteria:
    - [ ] The entire environment rebuilds from scripts alone on a clean cluster, ending with frozen seed counts and zero errors.
    - [ ] The coverage map accounts for every W3Schools MongoDB tutorial chapter with a concrete artifact or labeled explainer.
    - [ ] Validators, indexes (proven by explain), fuzzy search, all five report pipelines, the REST API, and the live dashboard all work end to end, including the API-to-dashboard data-flow proof.
    - [ ] Every mutation follows the verified before/after discipline and every destructive step follows the backup runbook.
    - [ ] The project is portfolio-presentable: a reviewer can trace any syllabus topic to live code in under a minute, and the retrospective records an explicit exam go/no-go.
