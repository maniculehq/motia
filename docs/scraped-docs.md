# Motia — Scraped Documentation

**Source:** https://motia.dev
**Pages scraped:** 12
**Total characters:** 55459

---

## Install flyctl · Fly Docs

**URL:** https://fly.io/docs/hands-on/install-flyctl/

Install flyctl · Fly Docs
Skip to content
---
title: Install flyctl
layout: docs
nav: flyctl
redirect_from:
- /docs/getting-started/installing-flyctl/
- /docs/flyctl/installing/
- /docs/hands-on/installing/
- /docs/hands-on/install-flyctl/
---
<%= partial "/docs/partials/docs/flyctl_install" %>
### Next steps
- [Launch an app](/docs/getting-started/launch/)
- [Browse what's possible on Fly.io](/docs/blueprints/)
Install flyctl
flyctl is a command-line utility that lets you work with Fly.io using
fly
commands, from creating your account to deploying your applications. It runs on your local device so you’ll want to install the version that’s appropriate for your operating system.
macOS
If you have the
Homebrew
package manager installed, flyctl can be installed by running:
Wrap text
Copy to clipboard
brew install flyctl
If not, you can run the install script:
Wrap text
Copy to clipboard
curl -L https://fly.io/install.sh | sh
If you used curl to install flyctl, then you need to add the flyctl directory to your shell rc file. Check the output of the install script for the entries to copy and paste into the file. Now you can use the
fly
command from any directory.
Linux
Run the install script:
Wrap text
Copy to clipboard
curl -L https://fly.io/install.sh | sh
Windows
Run the PowerShell install script:
Wrap text
Copy to clipboard
pwsh -Command "iwr https://fly.io/install.ps1 -useb | iex"
If you encounter an error saying the
pwsh
command is not found,
powershell
can be used instead, though we recommend
installing the latest version of PowerShell
.
Next steps
Launch an app
Browse what’s possible on Fly.io
Copy page as markdown
or
Open in ChatGPT
Report an issue
or
edit this page on GitHub
On this page
Copy page as markdown
Open in ChatGPT

---

## Regions · Fly Docs

**URL:** https://fly.io/docs/reference/regions/

Regions · Fly Docs
Skip to content
---
title: Regions
layout: docs
nav: firecracker
---
<figure class="flex justify-center">
<img src="/static/images/regions-new.png" alt="Illustration by Annie Ruygt of servers in different regions with map markers" class="w-full max-w-lg mx-auto">
</figure>
Fly.io runs applications physically close to users: in datacenters around the world, on servers we run ourselves. You can deploy apps in regions worldwide, so your users in Tokyo, São Paulo, or Amsterdam connect to the nearest server through our global Anycast network.
<div class="callout">
Run <code>fly platform regions</code> to get a list of regions.
</div>
## Fly.io Regions
You can host your apps in any of the following regions.
| Region ID | Region Location               | Gateway     |
|-----------|-------------------------------|-------------|
| ams       | Amsterdam, Netherlands        | ✓           |
| arn       | Stockholm, Sweden             | ✓           |
| bom       | Mumbai, India                 | ✓           |
| cdg       | Paris, France                 | ✓           |
| dfw       | Dallas, Texas (US)            | ✓           |
| ewr       | Secaucus, NJ (US)             | ✓           |
| fra       | Frankfurt, Germany            | ✓           |
| gru       | Sao Paulo, Brazil             |             |
| iad       | Ashburn, Virginia (US)        | ✓           |
| jnb       | Johannesburg, South Africa    |             |
| lax       | Los Angeles, California (US)  | ✓           |
| lhr       | London, United Kingdom        | ✓           |
| nrt       | Tokyo, Japan                  | ✓           |
| ord       | Chicago, Illinois (US)        | ✓           |
| sin       | Singapore, Singapore          | ✓           |
| sjc       | San Jose, California (US)     | ✓           |
| syd       | Sydney, Australia             | ✓           |
| yyz       | Toronto, Canada               | ✓           |
- **Gateway regions:** "Gateway" regions also have WireGuard gateways, through which you connect to your organization's private network.
## Discovering your app's region
View the list of Fly.io regions with [`fly platform regions`](/docs/flyctl/platform-regions).
You can see which regions your app is running in with [`fly status`](/docs/flyctl/status/).
[Fly Volumes](/docs/volumes/) and [Fly Machines](/docs/machines/) are tied to the region they're created in.
Learn more about Machine placement and regional capacity in this [guide](/docs/machines/guides-examples/machine-placement/).
When an application instance is started, the three-letter name for the region it's running in is stored in the Machine's `FLY_REGION`  environment variable. This, along with other [Runtime Environment](/docs/machines/runtime-environment/) information, is visible to your app running on that instance.
## Related reading
- [Scaling to multiple regions](/docs/blueprints/resilient-apps-multiple-machines/#scaling-to-multiple-regions) Read our guide for making your app resilient and globally distributed.
- [Cost Management](/docs/about/cost-management/) Find out how region choice, scaling strategy, and app architecture affect your Fly.io bill.
- [Machine Placement and Regional Capacity](/docs/machines/guides-examples/machine-placement/) Learn more about how the choice of region (and region capacity) affects where your Machines land.
- [Dynamic Request Routing with fly‑replay](/docs/networking/dynamic-request-routing/) Check out our guide to routing requests to specific regions or fallbacks using region codes.
Regions
Fly.io runs applications physically close to users: in datacenters around the world, on servers we run ourselves. You can deploy apps in regions worldwide, so your users in Tokyo, São Paulo, or Amsterdam connect to the nearest server through our global Anycast network.
Run
fly platform regions
to get a list of regions.
Fly.io Regions
You can host your apps in any of the following regions.
Wrap text
Region ID
Region Location
Gateway
ams
Amsterdam, Netherlands
✓
arn
Stockholm, Sweden
✓
bom
Mumbai, India
✓
cdg
Paris, France
✓
dfw
Dallas, Texas (US)
✓
ewr
Secaucus, NJ (US)
✓
fra
Frankfurt, Germany
✓
gru
Sao Paulo, Brazil
iad
Ashburn, Virginia (US)
✓
jnb
Johannesburg, South Africa
lax
Los Angeles, California (US)
✓
lhr
London, United Kingdom
✓
nrt
Tokyo, Japan
✓
ord
Chicago, Illinois (US)
✓
sin
Singapore, Singapore
✓
sjc
San Jose, California (US)
✓
syd
Sydney, Australia
✓
yyz
Toronto, Canada
✓
Gateway regions:
“Gateway” regions also have WireGuard gateways, through which you connect to your organization’s private network.
Discovering your app’s region
View the list of Fly.io regions with
fly platform regions
.
You can see which regions your app is running in with
fly status
.
Fly Volumes
and
Fly Machines
are tied to the region they’re created in.
Learn more about Machine placement and regional capacity in this
guide
.
When an application instance is started, the three-letter name for the region it’s running in is stored in the Machine’s
FLY_REGION
environment variable. This, along with other
Runtime Environment
information, is visible to your app running on that instance.
Related reading
Scaling to multiple regions
Read our guide for making your app resilient and globally distributed.
Cost Management
Find out how region choice, scaling strategy, and app architecture affect your Fly.io bill.
Machine Placement and Regional Capacity
Learn more about how the choice of region (and region capacity) affects where your Machines land.
Dynamic Request Routing with fly‑replay
Check out our guide to routing requests to specific regions or fallbacks using region codes.
Copy page as markdown
or
Open in ChatGPT
Report an issue
or
edit this page on GitHub
On this page
Copy page as markdown
Open in ChatGPT

---

## CLI | Railway Docs

**URL:** https://docs.railway.com/guides/cli

CLI | Railway Docs
Quick start
The basics
Best practices
Advanced concepts
Production readiness checklist
Guides
Platform
Philosophy
Use cases
Support
Incident management
Railway Metal
Priority boarding
Compare to Railway
Compare to Heroku
Compare to Render
Compare to Fly
Compare to Vercel
Compare to DigitalOcean
Compare to Replit
Compare to Lovable
Compare to Bolt
Compare to VPS
Migrate to Railway
Migrate from Heroku
Migrate from Render
Migrate from Fly
Migrate from Vercel
Migrate from DigitalOcean
Migrate from Replit
Migrate from Lovable
Migrate from Bolt
Pricing
Plans
Free trial
Understanding your bill
FAQs
Refunds
Cost control
Committed spend
AWS Marketplace
Credits
Enterprise
Compliance
Audit logs
SAML SSO
Environment RBAC
AI
Agent skills
Claude Code plugin
MCP server
Remote MCP server
Templates & open source
Using templates
Deploy
Create
Updates
Best practices
Publish and share
Monetizing templates
Kickbacks
Private Docker images
Metrics
Open source technology partners
Languages & frameworks
JavaScript / TypeScript
Next.js
Express
Hono
Fastify
Nest.js
Remix
Nuxt
Astro
SvelteKit
Bun
React
Vue
Angular
Solid
Sails
Gatsby
TanStack Start
Python
FastAPI
Flask
Django
PHP
Laravel
Symfony
Ruby
Rails
Go
Gin
Go Fiber
Beego
Rust
Axum
Actix Web
Rocket
Java
Spring Boot
Kotlin
Ktor
C#
ASP.NET Core
Scala
Play
Elixir
Phoenix
Phoenix + Distillery
Clojure
Luminus
CLI
Global options
Deploying
Telemetry
add
agent
bucket
completion
connect
delete
deploy
deployment
dev
docs
domain
down
environment
functions
init
link
list
login
logout
logs
open
project
redeploy
restart
run
scale
service
shell
ssh
starship
status
unlink
up
upgrade
variable
volume
whoami
Projects
Project members
Project usage
Workspaces
Build & deploy
Services
Environments
Variables
Reference
Cron jobs
Functions
Config as code
Reference
Builds
Build configuration
Build and start commands
Skipped builds
Dockerfiles
Private registries
Railpack
Deployments
Pre-deploy command
Start command
Deployment actions
GitHub autodeploys
Image auto updates
Optimize performance
Healthchecks
Restart policy
Deployment teardown
Monorepo
Staged changes
Serverless
Regions
Scaling
Reference
Troubleshooting
Slow deployments
NodeJS SIGTERM handling
No start command could be found
Data & storage
Databases
Build a database service
PostgreSQL
MySQL
Redis
MongoDB
Database view
Reference
Volumes
Backups
Reference
Storage buckets
Uploading & serving
Billing
Troubleshooting
ENOTFOUND redis.railway.internal
Networking
Public networking
Specs & limits
Private networking
Library configuration
Domains
Working with Domains
Railway Domains
TCP proxy
Outbound networking
Static outbound IPs
Edge networking
Troubleshooting
SSL
Network diagnostics
Application failed to respond
405 method not allowed
Observability
Logs
Metrics
Webhooks
Access
Accounts
Two-factor enforcement
Multi-factor authentication
Integrations
OAuth
Quickstart
Creating an app
Login & tokens
Scopes & user consent
Fetching workspaces or projects
Managing an app
Authorized apps
Troubleshooting
API
Introduction to GraphQL
API cookbook
Manage projects
Manage services
Manage deployments
Manage variables
Manage environments
Manage domains
Manage volumes
Stripe Provisioning
Community
The Conductor program
Affiliate program
Bounties
CLI
On this page
The Railway Command Line Interface (CLI) lets you interact with your Railway projects from the command line.
Installing the CLI
The Railway CLI can be installed via Homebrew, npm, Scoop, or directly from the source.
Homebrew (macOS)
npm (macOS, Linux, Windows)
Requires Node.js version 16 or higher.
Shell script (macOS, Linux, Windows via WSL)
On Windows, use
Windows Subsystem for Linux
with a Bash shell.
Scoop (Windows)
Pre-built binaries
Download
pre-built binaries
from the
GitHub repository
.
From source
Build from source using the instructions in the
GitHub repository
.
Authentication
Before using the CLI, authenticate with your Railway account:
For environments without a browser (e.g., SSH sessions), use browserless login:
Tokens
For CI/CD pipelines, set environment variables instead of interactive login:
Project Token
: Set
RAILWAY_TOKEN
for project-level actions
Account/Workspace Token
: Set
RAILWAY_API_TOKEN
for account-level actions
See
Tokens
for more information.
Available commands
Authentication
login
·
logout
·
whoami
Project management
init
·
link
·
unlink
·
list
·
status
·
open
·
project
Deployment
up
·
deploy
·
redeploy
·
restart
·
down
·
Deploying Guide
Services
add
·
service
·
scale
·
delete
Variables
variable
Environments
environment
Local development
run
·
shell
·
dev
Logs & debugging
logs
·
ssh
·
connect
Networking
domain
Volumes
volume
Functions
functions
Utilities
completion
·
docs
·
upgrade
·
starship
Global options
These flags are available across multiple commands:
Flag
Description
-s, --service
Target service (name or ID)
-e, --environment
Target environment (name or ID)
--json
Output in JSON format
-y, --yes
Skip confirmation prompts
-h, --help
Display help information
-V, --version
Display CLI version
See
Global Options
for more details.
SSH
The Railway CLI enables you to start a shell session inside your deployed Railway services:
Copy the exact command from the Railway dashboard by right-clicking on a service and selecting "Copy SSH Command".
See
railway ssh
for more details.
Contributing
The Railway CLI is open source. Contribute to the development of the Railway CLI by opening an issue or Pull Request on the
GitHub Repo
.

---

## Welcome to iii - iii

**URL:** https://iii.dev/docs

Welcome to iii - iii
Skip to main content
iii
home page
0.11.0
Search...
⌘
K
Ask AI
Search...
Navigation
Getting Started
Welcome to iii
Documentation
API Reference
Changelog
Getting Started
Welcome to iii
Install
Quickstart
Primitives & Concepts
Primitives: Functions, Triggers, and Workers
Concepts: Discovery
How-to Guides
Use Functions & Triggers
Functions
Triggers
Workers
Use iii in the Browser
Configure the Engine
Observability and Logging
HTTP
Queues
State & Data
Architecture
Architecture
Engine
External Workers
Workers
Triggers
Data Channels
Queues
Workers
Core Workers
HTTP
Queue
Cron
Observability
Stream
State
PubSub
Exec
Bridge
Worker
Console
Console
Advanced
Adapters
Architecture Overview
Developing Custom Workers
Deployment & Configuration
Protocol Specification
OpenTelemetry Integration
Examples
Hello World
Todo App
Multi-Trigger
Conditions
State Management
Cron Jobs
Observability
On this page
What makes iii different
How iii achieves this
Getting Started
Next Steps
Today, building a typical backend means connecting many separate systems: API frameworks,
a task queue, a cron scheduler, an event bus, a pub/sub layer, a state store,
a WebSocket server, and an observability pipeline.
Each system brings its own setup, its own deployment, and its own
failure modes. Balancing infrastructure and business logic becomes increasingly difficult
with every new system.
The result of balancing these many necessary systems are delayed delivery, difficulty debugging,
transient issues, increased expenses, siloed domain and systems knowledge, and difficulty with
onboarding new developers and AI agents.
The main benefit of iii is that it transforms a backend from behaving like a series of
separate concerns, domains, and services into a single application-level interface across services.
iii
(pronounced “three eye”) does this by creating a single integration point
for all backend systems which results in a stack that is easier to change and which
keeps all historical knowledge in one place (ie. a single config).
The result is faster onboarding of new developers and AI agents, and simpler debugging across systems,
removal of cost centers with reduced switching costs, and faster delivery of backend features.
​
What makes iii different
iii’s primitives produce an execution model and live system traits that together make it
unreasonably good at creating backend software.
What it means
Durable orchestration
Coordinate long-running, failure-tolerant execution across workers and triggers.
Interoperable execution
Execute across languages natively as if it were one runtime.
Simple primitives
Collapse distributed backend design into a paradigm that humans and agents can reason about.
Live discovery
Functions and triggers exposed by one worker become visible and usable across the system in real time.
Live extensibility
Add new workers and capabilities to a live iii system without redesigning the architecture.
Live observability
Observe operations, traces, and system behavior across the entire connected stack in real time.
​
How iii achieves this
iii unifies any backend stack with a single engine and three primitives:
Function
,
Trigger
, and
Worker
.
This results in the ability to:
Write Functions in any language:
Use TypeScript, Python, or Rust. Mix them freely. Everything is just a Function.
Handle any event with Triggers:
A function call, an HTTP request, a cron schedule, a queue message, a state change, a stream event. They all work the same way: a Trigger fires, iii invokes your Function.
Always stay in sync with Workers:
When a new function is registered with iii every other part of the stack can use it. Workers can dynamically unregister Functions too, allowing rolling upgrades without manual registry or config updates. No service registry needed — iii always knows what the entire system can do.
React simplified the frontend with Component and Context. iii does the same for the backend with Function, Trigger, and Worker.
One mental model for every backend system.
​
Getting Started
The best way to understand iii is to try it.
Install iii
and then follow the
Quickstart
to create your first iii powered project.
​
Next Steps
Install
Install the iii engine.
Quickstart
Follow the Quickstart and explore a live iii application.
Was this page helpful?
Yes
No
Install
⌘
I
Assistant
Responses are generated using AI and may contain mistakes.

---

## Welcome to iii - iii

**URL:** https://iii.dev/docs

Welcome to iii - iii
Skip to main content
iii
home page
0.11.0
Search...
⌘
K
Ask AI
Search...
Navigation
Getting Started
Welcome to iii
Documentation
API Reference
Changelog
Getting Started
Welcome to iii
Install
Quickstart
Primitives & Concepts
Primitives: Functions, Triggers, and Workers
Concepts: Discovery
How-to Guides
Use Functions & Triggers
Functions
Triggers
Workers
Use iii in the Browser
Configure the Engine
Observability and Logging
HTTP
Queues
State & Data
Architecture
Architecture
Engine
External Workers
Workers
Triggers
Data Channels
Queues
Workers
Core Workers
HTTP
Queue
Cron
Observability
Stream
State
PubSub
Exec
Bridge
Worker
Console
Console
Advanced
Adapters
Architecture Overview
Developing Custom Workers
Deployment & Configuration
Protocol Specification
OpenTelemetry Integration
Examples
Hello World
Todo App
Multi-Trigger
Conditions
State Management
Cron Jobs
Observability
On this page
What makes iii different
How iii achieves this
Getting Started
Next Steps
Today, building a typical backend means connecting many separate systems: API frameworks,
a task queue, a cron scheduler, an event bus, a pub/sub layer, a state store,
a WebSocket server, and an observability pipeline.
Each system brings its own setup, its own deployment, and its own
failure modes. Balancing infrastructure and business logic becomes increasingly difficult
with every new system.
The result of balancing these many necessary systems are delayed delivery, difficulty debugging,
transient issues, increased expenses, siloed domain and systems knowledge, and difficulty with
onboarding new developers and AI agents.
The main benefit of iii is that it transforms a backend from behaving like a series of
separate concerns, domains, and services into a single application-level interface across services.
iii
(pronounced “three eye”) does this by creating a single integration point
for all backend systems which results in a stack that is easier to change and which
keeps all historical knowledge in one place (ie. a single config).
The result is faster onboarding of new developers and AI agents, and simpler debugging across systems,
removal of cost centers with reduced switching costs, and faster delivery of backend features.
​
What makes iii different
iii’s primitives produce an execution model and live system traits that together make it
unreasonably good at creating backend software.
What it means
Durable orchestration
Coordinate long-running, failure-tolerant execution across workers and triggers.
Interoperable execution
Execute across languages natively as if it were one runtime.
Simple primitives
Collapse distributed backend design into a paradigm that humans and agents can reason about.
Live discovery
Functions and triggers exposed by one worker become visible and usable across the system in real time.
Live extensibility
Add new workers and capabilities to a live iii system without redesigning the architecture.
Live observability
Observe operations, traces, and system behavior across the entire connected stack in real time.
​
How iii achieves this
iii unifies any backend stack with a single engine and three primitives:
Function
,
Trigger
, and
Worker
.
This results in the ability to:
Write Functions in any language:
Use TypeScript, Python, or Rust. Mix them freely. Everything is just a Function.
Handle any event with Triggers:
A function call, an HTTP request, a cron schedule, a queue message, a state change, a stream event. They all work the same way: a Trigger fires, iii invokes your Function.
Always stay in sync with Workers:
When a new function is registered with iii every other part of the stack can use it. Workers can dynamically unregister Functions too, allowing rolling upgrades without manual registry or config updates. No service registry needed — iii always knows what the entire system can do.
React simplified the frontend with Component and Context. iii does the same for the backend with Function, Trigger, and Worker.
One mental model for every backend system.
​
Getting Started
The best way to understand iii is to try it.
Install iii
and then follow the
Quickstart
to create your first iii powered project.
​
Next Steps
Install
Install the iii engine.
Quickstart
Follow the Quickstart and explore a live iii application.
Was this page helpful?
Yes
No
Install
⌘
I
Assistant
Responses are generated using AI and may contain mistakes.

---

## Welcome to iii - iii

**URL:** https://iii.dev/docs

Welcome to iii - iii
Skip to main content
iii
home page
0.11.0
Search...
⌘
K
Ask AI
Search...
Navigation
Getting Started
Welcome to iii
Documentation
API Reference
Changelog
Getting Started
Welcome to iii
Install
Quickstart
Primitives & Concepts
Primitives: Functions, Triggers, and Workers
Concepts: Discovery
How-to Guides
Use Functions & Triggers
Functions
Triggers
Workers
Use iii in the Browser
Configure the Engine
Observability and Logging
HTTP
Queues
State & Data
Architecture
Architecture
Engine
External Workers
Workers
Triggers
Data Channels
Queues
Workers
Core Workers
HTTP
Queue
Cron
Observability
Stream
State
PubSub
Exec
Bridge
Worker
Console
Console
Advanced
Adapters
Architecture Overview
Developing Custom Workers
Deployment & Configuration
Protocol Specification
OpenTelemetry Integration
Examples
Hello World
Todo App
Multi-Trigger
Conditions
State Management
Cron Jobs
Observability
On this page
What makes iii different
How iii achieves this
Getting Started
Next Steps
Today, building a typical backend means connecting many separate systems: API frameworks,
a task queue, a cron scheduler, an event bus, a pub/sub layer, a state store,
a WebSocket server, and an observability pipeline.
Each system brings its own setup, its own deployment, and its own
failure modes. Balancing infrastructure and business logic becomes increasingly difficult
with every new system.
The result of balancing these many necessary systems are delayed delivery, difficulty debugging,
transient issues, increased expenses, siloed domain and systems knowledge, and difficulty with
onboarding new developers and AI agents.
The main benefit of iii is that it transforms a backend from behaving like a series of
separate concerns, domains, and services into a single application-level interface across services.
iii
(pronounced “three eye”) does this by creating a single integration point
for all backend systems which results in a stack that is easier to change and which
keeps all historical knowledge in one place (ie. a single config).
The result is faster onboarding of new developers and AI agents, and simpler debugging across systems,
removal of cost centers with reduced switching costs, and faster delivery of backend features.
​
What makes iii different
iii’s primitives produce an execution model and live system traits that together make it
unreasonably good at creating backend software.
What it means
Durable orchestration
Coordinate long-running, failure-tolerant execution across workers and triggers.
Interoperable execution
Execute across languages natively as if it were one runtime.
Simple primitives
Collapse distributed backend design into a paradigm that humans and agents can reason about.
Live discovery
Functions and triggers exposed by one worker become visible and usable across the system in real time.
Live extensibility
Add new workers and capabilities to a live iii system without redesigning the architecture.
Live observability
Observe operations, traces, and system behavior across the entire connected stack in real time.
​
How iii achieves this
iii unifies any backend stack with a single engine and three primitives:
Function
,
Trigger
, and
Worker
.
This results in the ability to:
Write Functions in any language:
Use TypeScript, Python, or Rust. Mix them freely. Everything is just a Function.
Handle any event with Triggers:
A function call, an HTTP request, a cron schedule, a queue message, a state change, a stream event. They all work the same way: a Trigger fires, iii invokes your Function.
Always stay in sync with Workers:
When a new function is registered with iii every other part of the stack can use it. Workers can dynamically unregister Functions too, allowing rolling upgrades without manual registry or config updates. No service registry needed — iii always knows what the entire system can do.
React simplified the frontend with Component and Context. iii does the same for the backend with Function, Trigger, and Worker.
One mental model for every backend system.
​
Getting Started
The best way to understand iii is to try it.
Install iii
and then follow the
Quickstart
to create your first iii powered project.
​
Next Steps
Install
Install the iii engine.
Quickstart
Follow the Quickstart and explore a live iii application.
Was this page helpful?
Yes
No
Install
⌘
I
Assistant
Responses are generated using AI and may contain mistakes.

---

## Welcome to iii - iii

**URL:** https://iii.dev/docs

Welcome to iii - iii
Skip to main content
iii
home page
0.11.0
Search...
⌘
K
Ask AI
Search...
Navigation
Getting Started
Welcome to iii
Documentation
API Reference
Changelog
Getting Started
Welcome to iii
Install
Quickstart
Primitives & Concepts
Primitives: Functions, Triggers, and Workers
Concepts: Discovery
How-to Guides
Use Functions & Triggers
Functions
Triggers
Workers
Use iii in the Browser
Configure the Engine
Observability and Logging
HTTP
Queues
State & Data
Architecture
Architecture
Engine
External Workers
Workers
Triggers
Data Channels
Queues
Workers
Core Workers
HTTP
Queue
Cron
Observability
Stream
State
PubSub
Exec
Bridge
Worker
Console
Console
Advanced
Adapters
Architecture Overview
Developing Custom Workers
Deployment & Configuration
Protocol Specification
OpenTelemetry Integration
Examples
Hello World
Todo App
Multi-Trigger
Conditions
State Management
Cron Jobs
Observability
On this page
What makes iii different
How iii achieves this
Getting Started
Next Steps
Today, building a typical backend means connecting many separate systems: API frameworks,
a task queue, a cron scheduler, an event bus, a pub/sub layer, a state store,
a WebSocket server, and an observability pipeline.
Each system brings its own setup, its own deployment, and its own
failure modes. Balancing infrastructure and business logic becomes increasingly difficult
with every new system.
The result of balancing these many necessary systems are delayed delivery, difficulty debugging,
transient issues, increased expenses, siloed domain and systems knowledge, and difficulty with
onboarding new developers and AI agents.
The main benefit of iii is that it transforms a backend from behaving like a series of
separate concerns, domains, and services into a single application-level interface across services.
iii
(pronounced “three eye”) does this by creating a single integration point
for all backend systems which results in a stack that is easier to change and which
keeps all historical knowledge in one place (ie. a single config).
The result is faster onboarding of new developers and AI agents, and simpler debugging across systems,
removal of cost centers with reduced switching costs, and faster delivery of backend features.
​
What makes iii different
iii’s primitives produce an execution model and live system traits that together make it
unreasonably good at creating backend software.
What it means
Durable orchestration
Coordinate long-running, failure-tolerant execution across workers and triggers.
Interoperable execution
Execute across languages natively as if it were one runtime.
Simple primitives
Collapse distributed backend design into a paradigm that humans and agents can reason about.
Live discovery
Functions and triggers exposed by one worker become visible and usable across the system in real time.
Live extensibility
Add new workers and capabilities to a live iii system without redesigning the architecture.
Live observability
Observe operations, traces, and system behavior across the entire connected stack in real time.
​
How iii achieves this
iii unifies any backend stack with a single engine and three primitives:
Function
,
Trigger
, and
Worker
.
This results in the ability to:
Write Functions in any language:
Use TypeScript, Python, or Rust. Mix them freely. Everything is just a Function.
Handle any event with Triggers:
A function call, an HTTP request, a cron schedule, a queue message, a state change, a stream event. They all work the same way: a Trigger fires, iii invokes your Function.
Always stay in sync with Workers:
When a new function is registered with iii every other part of the stack can use it. Workers can dynamically unregister Functions too, allowing rolling upgrades without manual registry or config updates. No service registry needed — iii always knows what the entire system can do.
React simplified the frontend with Component and Context. iii does the same for the backend with Function, Trigger, and Worker.
One mental model for every backend system.
​
Getting Started
The best way to understand iii is to try it.
Install iii
and then follow the
Quickstart
to create your first iii powered project.
​
Next Steps
Install
Install the iii engine.
Quickstart
Follow the Quickstart and explore a live iii application.
Was this page helpful?
Yes
No
Install
⌘
I
Assistant
Responses are generated using AI and may contain mistakes.

---

## Welcome to iii - iii

**URL:** https://iii.dev/docs

Welcome to iii - iii
Skip to main content
iii
home page
0.11.0
Search...
⌘
K
Ask AI
Search...
Navigation
Getting Started
Welcome to iii
Documentation
API Reference
Changelog
Getting Started
Welcome to iii
Install
Quickstart
Primitives & Concepts
Primitives: Functions, Triggers, and Workers
Concepts: Discovery
How-to Guides
Use Functions & Triggers
Functions
Triggers
Workers
Use iii in the Browser
Configure the Engine
Observability and Logging
HTTP
Queues
State & Data
Architecture
Architecture
Engine
External Workers
Workers
Triggers
Data Channels
Queues
Workers
Core Workers
HTTP
Queue
Cron
Observability
Stream
State
PubSub
Exec
Bridge
Worker
Console
Console
Advanced
Adapters
Architecture Overview
Developing Custom Workers
Deployment & Configuration
Protocol Specification
OpenTelemetry Integration
Examples
Hello World
Todo App
Multi-Trigger
Conditions
State Management
Cron Jobs
Observability
On this page
What makes iii different
How iii achieves this
Getting Started
Next Steps
Today, building a typical backend means connecting many separate systems: API frameworks,
a task queue, a cron scheduler, an event bus, a pub/sub layer, a state store,
a WebSocket server, and an observability pipeline.
Each system brings its own setup, its own deployment, and its own
failure modes. Balancing infrastructure and business logic becomes increasingly difficult
with every new system.
The result of balancing these many necessary systems are delayed delivery, difficulty debugging,
transient issues, increased expenses, siloed domain and systems knowledge, and difficulty with
onboarding new developers and AI agents.
The main benefit of iii is that it transforms a backend from behaving like a series of
separate concerns, domains, and services into a single application-level interface across services.
iii
(pronounced “three eye”) does this by creating a single integration point
for all backend systems which results in a stack that is easier to change and which
keeps all historical knowledge in one place (ie. a single config).
The result is faster onboarding of new developers and AI agents, and simpler debugging across systems,
removal of cost centers with reduced switching costs, and faster delivery of backend features.
​
What makes iii different
iii’s primitives produce an execution model and live system traits that together make it
unreasonably good at creating backend software.
What it means
Durable orchestration
Coordinate long-running, failure-tolerant execution across workers and triggers.
Interoperable execution
Execute across languages natively as if it were one runtime.
Simple primitives
Collapse distributed backend design into a paradigm that humans and agents can reason about.
Live discovery
Functions and triggers exposed by one worker become visible and usable across the system in real time.
Live extensibility
Add new workers and capabilities to a live iii system without redesigning the architecture.
Live observability
Observe operations, traces, and system behavior across the entire connected stack in real time.
​
How iii achieves this
iii unifies any backend stack with a single engine and three primitives:
Function
,
Trigger
, and
Worker
.
This results in the ability to:
Write Functions in any language:
Use TypeScript, Python, or Rust. Mix them freely. Everything is just a Function.
Handle any event with Triggers:
A function call, an HTTP request, a cron schedule, a queue message, a state change, a stream event. They all work the same way: a Trigger fires, iii invokes your Function.
Always stay in sync with Workers:
When a new function is registered with iii every other part of the stack can use it. Workers can dynamically unregister Functions too, allowing rolling upgrades without manual registry or config updates. No service registry needed — iii always knows what the entire system can do.
React simplified the frontend with Component and Context. iii does the same for the backend with Function, Trigger, and Worker.
One mental model for every backend system.
​
Getting Started
The best way to understand iii is to try it.
Install iii
and then follow the
Quickstart
to create your first iii powered project.
​
Next Steps
Install
Install the iii engine.
Quickstart
Follow the Quickstart and explore a live iii application.
Was this page helpful?
Yes
No
Install
⌘
I
Assistant
Responses are generated using AI and may contain mistakes.

---

## Welcome to iii - iii

**URL:** https://iii.dev/docs

Welcome to iii - iii
Skip to main content
iii
home page
0.11.0
Search...
⌘
K
Ask AI
Search...
Navigation
Getting Started
Welcome to iii
Documentation
API Reference
Changelog
Getting Started
Welcome to iii
Install
Quickstart
Primitives & Concepts
Primitives: Functions, Triggers, and Workers
Concepts: Discovery
How-to Guides
Use Functions & Triggers
Functions
Triggers
Workers
Use iii in the Browser
Configure the Engine
Observability and Logging
HTTP
Queues
State & Data
Architecture
Architecture
Engine
External Workers
Workers
Triggers
Data Channels
Queues
Workers
Core Workers
HTTP
Queue
Cron
Observability
Stream
State
PubSub
Exec
Bridge
Worker
Console
Console
Advanced
Adapters
Architecture Overview
Developing Custom Workers
Deployment & Configuration
Protocol Specification
OpenTelemetry Integration
Examples
Hello World
Todo App
Multi-Trigger
Conditions
State Management
Cron Jobs
Observability
On this page
What makes iii different
How iii achieves this
Getting Started
Next Steps
Today, building a typical backend means connecting many separate systems: API frameworks,
a task queue, a cron scheduler, an event bus, a pub/sub layer, a state store,
a WebSocket server, and an observability pipeline.
Each system brings its own setup, its own deployment, and its own
failure modes. Balancing infrastructure and business logic becomes increasingly difficult
with every new system.
The result of balancing these many necessary systems are delayed delivery, difficulty debugging,
transient issues, increased expenses, siloed domain and systems knowledge, and difficulty with
onboarding new developers and AI agents.
The main benefit of iii is that it transforms a backend from behaving like a series of
separate concerns, domains, and services into a single application-level interface across services.
iii
(pronounced “three eye”) does this by creating a single integration point
for all backend systems which results in a stack that is easier to change and which
keeps all historical knowledge in one place (ie. a single config).
The result is faster onboarding of new developers and AI agents, and simpler debugging across systems,
removal of cost centers with reduced switching costs, and faster delivery of backend features.
​
What makes iii different
iii’s primitives produce an execution model and live system traits that together make it
unreasonably good at creating backend software.
What it means
Durable orchestration
Coordinate long-running, failure-tolerant execution across workers and triggers.
Interoperable execution
Execute across languages natively as if it were one runtime.
Simple primitives
Collapse distributed backend design into a paradigm that humans and agents can reason about.
Live discovery
Functions and triggers exposed by one worker become visible and usable across the system in real time.
Live extensibility
Add new workers and capabilities to a live iii system without redesigning the architecture.
Live observability
Observe operations, traces, and system behavior across the entire connected stack in real time.
​
How iii achieves this
iii unifies any backend stack with a single engine and three primitives:
Function
,
Trigger
, and
Worker
.
This results in the ability to:
Write Functions in any language:
Use TypeScript, Python, or Rust. Mix them freely. Everything is just a Function.
Handle any event with Triggers:
A function call, an HTTP request, a cron schedule, a queue message, a state change, a stream event. They all work the same way: a Trigger fires, iii invokes your Function.
Always stay in sync with Workers:
When a new function is registered with iii every other part of the stack can use it. Workers can dynamically unregister Functions too, allowing rolling upgrades without manual registry or config updates. No service registry needed — iii always knows what the entire system can do.
React simplified the frontend with Component and Context. iii does the same for the backend with Function, Trigger, and Worker.
One mental model for every backend system.
​
Getting Started
The best way to understand iii is to try it.
Install iii
and then follow the
Quickstart
to create your first iii powered project.
​
Next Steps
Install
Install the iii engine.
Quickstart
Follow the Quickstart and explore a live iii application.
Was this page helpful?
Yes
No
Install
⌘
I
Assistant
Responses are generated using AI and may contain mistakes.

---

## uv

**URL:** https://docs.astral.sh/uv/

uv
Skip to content
uv
An extremely fast Python package and project manager, written in Rust.
Installing
Trio
's dependencies with a warm cache.
Highlights
A single tool to replace
pip
,
pip-tools
,
pipx
,
poetry
,
pyenv
,
twine
,
virtualenv
, and
more.
10-100x faster
than
pip
.
Provides
comprehensive project management
, with a
universal lockfile
.
Runs scripts
, with support for
inline dependency metadata
.
Installs and manages
Python versions.
Runs and installs
tools published as Python packages.
Includes a
pip-compatible interface
for a performance boost with a familiar
CLI.
Supports Cargo-style
workspaces
for scalable projects.
Disk-space efficient, with a
global cache
for dependency deduplication.
Installable without Rust or Python via
curl
or
pip
.
Supports macOS, Linux, and Windows.
uv is backed by
Astral
, the creators of
Ruff
.
Installation
Install uv with our official standalone installer:
macOS and Linux
Windows
$
curl
-LsSf
https://astral.sh/uv/install.sh
|
sh
PS>
powershell
-ExecutionPolicy
ByPass
-c
"irm https://astral.sh/uv/install.ps1 | iex"
Then, check out the
first steps
or read on for a brief overview.
Tip
uv may also be installed with pip, Homebrew, and more. See all of the methods on the
installation page
.
Projects
uv manages project dependencies and environments, with support for lockfiles, workspaces, and more,
similar to
rye
or
poetry
:
$
uv
init
example
Initialized project `example` at `/home/user/example`
$
cd
example
$
uv
add
ruff
Creating virtual environment at: .venv
Resolved 2 packages in 170ms
Built example @ file:///home/user/example
Prepared 2 packages in 627ms
Installed 2 packages in 1ms
+ example==0.1.0 (from file:///home/user/example)
+ ruff==0.5.4
$
uv
run
ruff
check
All checks passed!
$
uv
lock
Resolved 2 packages in 0.33ms
$
uv
sync
Resolved 2 packages in 0.70ms
Checked 1 package in 0.02ms
See the
project guide
to get started.
uv also supports building and publishing projects, even if they're not managed with uv. See the
packaging guide
to learn more.
Scripts
uv manages dependencies and environments for single-file scripts.
Create a new script and add inline metadata declaring its dependencies:
$
echo
'import requests; print(requests.get("https://astral.sh"))'
>
example.py
$
uv
add
--script
example.py
requests
Updated `example.py`
Then, run the script in an isolated virtual environment:
$
uv
run
example.py
Reading inline script metadata from: example.py
Installed 5 packages in 12ms
<Response [200]>
See the
scripts guide
to get started.
Tools
uv executes and installs command-line tools provided by Python packages, similar to
pipx
.
Run a tool in an ephemeral environment using
uvx
(an alias for
uv tool run
):
$
uvx
pycowsay
'hello world!'
Resolved 1 package in 167ms
Installed 1 package in 9ms
+ pycowsay==0.0.0.2
"""
------------
< hello world! >
------------
\   ^__^
\  (oo)\_______
(__)\       )\/\
||----w |
||     ||
Install a tool with
uv tool install
:
$
uv
tool
install
ruff
Resolved 1 package in 6ms
Installed 1 package in 2ms
+ ruff==0.5.4
Installed 1 executable: ruff
$
ruff
--version
ruff 0.5.4
See the
tools guide
to get started.
Python versions
uv installs Python and allows quickly switching between versions.
Install multiple Python versions:
$
uv
python
install
3
.10
3
.11
3
.12
Searching for Python versions matching: Python 3.10
Searching for Python versions matching: Python 3.11
Searching for Python versions matching: Python 3.12
Installed 3 versions in 3.42s
+ cpython-3.10.14-macos-aarch64-none
+ cpython-3.11.9-macos-aarch64-none
+ cpython-3.12.4-macos-aarch64-none
Download Python versions as needed:
$
uv
venv
--python
3
.12.0
Using CPython 3.12.0
Creating virtual environment at: .venv
Activate with: source .venv/bin/activate
$
uv
run
--python
[email protected]
--
python
Python 3.8.16 (a9dbdca6fc3286b0addd2240f11d97d8e8de187a, Dec 29 2022, 11:45:30)
[PyPy 7.3.11 with GCC Apple LLVM 13.1.6 (clang-1316.0.21.2.5)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>>
Use a specific Python version in the current directory:
$
uv
python
pin
3
.11
Pinned `.python-version` to `3.11`
See the
installing Python guide
to get started.
The pip interface
uv provides a drop-in replacement for common
pip
,
pip-tools
, and
virtualenv
commands.
uv extends their interfaces with advanced features, such as dependency version overrides,
platform-independent resolutions, reproducible resolutions, alternative resolution strategies, and
more.
Migrate to uv without changing your existing workflows — and experience a 10-100x speedup — with the
uv pip
interface.
Compile requirements into a platform-independent requirements file:
$
uv
pip
compile
requirements.in
\
--universal
\
--output-file
requirements.txt
Resolved 43 packages in 12ms
Create a virtual environment:
$
uv
venv
Using CPython 3.12.3
Creating virtual environment at: .venv
Activate with: source .venv/bin/activate
Install the locked requirements:
$
uv
pip
sync
requirements.txt
Resolved 43 packages in 11ms
Installed 43 packages in 208ms
+ babel==2.15.0
+ black==24.4.2
+ certifi==2024.7.4
...
See the
pip interface documentation
to get started.
Learn more
See the
first steps
or jump straight to the
guides
to start using uv.
Back to top

---

## uv

**URL:** https://docs.astral.sh/uv/

uv
Skip to content
uv
An extremely fast Python package and project manager, written in Rust.
Installing
Trio
's dependencies with a warm cache.
Highlights
A single tool to replace
pip
,
pip-tools
,
pipx
,
poetry
,
pyenv
,
twine
,
virtualenv
, and
more.
10-100x faster
than
pip
.
Provides
comprehensive project management
, with a
universal lockfile
.
Runs scripts
, with support for
inline dependency metadata
.
Installs and manages
Python versions.
Runs and installs
tools published as Python packages.
Includes a
pip-compatible interface
for a performance boost with a familiar
CLI.
Supports Cargo-style
workspaces
for scalable projects.
Disk-space efficient, with a
global cache
for dependency deduplication.
Installable without Rust or Python via
curl
or
pip
.
Supports macOS, Linux, and Windows.
uv is backed by
Astral
, the creators of
Ruff
.
Installation
Install uv with our official standalone installer:
macOS and Linux
Windows
$
curl
-LsSf
https://astral.sh/uv/install.sh
|
sh
PS>
powershell
-ExecutionPolicy
ByPass
-c
"irm https://astral.sh/uv/install.ps1 | iex"
Then, check out the
first steps
or read on for a brief overview.
Tip
uv may also be installed with pip, Homebrew, and more. See all of the methods on the
installation page
.
Projects
uv manages project dependencies and environments, with support for lockfiles, workspaces, and more,
similar to
rye
or
poetry
:
$
uv
init
example
Initialized project `example` at `/home/user/example`
$
cd
example
$
uv
add
ruff
Creating virtual environment at: .venv
Resolved 2 packages in 170ms
Built example @ file:///home/user/example
Prepared 2 packages in 627ms
Installed 2 packages in 1ms
+ example==0.1.0 (from file:///home/user/example)
+ ruff==0.5.4
$
uv
run
ruff
check
All checks passed!
$
uv
lock
Resolved 2 packages in 0.33ms
$
uv
sync
Resolved 2 packages in 0.70ms
Checked 1 package in 0.02ms
See the
project guide
to get started.
uv also supports building and publishing projects, even if they're not managed with uv. See the
packaging guide
to learn more.
Scripts
uv manages dependencies and environments for single-file scripts.
Create a new script and add inline metadata declaring its dependencies:
$
echo
'import requests; print(requests.get("https://astral.sh"))'
>
example.py
$
uv
add
--script
example.py
requests
Updated `example.py`
Then, run the script in an isolated virtual environment:
$
uv
run
example.py
Reading inline script metadata from: example.py
Installed 5 packages in 12ms
<Response [200]>
See the
scripts guide
to get started.
Tools
uv executes and installs command-line tools provided by Python packages, similar to
pipx
.
Run a tool in an ephemeral environment using
uvx
(an alias for
uv tool run
):
$
uvx
pycowsay
'hello world!'
Resolved 1 package in 167ms
Installed 1 package in 9ms
+ pycowsay==0.0.0.2
"""
------------
< hello world! >
------------
\   ^__^
\  (oo)\_______
(__)\       )\/\
||----w |
||     ||
Install a tool with
uv tool install
:
$
uv
tool
install
ruff
Resolved 1 package in 6ms
Installed 1 package in 2ms
+ ruff==0.5.4
Installed 1 executable: ruff
$
ruff
--version
ruff 0.5.4
See the
tools guide
to get started.
Python versions
uv installs Python and allows quickly switching between versions.
Install multiple Python versions:
$
uv
python
install
3
.10
3
.11
3
.12
Searching for Python versions matching: Python 3.10
Searching for Python versions matching: Python 3.11
Searching for Python versions matching: Python 3.12
Installed 3 versions in 3.42s
+ cpython-3.10.14-macos-aarch64-none
+ cpython-3.11.9-macos-aarch64-none
+ cpython-3.12.4-macos-aarch64-none
Download Python versions as needed:
$
uv
venv
--python
3
.12.0
Using CPython 3.12.0
Creating virtual environment at: .venv
Activate with: source .venv/bin/activate
$
uv
run
--python
[email protected]
--
python
Python 3.8.16 (a9dbdca6fc3286b0addd2240f11d97d8e8de187a, Dec 29 2022, 11:45:30)
[PyPy 7.3.11 with GCC Apple LLVM 13.1.6 (clang-1316.0.21.2.5)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>>
Use a specific Python version in the current directory:
$
uv
python
pin
3
.11
Pinned `.python-version` to `3.11`
See the
installing Python guide
to get started.
The pip interface
uv provides a drop-in replacement for common
pip
,
pip-tools
, and
virtualenv
commands.
uv extends their interfaces with advanced features, such as dependency version overrides,
platform-independent resolutions, reproducible resolutions, alternative resolution strategies, and
more.
Migrate to uv without changing your existing workflows — and experience a 10-100x speedup — with the
uv pip
interface.
Compile requirements into a platform-independent requirements file:
$
uv
pip
compile
requirements.in
\
--universal
\
--output-file
requirements.txt
Resolved 43 packages in 12ms
Create a virtual environment:
$
uv
venv
Using CPython 3.12.3
Creating virtual environment at: .venv
Activate with: source .venv/bin/activate
Install the locked requirements:
$
uv
pip
sync
requirements.txt
Resolved 43 packages in 11ms
Installed 43 packages in 208ms
+ babel==2.15.0
+ black==24.4.2
+ certifi==2024.7.4
...
See the
pip interface documentation
to get started.
Learn more
See the
first steps
or jump straight to the
guides
to start using uv.
Back to top

---

## Migrating from Motia (Node.js) - iii

**URL:** https://iii.dev/docs/changelog/0-11-0/migrating-from-motia-js

Migrating from Motia (Node.js) - iii
Skip to main content
iii
home page
0.11.0
Search...
⌘
K
Ask AI
Search...
Navigation
0.11.0
Migrating from Motia (Node.js)
Documentation
API Reference
Changelog
Changelog
Changelog
0.11.0
Everything is a Worker
Migrating from Motia (Node.js)
Migrating from Motia (Python)
Examples migrated from Motia
On this page
Step 1 — Update dependencies
Step 2 — Initialize the SDK
Step 3 — Migrate handlers
HTTP
HTTP with middleware
Cron
Queue (durable subscriber)
State
Stream
Multiple triggers on one function
Stream and State operations
Stream lifecycle hooks (onJoin / onLeave)
Stream authentication (authenticateStream)
Step 4 — Update request and response shapes
Request properties
query_params value types
Response shape
Step 5 — Set up the entry point
File renaming
Step 6 — Development workflow
Step 7 — Production build
Migration checklist
Motia was a higher-level framework built on top of
iii-sdk
. It handled file scanning, middleware wiring, trigger registration, and production bundling automatically. These conveniences came at a cost: they hid iii’s three core primitives —
Workers
,
Functions
, and
Triggers
— behind opaque abstractions that limited what you could build.
By moving to
iii-sdk
directly, you unlock the full power of the engine:
Add new workers
that register their own functions and triggers, enabling multi-worker orchestration across services, languages, and runtimes.
Connect from the browser
using
iii-browser-sdk
with
Worker RBAC
for secure, real-time frontends — no REST layer needed. See
Use iii in the browser
.
Treat Motia as one worker among many
instead of a standalone monolith. Your existing Motia code becomes just another worker in a larger iii deployment.
Understand the primitives directly.
Working with
registerFunction
,
registerTrigger
, and
registerWorker
builds a mental model that transfers across all iii SDKs and documentation.
Before diving into this migration, we recommend reading the
iii documentation
to understand Workers, Functions, and Triggers. The
quickstart
and
Everything is a Worker
pages are good starting points.
​
Step 1 — Update dependencies
Remove
motia
and add
iii-sdk
. If you need a production bundler, add
esbuild
as a dev dependency.
pnpm
remove
motia
pnpm
add
iii-sdk@0.11.0
pnpm
add
-D
esbuild
Before (Motia)
After (iii-sdk)
motia
iii-sdk@0.11.0
motia build
esbuild
via
bun run esbuild.config.ts
motia dev && bun run dist/index.js
bun run --watch src/main.ts
​
Step 2 — Initialize the SDK
Create
src/lib/iii.ts
. This replaces the implicit connection that Motia managed for you.
@/lib/iii
import
{
Logger
,
registerWorker
}
from
'iii-sdk'
export
const
iii
=
registerWorker
(
process
.
env
.
III_URL
??
'ws://localhost:49134'
, {
workerName:
'api-worker'
,
})
export
const
logger
=
new
Logger
()
Every
import { logger } from 'motia'
in your codebase changes to
import { logger } from '@/lib/iii'
.
​
Step 3 — Migrate handlers
Motia auto-registered functions and triggers from exported
config
objects. With iii-sdk you call
registerFunction
and
registerTrigger
directly.
​
HTTP
Motia
iii-sdk
import
{
type
Handlers
,
http
,
type
StepConfig
}
from
'motia'
import
{
z
}
from
'zod'
export
const
config
=
{
name:
'Health'
,
triggers:
[
http
(
'GET'
,
'/health'
, {
responseSchema:
{
200
:
z
.
object
({
ok:
z
.
boolean
() }) } })],
enqueues:
[],
}
as
const
satisfies
StepConfig
export
const
handler
:
Handlers
<
typeof
config
>
=
async
(
_input
,
_ctx
)
=>
{
return
{
status:
200
,
body:
{
ok:
true
} }
}
import
{
iii
}
from
'@/lib/iii'
const
ref
=
iii
.
registerFunction
(
'health'
,
async
()
=>
{
return
{
status_code:
200
,
body:
{
ok:
true
} }
})
iii
.
registerTrigger
({
type:
'http'
,
function_id:
ref
.
id
,
config:
{
api_path:
'/health'
,
http_method:
'GET'
},
})
​
HTTP with middleware
Motia
iii-sdk
import
{
type
Handlers
,
http
,
type
StepConfig
}
from
'motia'
export
const
config
=
{
name:
'List Tags'
,
triggers:
[
http
(
'GET'
,
'/tag'
, {
middleware:
[
requireAuth
] })],
enqueues:
[],
}
as
const
satisfies
StepConfig
export
const
handler
:
Handlers
<
typeof
config
>
=
async
(
input
,
ctx
)
=>
{
const
{
sub
:
userId
,
orgId
}
=
input
.
tokenInfo
return
{
status:
200
,
body:
{
tags:
allTags
} }
}
import
{
iii
}
from
'@/lib/iii'
const
ref
=
iii
.
registerFunction
(
'list-tags'
,
async
(
input
)
=>
{
const
{
sub
:
userId
,
orgId
}
=
input
.
tokenInfo
return
{
status_code:
200
,
body:
{
tags:
allTags
} }
})
iii
.
registerTrigger
({
type:
'http'
,
function_id:
ref
.
id
,
config:
{
api_path:
'/tag'
,
http_method:
'GET'
,
middleware_function_ids:
[
'middleware::auth'
],
},
})
Middleware functions must be registered separately with
registerFunction
. See
Use HTTP middleware
for details.
​
Cron
Motia
iii-sdk
import
{
cron
,
type
Handlers
,
type
StepConfig
}
from
'motia'
export
const
config
=
{
name:
'Daily Report'
,
triggers:
[
cron
(
'0 0 9 * * * *'
)],
enqueues:
[],
}
as
const
satisfies
StepConfig
export
const
handler
:
Handlers
<
typeof
config
>
=
async
(
_input
,
_ctx
)
=>
{
await
generateReport
()
}
import
{
iii
}
from
'@/lib/iii'
const
ref
=
iii
.
registerFunction
(
'daily-report'
,
async
()
=>
{
await
generateReport
()
})
iii
.
registerTrigger
({
type:
'cron'
,
function_id:
ref
.
id
,
config:
{
expression:
'0 0 9 * * * *'
},
})
​
Queue (durable subscriber)
Motia
iii-sdk
import
{
type
Handlers
,
queue
,
type
StepConfig
}
from
'motia'
export
const
config
=
{
name:
'Process Order'
,
triggers:
[
queue
(
'order.created'
)],
enqueues:
[],
}
as
const
satisfies

[SCRAPER NOTE: This page was truncated by the scraper due to length. Content continues on the live page.]
