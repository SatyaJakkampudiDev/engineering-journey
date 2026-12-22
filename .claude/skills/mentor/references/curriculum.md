# Curriculum: the flow of everything

This is one continuous story, not a list. Each Part answers **one question**, and the answer always raises **the next question**. That's what moves the user forward, and it's why the map at the end comes together easily: every piece was learned as the answer to the previous piece's question.

How to use this file:
- **Order:** the order of the Parts is the learning order. Inside a Part, the order of the topics is the learning order too.
- **The question:** each Part opens with **The question**. Use it as the opening hook when the Part starts.
- **Leads to:** each Part closes with **Leads to**: the question that the next Part answers. Use it as the bridge to the next Part.
- **Checkpoint:** each Part ends with a **Checkpoint: connect the dots**. It adds one layer to the **photo journey** (see below) in `big-picture.md`.
- **Math:** `Math:` topics come just before the topic that needs them. Their notes go in `math/`.
- **New topics:** this map is a starting point, not a limit. When the user asks about something that isn't here, add it to the Part where its question belongs, both here and in the README.

## The spine: the photo journey

One everyday scenario runs through the whole journey:

> **You take a photo on your phone. A minute later it appears in Google Photos on your laptop, and searching "beach" finds it.**

Every Part adds the layer it explains. By the last Part, `big-picture.md` traces this one photo through every layer of technology, from the pixels in the camera sensor to the AI that recognises the beach. That trace is the final map.

Google doesn't publish every detail of how Google Photos works inside. Where the real details aren't public, describe how a system like it is typically built, and say clearly that this is the typical design, not confirmed Google internals.

---

## Part 0: How it all started → `00-history/`
**The question:** How did humans go from counting on their fingers to talking to AI?
- Counting before computers: fingers, tally marks, the abacus
- Mechanical calculators: Pascal, Leibniz
- Babbage, Ada Lovelace, and the first programmable machine
- Electricity, the telegraph and the telephone: sending information over wires
- Radio: sending information without wires
- Turing and the idea of computation
- The first electronic computers (ENIAC), and von Neumann's stored-program idea
- Transistors → integrated circuits → microprocessors, and Moore's law
- Personal computers, operating systems, and the software industry
- ARPANET, TCP/IP, the internet, and the World Wide Web
- Mobile phones from 1G to 5G, and the smartphone
- The cloud era
- The AI era
- **Checkpoint: connect the dots.** Start `big-picture.md` with a timeline: which invention made each later one possible.

**Leads to:** Under all of this history, every computer still runs on one idea: 0s and 1s. **What's actually inside a computer, and how do 0s and 1s become numbers, text, photos and sound?**

## Part 1: Computers from zero → `01-computer-fundamentals/`
**The question:** What's inside a computer, and how do 0s and 1s become everything we see?
- What a computer is: input, processing, memory, storage, output
- Bits and bytes: why computers use 0s and 1s
- Math: Number systems (binary, decimal, hexadecimal) and binary arithmetic
- How numbers are stored: integers, overflow, floating point (why 0.1 + 0.2 ≠ 0.3)
- How text is stored: ASCII, Unicode, UTF-8
- How images are stored: pixels, colour (RGB), resolution, JPEG vs. PNG
- How sound and video are stored, and what compression does
- Math: Boolean logic and truth tables
- Electricity, transistors and logic gates: how a chip adds numbers
- The CPU: instructions, clock speed, cores; Intel vs. AMD vs. Apple/ARM chips
- Memory: registers, cache, RAM, and why RAM forgets when the power goes off
- ROM, firmware, BIOS/UEFI, and how a computer boots
- Storage: hard disks vs. SSDs, and how a file is saved
- The motherboard, buses, ports (USB, HDMI, Thunderbolt) and input/output devices
- GPUs: why games and AI run on them
- How a laptop holds everything while you work: what's in RAM vs. storage
- Screens and cameras: how a camera captures pixels and how a screen shows them
- Math: Exponents and logarithms (KB/MB/GB, and why some things grow so fast)
- **Checkpoint, photo journey layer 1:** light → camera sensor → pixels → bytes → compressed JPEG → saved to the phone's storage. Opening it: storage → RAM → screen pixels.

