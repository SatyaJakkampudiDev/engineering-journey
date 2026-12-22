# Engineering Journey: everything, from zero

This folder is your path through **all of software and technology**, from counting on fingers to today's AI. It's one continuous story. Each **Part** answers one question, and its answer raises the question the next Part answers. At the end of every Part, a **checkpoint** adds one layer to [big-picture.md](big-picture.md), which follows a single photo from your phone's camera all the way to a Google Photos search for "beach". When the last layer is in, that file is your map of everything.

**How each topic works:** read the note → ask doubts (each one is answered and saved into the note) → write **My explanation** at the bottom *without looking* → ask for a review → move on. The interview questions at the end of each note have their answers hidden, so try each one first.

| Say this | What happens |
|---|---|
| any doubt, however casual ("didnt get place value") | Answered simply, then in depth, and saved into the right note |
| "next topic" | The next note on the roadmap gets written |
| "review my explanation" | Feedback on what you wrote, and the topic gets ticked |
| "quiz me" | 5 questions, one at a time, mixing in older topics |
| "where am I" | Your current Part, how far the photo has travelled, and what's next |

Status words in each note: `not started` → `reading` → `reviewed`. A `stub` note holds only doubts until its full note gets written.

---

## Roadmap

### Part 0: How it all started → `00-history/`
**The question:** How did humans go from counting on their fingers to talking to AI?

- [ ] [Counting before computers: fingers, tally marks, the abacus](00-history/01-counting-before-computers.md)
- [ ] Mechanical calculators: Pascal, Leibniz
- [ ] Babbage, Ada Lovelace, and the first programmable machine
- [ ] Electricity, the telegraph and the telephone: sending information over wires
- [ ] Radio: sending information without wires
- [ ] Turing and the idea of computation
- [ ] The first electronic computers (ENIAC), and von Neumann's stored-program idea
- [ ] Transistors → integrated circuits → microprocessors, and Moore's law
- [ ] Personal computers, operating systems, and the software industry
- [ ] ARPANET, TCP/IP, the internet, and the World Wide Web
- [ ] Mobile phones from 1G to 5G, and the smartphone
- [ ] The cloud era
- [ ] The AI era
- [ ] **Checkpoint:** start `big-picture.md` with a timeline of which invention made each later one possible

**Leads to:** Under all of this history, every computer still runs on one idea: 0s and 1s. *What's actually inside a computer, and how do 0s and 1s become numbers, text, photos and sound?*

### Part 1: Computers from zero → `01-computer-fundamentals/`
**The question:** What's inside a computer, and how do 0s and 1s become everything we see?

- [ ] What a computer is: input, processing, memory, storage, output
- [ ] Bits and bytes: why computers use 0s and 1s
- [ ] Math: Number systems (binary, decimal, hexadecimal) and binary arithmetic
- [ ] How numbers are stored: integers, overflow, floating point (why 0.1 + 0.2 ≠ 0.3)
- [ ] How text is stored: ASCII, Unicode, UTF-8
- [ ] How images are stored: pixels, colour (RGB), resolution, JPEG vs. PNG
- [ ] How sound and video are stored, and what compression does
- [ ] Math: Boolean logic and truth tables
- [ ] Electricity, transistors and logic gates: how a chip adds numbers
- [ ] The CPU: instructions, clock speed, cores; Intel vs. AMD vs. Apple/ARM chips
- [ ] Memory: registers, cache, RAM, and why RAM forgets when the power goes off
- [ ] ROM, firmware, BIOS/UEFI, and how a computer boots
- [ ] Storage: hard disks vs. SSDs, and how a file is saved
- [ ] The motherboard, buses, ports (USB, HDMI, Thunderbolt) and input/output devices
- [ ] GPUs: why games and AI run on them
- [ ] How a laptop holds everything while you work: what's in RAM vs. storage
- [ ] Screens and cameras: how a camera captures pixels and how a screen shows them
- [ ] Math: Exponents and logarithms (KB/MB/GB, and why some things grow so fast)
- [ ] **Checkpoint, photo journey layer 1:** light → camera sensor → pixels → bytes → JPEG → phone storage; and back out to the screen