**Leads to:** Hardware does nothing on its own; it only follows instructions. **How do we write those instructions?**

## Part 2: JavaScript, the language → `02-javascript/`
**The question:** How do we tell a computer what to do?
- What a programming language is: source code, compilers, interpreters
- How JavaScript was born (1995), and where it runs today: browsers, Node, Deno, Bun
- Values and types; variables (`var`, `let`, `const`)
- Operators, type coercion and equality (`==` vs. `===`)
- Control flow: `if`, loops, `switch`
- Functions; scope; closures; hoisting
- Objects and arrays; references vs. copies
- `this` and how it's decided
- Prototypes and classes
- Strings, numbers, dates, and built-in methods
- Array methods: `map`, `filter`, `reduce` and friends
- Error handling
- Modules: CommonJS vs. ES modules
- Callbacks → promises → `async`/`await` (what they are; the internals come later)
- Conventions and clean code: naming, formatting, linting
- TypeScript: why it exists and how its types work
- **Checkpoint, photo journey layer 2:** the Photos app is a program, written in a language. Write a tiny JS program that "saves a photo record" (name, size, date) to show what an app does with data.

**Leads to:** Your program never runs alone. Chrome, Spotify and 100 background tasks run at the same moment. **Who decides which program runs, and who gives each one memory and files?**

## Part 3: Operating systems → `03-operating-systems/`
**The question:** How does one machine run many programs at once and keep them from breaking each other?
- What an operating system does; the kinds (Windows, macOS, Linux, Android, iOS, embedded)
- Unix and Linux: where they came from and their philosophy
- The terminal and the shell: commands, pipes, environment variables
- Shell scripting with Bash
- Program vs. process: what "running" really means
- How many apps run at once: scheduling and context switching
- Cores; concurrency vs. parallelism
- Threads; multithreading, and why it's hard (race conditions, locks, deadlocks)
- How a process gets things done: system calls
- Memory management: virtual memory, the stack and the heap
- Garbage collection: why JS and Java have it, why C uses manual memory, and why Rust uses ownership
- Files, file systems and permissions
- How Chrome tabs work: one process per site, sandboxing, why Chrome uses so much RAM
- Virtual machines and containers (Docker)
- Everyday developer tools: Git and GitHub, package managers (npm, Maven), editors
- **Checkpoint, photo journey layer 3:** the camera app is a process. It asks the OS for the camera (a system call), gets memory, and writes the file through the file system. The upload runs in the background while you use other apps (scheduling).

**Leads to:** Now that you know processes, threads and memory, **how does JavaScript itself actually run, and why does one slow task freeze a Node server?**