**Leads to:** Hardware does nothing on its own; it only follows instructions. *How do we write those instructions?*

### Part 2: JavaScript, the language → `02-javascript/`
**The question:** How do we tell a computer what to do?

- [ ] What a programming language is: source code, compilers, interpreters
- [ ] How JavaScript was born (1995), and where it runs today: browsers, Node, Deno, Bun
- [ ] Values and types; variables (`var`, `let`, `const`)
- [ ] Operators, type coercion and equality (`==` vs. `===`)
- [ ] Control flow: `if`, loops, `switch`
- [ ] Functions; scope; closures; hoisting
- [ ] Objects and arrays; references vs. copies
- [ ] `this` and how it's decided
- [ ] Prototypes and classes
- [ ] Strings, numbers, dates, and built-in methods
- [ ] Array methods: `map`, `filter`, `reduce` and friends
- [ ] Error handling
- [ ] Modules: CommonJS vs. ES modules
- [ ] Callbacks → promises → `async`/`await`
- [ ] Conventions and clean code: naming, formatting, linting
- [ ] TypeScript: why it exists and how its types work
- [ ] **Checkpoint, photo journey layer 2:** a tiny JS program that "saves a photo record"

**Leads to:** Your program never runs alone. *Who decides which program runs, and who gives each one memory and files?*

### Part 3: Operating systems → `03-operating-systems/`
**The question:** How does one machine run many programs at once and keep them from breaking each other?

- [ ] What an operating system does; the kinds (Windows, macOS, Linux, Android, iOS, embedded)
- [ ] Unix and Linux: where they came from and their philosophy
- [ ] The terminal and the shell: commands, pipes, environment variables
- [ ] Shell scripting with Bash
- [ ] Program vs. process: what "running" really means
- [ ] How many apps run at once: scheduling and context switching
- [ ] Cores; concurrency vs. parallelism
- [ ] Threads; multithreading, and why it's hard (race conditions, locks, deadlocks)
- [ ] How a process gets things done: system calls
- [ ] Memory management: virtual memory, the stack and the heap
- [ ] Garbage collection: why JS and Java have it, why C uses manual memory, and why Rust uses ownership
- [ ] Files, file systems and permissions
- [ ] How Chrome tabs work: one process per site, sandboxing, why Chrome uses so much RAM
- [ ] Virtual machines and containers (Docker)
- [ ] Everyday developer tools: Git and GitHub, package managers (npm, Maven), editors
- [ ] **Checkpoint, photo journey layer 3:** the camera app as a process: system calls, memory, the file system, background upload

**Leads to:** *How does JavaScript itself actually run, and why does one slow task freeze a Node server?*

### Part 4: JavaScript, the runtime → `02-javascript/` (continued)
**The question:** What really happens when JavaScript runs?