## Part 4: JavaScript, the runtime → `02-javascript/` (continued)
**The question:** What really happens when JavaScript runs?
- How V8 runs JavaScript: parsing, bytecode, JIT compilation
- The call stack and the event loop; microtasks vs. macrotasks
- Why JavaScript is single-threaded, and what worker threads are
- What `await` really does (it doesn't block the thread)
- Node.js inside: libuv and the thread pool; blocking the event loop
- Memory and garbage collection in V8; memory leaks
- Streams and buffers
- The browser: the DOM, how a page is rendered, and how browser JS differs from Node
- **Checkpoint, photo journey layer 4:** the upload uses non-blocking I/O, so the app stays responsive. The bytes go out as a stream, not all at once. The Google Photos web page on your laptop is rendered by the browser.

**Leads to:** The photo has to leave your phone and reach a server, maybe on another continent. **How do two computers talk to each other?**

## Part 5: Networks and the internet → `04-networks/`
**The question:** How does data travel from one computer to another, anywhere in the world?
- What a network is: LAN, WAN, the internet
- How data travels: packets, switches, routers; the layers (OSI and TCP/IP)
- The physical internet: cables, fibre optics, undersea cables, ISPs
- IP addresses: IPv4, IPv6, public vs. private, NAT
- Ports, and what `localhost` (127.0.0.1) really is
- TCP vs. UDP
- DNS: how a name becomes an address
- HTTP and HTTPS; TLS and certificates
- What happens when you type a URL and press Enter
- Proxy vs. reverse proxy; load balancers; CDNs
- Firewalls and VPNs
- **Checkpoint, photo journey layer 5:** DNS finds Google's servers → a TCP connection → a TLS handshake → the photo is split into packets → routers and undersea cables → the packets are put back together on the server.

**Leads to:** But your phone has no cable plugged in. **How does data travel through the air?**

## Part 6: Wireless, telecom and devices → `05-wireless-and-telecom/`
**The question:** How do phones, earbuds and satellites send data without wires?
- Radio waves and the spectrum: the base of everything wireless
- Wi-Fi: routers, bands (2.4 / 5 / 6 GHz), how your laptop connects
- Bluetooth: pairing, Bluetooth Low Energy, how earbuds connect
- How a mobile call works: from your voice to the other phone
- SIM cards and eSIM: what's inside, and how the network knows it's you
- Cell towers and mobile networks: how operators like Airtel and Jio cover a city; 2G → 5G
- Mobile data: how the internet reaches your phone
- Landlines and the old telephone network
- Satellites: orbits, GPS, satellite TV dishes, satellite internet
- IoT devices: sensors, smart devices, and how they talk (MQTT)
- **Checkpoint, photo journey layer 6:** phone → Wi-Fi router, or phone → Jio/Airtel tower (with the SIM proving who you are) → the operator's network → the internet. The photo's location tag came from GPS satellites.

**Leads to:** Now data can reach any device. **What do apps actually send to each other, and how is the server side built?**

## Part 7: Web and backend → `06-web-and-backend/`
**The question:** How are apps, websites and APIs built on top of the network?
- Client and server; frontend vs. backend
- How a website works end to end
- Web servers and application servers
- APIs; REST and its conventions (naming, status codes, versioning)
- GraphQL vs. REST
- Real-time: polling, long polling, WebSockets, SSE, webhooks, and when to use each
- Libraries vs. frameworks vs. runtimes (React, Next.js, Express, Hono, Spring Boot, Django)
- Monolith vs. microservices
- Caching: browser, CDN, server, database (Redis)
- Queues and background jobs
- Idempotency and retries
- **Checkpoint, photo journey layer 7:** the app calls an upload API. A microservice stores the photo, a queue triggers thumbnail creation, and your laptop learns about the new photo through a real-time update. Thumbnails are served from a cache or CDN.

**Leads to:** Anyone on the internet can call that API. **How does Google know it's you, and that this photo is yours to see?**

## Part 8: Security → `07-security/`
**The question:** Who are you, and what are you allowed to do?
- Hashing vs. encryption; storing passwords safely
- Cookies and sessions
- Authentication vs. authorization
- JWT: what's inside, and when to use it
- OAuth 2.0 and "Sign in with Google"
- HTTPS and certificates (in depth)
- Common attacks: XSS, CSRF, SQL injection, and how to stop them
- **Checkpoint, photo journey layer 8:** you're signed in to Google (OAuth or a session). Every upload carries a token, the server checks you may write to *your* library, and HTTPS encrypts the photo in transit.

**Leads to:** Google keeps billions of photos and the facts about each one. **Where is all of that stored, and how is it found in milliseconds?**

## Part 9: Databases → `08-databases/`
**The question:** How do apps store data safely and find it fast?
- Why databases exist: files vs. databases
- The relational model: tables, keys, relations
- SQL basics
- Joins and their differences (inner, left, right, full, cross)
- Aggregation: `GROUP BY` and `HAVING`
- Postgres
- Indexes
- Transactions and ACID
- MongoDB and documents; embedding vs. referencing
- Other databases: Redis, Cassandra, Elasticsearch, graph, vector, time-series
- SQL vs. NoSQL: how to choose
- The N+1 problem
- **Checkpoint, photo journey layer 9:** the photo's bytes go to object storage. Its metadata (owner, time, location, albums) goes in a database, with an index on owner and date so your library loads fast.

**Leads to:** You've seen a backend through JavaScript. But Google, banks and Android use Java, Go, C++ and Python. **Why are there so many languages, and which one fits which job?**

## Part 10: Java and other languages → `09-java/` and `10-languages/`
**The question:** Why so many languages, and when do you use which?
- Java from zero: the JVM, types, classes, collections
- Object-oriented programming, done properly
- Java concurrency: real threads, compared with the JS event loop
- How languages differ: compiled vs. interpreted vs. JIT; static vs. dynamic typing
- Memory management compared: C, C++, Java, JavaScript, Go, Rust
- The tour of languages: C/C++, Python, Go, Rust, Kotlin, Swift, C#, PHP, Ruby. What each is for, and where it's used in real life.
- Choosing the right language for a job
- Low-level design: SOLID and design patterns
- **Checkpoint, photo journey layer 10:** the Android app is written in Kotlin/Java, the iPhone app in Swift, image processing in C++, the backend services in Java/Go/C++, and the ML in Python. Each was picked for a reason.

**Leads to:** Most people use these apps on a phone. **How do mobile apps work, and how do they sync in the background?**

## Part 11: Mobile apps → `12-mobile/`
**The question:** How do apps on your phone work?
- How mobile apps work: native (Swift, Kotlin) vs. cross-platform (React Native, Flutter) vs. web apps
- App lifecycle, permissions, and the app stores
- Push notifications: how a message reaches a sleeping phone
- How an app talks to its backend; offline mode and background sync
- **Checkpoint, photo journey layer 11:** the app asked permission for the camera and photos. It syncs in the background, even when closed, and your laptop tab was notified that a new photo arrived.

**Leads to:** All these servers, databases and queues have to physically live somewhere. **Where, and who runs them?**

## Part 12: Cloud → `13-cloud/`
**The question:** Where do servers live, and how do companies rent them?
- What "the cloud" is: data centres and virtualisation
- IaaS, PaaS, SaaS, serverless
- AWS core services: EC2, Lambda, S3, RDS, DynamoDB, SQS, IAM, VPC, CloudFront
- Azure and GCP equivalents, and Cloudflare (Workers ↔ Lambda, R2 ↔ S3)
- Docker and Kubernetes in production
- CI/CD basics (the full pipeline is covered in *How software gets built*)
- Cloud costs
- **Checkpoint, photo journey layer 12:** all of it runs in Google's data centres. The photo is copied to several zones, so a fire in one building loses nothing. Containers are scheduled by Kubernetes-style systems.

**Leads to:** You can now run software in the cloud. But Google Photos is built by hundreds of engineers who ship changes every week without breaking it for a billion people. **How do teams plan, build, test, ship and run software?**

## Part 13: How software gets built: the SDLC and engineering practices → `14-sdlc/`
**The question:** How do real teams turn an idea into reliable software, and keep it running?
- What the SDLC (software development life cycle) is, and why projects fail without one
- The phases: requirements → design → build → test → deploy → maintain
- Models: Waterfall, V-model, iterative, Agile; Scrum vs. Kanban; how real teams actually work
- Requirements: user stories, acceptance criteria, PRDs
- Design documents, RFCs and architecture decision records (ADRs)
- Estimation and planning: story points, sprints, roadmaps, Jira-style boards
- Git workflows: branching strategies (GitFlow vs. trunk-based), pull requests, code review
- Testing in depth: the test pyramid (unit, integration, end-to-end), TDD, mocks, test coverage
- Code quality: linting, formatting, static analysis, clean code, refactoring, technical debt
- CI/CD pipelines in depth: build → test → scan → deploy
- Environments: local, dev, staging, production; configuration and secrets; feature flags
- Deployment strategies: rolling, blue-green, canary; rollbacks
- Versioning and releases: semantic versioning, changelogs
- Monitoring, logging and alerting; SLIs, SLOs and SLAs
- Incidents: on-call, incident response, blameless postmortems
- DevOps and SRE: what they are and how they differ
- Security in the SDLC (DevSecOps): dependency scanning, secret scanning, threat modelling
- Documentation: READMEs, API docs, runbooks
- **Checkpoint, photo journey layer 13:** how a new Google Photos feature ships. Idea → PRD → design doc → code → review → tests → CI → canary release to 1% of users → monitoring → full rollout, with a rollback ready if errors rise.

**Leads to:** One upload is easy, and now you know how teams ship safely. **How do you design a system that works for a billion users at once?**

## Part 14: System design, and how everyday apps work → `15-system-design/`
**The question:** How do the apps we use every day work at massive scale?
- Math: Probability and statistics (percentiles like p99)
- Scaling, load balancing, replication, sharding, consistency, queues
- Back-of-the-envelope estimation
- System design interviews: a step-by-step framework
- **How everyday apps work:**
  - Google Photos: upload, sync, storage, thumbnails, and face and object search
  - WhatsApp messaging
  - UPI payments
  - YouTube streaming
  - Google Maps
  - Google Search
- **Checkpoint, photo journey layer 14:** the full design of Google Photos, drawn as one system diagram. Every box links back to the Part that explains it.

**Leads to:** Searching "beach" found the photo, but no one ever typed "beach". **How did a machine learn what a beach looks like?**

## Part 15: AI → `16-ai/`
**The question:** How do machines learn?
- AI vs. ML vs. deep learning
- Math: Linear algebra (vectors, matrices)
- Math: Calculus basics (gradients)
- How a neural network learns
- Computer vision: how Google Photos recognises faces and objects
- How LLMs work: tokens, embeddings, transformers
- Embeddings and vector databases
- RAG (retrieval-augmented generation)
- AI agents
- **Checkpoint, photo journey layer 15:** a vision model turns the photo into labels and an embedding (a list of numbers). Searching "beach" compares your words' embedding with the photos' embeddings in a vector index. This completes the photo journey.

**Leads to:** You understand how it all works. **How do you make computers do your own repetitive work?**

## Part 16: Automation and scripting → `17-automation/`
**The question:** How do you make software do your boring work for you?
- Google Apps Script in Docs and Sheets
- Excel formulas, macros (VBA) and Office Scripts
- Automating everyday work: scripts, cron, and tools like n8n and Zapier
- **Final checkpoint, the full map:** the user traces the whole photo journey in their own words, from light hitting the sensor to "beach" in search results, naming every layer. Then they trace a second scenario on their own, such as making a UPI payment or a phone call, to prove the map works for anything.

**Leads to:** You understand how it all works. **How do you prove that in an interview?**

## Part 17: Interview readiness → `18-interviews/`
**The question:** How do you show everything you know when it counts?
- How tech interviews work: the rounds (DSA, low-level design, system design, behavioural) and what each one tests
- The DSA round: understand → clarify → brute force → optimise → code → test, said out loud
- The low-level design round: classes, relationships, patterns, extensibility
- The system design round: requirements → estimates → API → data model → architecture → deep dives → trade-offs
- The behavioural round: STAR stories built from real projects
- Explaining your own projects in depth: the capstone and day-job work
- Mock interviews: mixed questions across every Part, at increasing difficulty
- **Checkpoint:** a full mock interview loop across all four rounds, with written feedback on each

Interview questions also close **every** topic note throughout the journey, so preparation builds up from the first day, not just in this Part.

---

## Alongside the whole way: DSA in Java → `11-dsa/`

About an hour a day, next to the main path. It starts after the user has done Java basics from the *Java from zero* note, which can be pulled forward for this purpose.

1. Math: Exponents and logarithms
2. Big-O
3. Arrays and hashing
4. Two pointers
5. Sliding window
6. Stacks
7. Queues
8. Binary search
9. Math: Proofs and induction
10. Recursion
11. Sorting
12. Linked lists
13. Trees
14. Tries
15. Heaps
16. Math: Counting and combinatorics
17. Backtracking
18. Math: Graph theory
19. BFS/DFS
20. Graphs
21. Greedy algorithms
22. Intervals
23. Dynamic programming
24. Bit manipulation