- [ ] How V8 runs JavaScript: parsing, bytecode, JIT compilation
- [ ] The call stack and the event loop; microtasks vs. macrotasks
- [ ] Why JavaScript is single-threaded, and what worker threads are
- [ ] What `await` really does (it doesn't block the thread)
- [ ] Node.js inside: libuv and the thread pool; blocking the event loop
- [ ] Memory and garbage collection in V8; memory leaks
- [ ] Streams and buffers
- [ ] The browser: the DOM, how a page is rendered, and how browser JS differs from Node
- [ ] **Checkpoint, photo journey layer 4:** non-blocking upload, streamed bytes, the Google Photos page rendered in the browser

**Leads to:** *How do two computers talk to each other?*

### Part 5: Networks and the internet → `04-networks/`
**The question:** How does data travel from one computer to another, anywhere in the world?

- [ ] What a network is: LAN, WAN, the internet
- [ ] How data travels: packets, switches, routers; the layers (OSI and TCP/IP)
- [ ] The physical internet: cables, fibre optics, undersea cables, ISPs
- [ ] IP addresses: IPv4, IPv6, public vs. private, NAT
- [ ] Ports, and what `localhost` (127.0.0.1) really is
- [ ] TCP vs. UDP
- [ ] DNS: how a name becomes an address
- [ ] HTTP and HTTPS; TLS and certificates
- [ ] What happens when you type a URL and press Enter
- [ ] Proxy vs. reverse proxy; load balancers; CDNs
- [ ] Firewalls and VPNs
- [ ] **Checkpoint, photo journey layer 5:** DNS → TCP → TLS → packets → routers and undersea cables → the server

**Leads to:** *How does data travel through the air?*

### Part 6: Wireless, telecom and devices → `05-wireless-and-telecom/`
**The question:** How do phones, earbuds and satellites send data without wires?

- [ ] Radio waves and the spectrum: the base of everything wireless
- [ ] Wi-Fi: routers, bands (2.4 / 5 / 6 GHz), how your laptop connects
- [ ] Bluetooth: pairing, Bluetooth Low Energy, how earbuds connect
- [ ] How a mobile call works: from your voice to the other phone
- [ ] SIM cards and eSIM: what's inside, and how the network knows it's you
- [ ] Cell towers and mobile networks: how Airtel and Jio cover a city; 2G → 5G
- [ ] Mobile data: how the internet reaches your phone
- [ ] Landlines and the old telephone network
- [ ] Satellites: orbits, GPS, satellite TV dishes, satellite internet
- [ ] IoT devices: sensors, smart devices, and how they talk (MQTT)
- [ ] **Checkpoint, photo journey layer 6:** phone → Wi-Fi or Jio/Airtel tower (SIM proves it's you) → the internet; GPS tags the photo's location

**Leads to:** *What do apps actually send to each other, and how is the server side built?*

### Part 7: Web and backend → `06-web-and-backend/`
**The question:** How are apps, websites and APIs built on top of the network?

- [ ] Client and server; frontend vs. backend
- [ ] How a website works end to end
- [ ] Web servers and application servers
- [ ] APIs; REST and its conventions (naming, status codes, versioning)
- [ ] GraphQL vs. REST
- [ ] Real-time: polling, long polling, WebSockets, SSE, webhooks, and when to use each
- [ ] Libraries vs. frameworks vs. runtimes (React, Next.js, Express, Hono, Spring Boot, Django)
- [ ] Monolith vs. microservices
- [ ] Caching: browser, CDN, server, database (Redis)
- [ ] Queues and background jobs
- [ ] Idempotency and retries
- [ ] **Checkpoint, photo journey layer 7:** upload API → storage service → queue → thumbnails → real-time update to your laptop → CDN

**Leads to:** *How does Google know it's you, and that this photo is yours to see?*

### Part 8: Security → `07-security/`
**The question:** Who are you, and what are you allowed to do?

- [ ] Hashing vs. encryption; storing passwords safely
- [ ] Cookies and sessions
- [ ] Authentication vs. authorization
- [ ] JWT: what's inside, and when to use it
- [ ] OAuth 2.0 and "Sign in with Google"
- [ ] HTTPS and certificates (in depth)
- [ ] Common attacks: XSS, CSRF, SQL injection, and how to stop them
- [ ] **Checkpoint, photo journey layer 8:** signed in, a token on every upload, permission checks, HTTPS in transit

**Leads to:** *Where is all of that stored, and how is it found in milliseconds?*

### Part 9: Databases → `08-databases/`
**The question:** How do apps store data safely and find it fast?

- [ ] Why databases exist: files vs. databases
- [ ] The relational model: tables, keys, relations
- [ ] SQL basics
- [ ] Joins and their differences (inner, left, right, full, cross)
- [ ] Aggregation: `GROUP BY` and `HAVING`
- [ ] Postgres
- [ ] Indexes
- [ ] Transactions and ACID
- [ ] MongoDB and documents; embedding vs. referencing
- [ ] Other databases: Redis, Cassandra, Elasticsearch, graph, vector, time-series
- [ ] SQL vs. NoSQL: how to choose
- [ ] The N+1 problem
- [ ] **Checkpoint, photo journey layer 9:** bytes in object storage, metadata in a database, indexed by owner and date

**Leads to:** *Why are there so many languages, and which one fits which job?*

### Part 10: Java and other languages → `09-java/` and `10-languages/`
**The question:** Why so many languages, and when do you use which?

- [ ] Java from zero: the JVM, types, classes, collections
- [ ] Object-oriented programming, done properly
- [ ] Java concurrency: real threads, compared with the JS event loop
- [ ] How languages differ: compiled vs. interpreted vs. JIT; static vs. dynamic typing
- [ ] Memory management compared: C, C++, Java, JavaScript, Go, Rust
- [ ] The tour of languages: C/C++, Python, Go, Rust, Kotlin, Swift, C#, PHP, Ruby, and where each is used in real life
- [ ] Choosing the right language for a job
- [ ] Low-level design: SOLID and design patterns
- [ ] **Checkpoint, photo journey layer 10:** Kotlin/Java, Swift, C++, Java/Go, Python: which part of Google Photos uses which, and why

**Leads to:** *How do mobile apps work, and how do they sync in the background?*

### Part 11: Mobile apps → `12-mobile/`
**The question:** How do apps on your phone work?

- [ ] How mobile apps work: native (Swift, Kotlin) vs. cross-platform (React Native, Flutter) vs. web apps
- [ ] App lifecycle, permissions, and the app stores
- [ ] Push notifications: how a message reaches a sleeping phone
- [ ] How an app talks to its backend; offline mode and background sync
- [ ] **Checkpoint, photo journey layer 11:** permissions, background sync, notifying the laptop

**Leads to:** *Where do all these servers live, and who runs them?*

### Part 12: Cloud → `13-cloud/`
**The question:** Where do servers live, and how do companies rent them?

- [ ] What "the cloud" is: data centres and virtualisation
- [ ] IaaS, PaaS, SaaS, serverless
- [ ] AWS core services: EC2, Lambda, S3, RDS, DynamoDB, SQS, IAM, VPC, CloudFront
- [ ] Azure and GCP equivalents, and Cloudflare (Workers ↔ Lambda, R2 ↔ S3)
- [ ] Docker and Kubernetes in production
- [ ] CI/CD basics
- [ ] Cloud costs
- [ ] **Checkpoint, photo journey layer 12:** data centres, copies across zones, containers scheduled at scale

**Leads to:** *How do teams plan, build, test, ship and run software?*

### Part 13: How software gets built → `14-sdlc/`
**The question:** How do real teams turn an idea into reliable software, and keep it running?

- [ ] What the SDLC is, and why projects fail without one
- [ ] The phases: requirements → design → build → test → deploy → maintain
- [ ] Models: Waterfall, V-model, iterative, Agile; Scrum vs. Kanban; how real teams actually work
- [ ] Requirements: user stories, acceptance criteria, PRDs
- [ ] Design documents, RFCs and architecture decision records (ADRs)
- [ ] Estimation and planning: story points, sprints, roadmaps, Jira-style boards
- [ ] Git workflows: GitFlow vs. trunk-based, pull requests, code review
- [ ] Testing in depth: the test pyramid, TDD, mocks, coverage
- [ ] Code quality: linting, formatting, static analysis, refactoring, technical debt
- [ ] CI/CD pipelines in depth: build → test → scan → deploy
- [ ] Environments: local, dev, staging, production; config and secrets; feature flags
- [ ] Deployment strategies: rolling, blue-green, canary; rollbacks
- [ ] Versioning and releases: semantic versioning, changelogs
- [ ] Monitoring, logging and alerting; SLIs, SLOs and SLAs
- [ ] Incidents: on-call, incident response, blameless postmortems
- [ ] DevOps and SRE
- [ ] Security in the SDLC (DevSecOps)
- [ ] Documentation: READMEs, API docs, runbooks
- [ ] **Checkpoint, photo journey layer 13:** how a new Google Photos feature ships, from PRD to canary to full rollout

**Leads to:** *How do you design a system that works for a billion users at once?*

### Part 14: System design, and how everyday apps work → `15-system-design/`
**The question:** How do the apps we use every day work at massive scale?

- [ ] Math: Probability and statistics (percentiles like p99)
- [ ] Scaling, load balancing, replication, sharding, consistency, queues
- [ ] Back-of-the-envelope estimation
- [ ] System design interviews: a step-by-step framework
- [ ] How Google Photos works: upload, sync, storage, thumbnails, face and object search
- [ ] How WhatsApp messaging works
- [ ] How UPI payments work
- [ ] How YouTube streaming works
- [ ] How Google Maps works
- [ ] How Google Search works
- [ ] **Checkpoint, photo journey layer 14:** Google Photos as one system diagram

**Leads to:** *How did a machine learn what a beach looks like?*

### Part 15: AI → `16-ai/`
**The question:** How do machines learn?

- [ ] AI vs. ML vs. deep learning
- [ ] Math: Linear algebra (vectors, matrices)
- [ ] Math: Calculus basics (gradients)
- [ ] How a neural network learns
- [ ] Computer vision: how Google Photos recognises faces and objects
- [ ] How LLMs work: tokens, embeddings, transformers
- [ ] Embeddings and vector databases
- [ ] RAG (retrieval-augmented generation)
- [ ] AI agents
- [ ] **Checkpoint, photo journey layer 15:** labels, embeddings and vector search find "beach"

**Leads to:** *How do you make computers do your own repetitive work?*

### Part 16: Automation and scripting → `17-automation/`
**The question:** How do you make software do your boring work for you?

- [ ] Google Apps Script in Docs and Sheets
- [ ] Excel formulas, macros (VBA) and Office Scripts
- [ ] Automating everyday work: scripts, cron, n8n and Zapier
- [ ] **Final checkpoint, the full map:** trace the whole photo journey in your own words, then a second scenario (a UPI payment or a phone call) on your own

**Leads to:** *How do you prove all this in an interview?*

### Part 17: Interview readiness → `18-interviews/`
**The question:** How do you show everything you know when it counts?

- [ ] How tech interviews work: the rounds and what each one tests
- [ ] The DSA round: understand → clarify → brute force → optimise → code → test, out loud
- [ ] The low-level design round
- [ ] The system design round
- [ ] The behavioural round: STAR stories
- [ ] Explaining your own projects in depth
- [ ] Mock interviews across every Part
- [ ] **Checkpoint:** a full mock interview loop across all four rounds, with written feedback

---

### Alongside the whole way: DSA in Java → `11-dsa/`
About an hour a day, next to the main path. It starts once *Java from zero* is done (that note can be pulled forward).

- [ ] Math: Exponents and logarithms
- [ ] Big-O
- [ ] Arrays and hashing
- [ ] Two pointers
- [ ] Sliding window
- [ ] Stacks
- [ ] Queues
- [ ] Binary search
- [ ] Math: Proofs and induction
- [ ] Recursion
- [ ] Sorting
- [ ] Linked lists
- [ ] Trees
- [ ] Tries
- [ ] Heaps
- [ ] Math: Counting and combinatorics
- [ ] Backtracking
- [ ] Math: Graph theory
- [ ] BFS/DFS
- [ ] Graphs
- [ ] Greedy algorithms
- [ ] Intervals
- [ ] Dynamic programming
- [ ] Bit manipulation
