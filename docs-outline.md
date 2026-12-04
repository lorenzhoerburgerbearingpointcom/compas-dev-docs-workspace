# Documentation Outline

This is the outline for the central CoMPAS documentation (MkDocs or Docusaurus).
Each entry is one page. The sentence says what the page covers. **→** names the page a reader goes to next.

## Principles

* **Simple.** Short pages, plain language and one topic per page.
* **One tab per audience.** The header has one tab for each audience. Each tab has its own sidebar.
* **Developers first.** We write the Developer Docs first. The User Guide follows later.
* **Separate by purpose.** Each tab keeps learning (tutorial), understanding (concepts), doing (guides) and looking up (reference) apart. This follows [Diátaxis](https://diataxis.fr/).
* **Say it once.** Each topic has one home. Other pages link to it instead of repeating it.
* **Every page leads on.** Each page ends with one **Next** link and a few **See also** links.

## Audiences

| Tab | Who | What they do |
| --- | --- | ------------ |
| **Home** | Everyone | Learn what CoMPAS is and pick a path. |
| **User Guide** | Engineers at utilities and vendors | Configure IEC 61850 systems with CoMPAS OpenSCD. |
| **Developer Docs** | Plugin developers and integrators (TypeScript, web components) | Build plugins, use the backend APIs and run CoMPAS. |
| **Contribute** | Contributors | Change CoMPAS itself: the OpenSCD core, the official plugins, the backend services and the docs. |

The main reader of the Developer Docs is someone **who builds a plugin**. They often work for a utility or a vendor, in their own repository, and they need no access to the CoMPAS repos.
People who change CoMPAS itself start in **Contribute**.

## Site Structure

```
Header:  Home | User Guide | Developer Docs | Contribute

Home                  (landing page, for everyone)
├── What is CoMPAS
├── Architecture at a glance
├── Try the demo
├── FAQ
└── Glossary

User Guide            (later phase)
├── Your first project in CoMPAS     learn   (walkthrough)
├── Working with SCL files           do
├── Using the editors                do
├── Validating your project          do
└── Adding plugins                   do

Developer Docs
├── Getting Started   learn        (minutes: set up and see a plugin run)
├── Tutorial          learn        (hours: zero to hero, one plugin, in chapters)
├── Core Concepts     understand   (how the platform works, applies to every plugin)
├── Plugins           do           (one task per page)
├── Deployment        do           (run CoMPAS with its backend)
└── Reference         look up      (API pages, no linear path)

Contribute
├── How to contribute
├── Repositories
├── Development setup
├── Guidelines
├── Releases
└── Writing documentation
```

**Core Concepts or Plugins?** Core Concepts only explains *how the platform works*, and every page there applies to every plugin. Anything a developer *does* belongs in Plugins.

## Linking Rules

* **Next** follows the sidebar order. The last page of a section points to the first page of the next section.
* **Concept, guide and reference link to each other.** Example: *Editing the document* (concept) ↔ *Edit API* (reference) ↔ *Editor plugins* (guide).
* **Each tutorial chapter ends with "Learn more" links** to the matching concept, guide and reference pages.
* **Reference pages have no Next link.** Readers look them up, so they only have See also links back to the concept and the guide.
* **Backend-only features carry a "CoMPAS only" badge.** They do not work in plain OpenSCD.

## Sidebar Labels

The page names in this outline are **page titles** (the H1 of the page). The left sidebar uses shorter **sidebar labels** (in Docusaurus: `title` and `sidebar_label`).

Rules for sidebar labels:

1. **Short.** 1–3 words, so they fit without wrapping.
1. **Don't repeat the section.** Under *Plugins*, write "Editor", not "Editor plugins".
1. **No "your" or "how to".** The section already gives the context.
1. **Number the tutorial chapters.** The numbers show the order and the reader's progress.
1. **Group a section once it has more than about 7 pages.** Use collapsible groups.

| Section | Page title (H1) | Sidebar label |
| ------- | --------------- | ------------- |
| Getting Started | Introduction | Introduction |
| | Set up your environment | Setup |
| | Quick start: Hello plugin | Quick Start |
| Tutorial | Chapter 1: A basic web component | 1. Web Component |
| | Chapter 5: Complex edits | 5. Complex Edits |
| Core Concepts | Architecture | Architecture |
| | The SCL document | SCL Document |
| | How plugins work | Plugin Basics |
| | Editing the document | Editing |
| | Forms and wizards | Forms & Wizards |
| Plugins | Plugin kinds | Overview |
| | Using frameworks | Frameworks |
| | Editor plugins | Editor |
| | Menu plugins | Menu |
| | Validator plugins | Validator |
| | Styling your plugin | Styling |
| | Storing plugin data | Storing Data |
| | Using backend services | Backend Services |
| | Testing plugins | Testing |
| | Publishing your plugin | Publishing |
| | Integrating plugins *(proposed)* | Integration |
| Deployment | Run CoMPAS with Docker | Docker |
| | Configure your distribution | Configuration |
| Reference | Plugin API · Edit API · Theme variables · npm packages · Backend APIs | Same, in title case |
| Contribute | How to contribute | Overview |
| | Repositories | Repositories |
| | Development setup | Setup |
| | Guidelines | Guidelines |
| | Releases | Releases |
| | Writing documentation | Docs |

Example with groups, if *Plugins* grows:

```
Plugins
├── Overview
├── Frameworks
├── Plugin Kinds ▸  Editor · Menu · Validator
├── Styling
├── Storing Data
├── Testing
└── Ship ▸  Publishing · Integration
```

## Decision: Edit API

The Edit API has a concept page (*Editing the document*) and a reference page (*Edit API*). The tutorial teaches it step by step.
Every plugin that changes the document needs the Edit API, so developers must be able to find it outside the tutorial.

---

## Outline

### Home

* **What is CoMPAS**: What CoMPAS does (configure IEC 61850 protection, automation and control systems), who uses it, and how it relates to OpenSCD (a distribution, not a fork). → *Architecture at a glance*
* **Architecture at a glance**: One diagram with the OpenSCD shell, plugins, the SCL document and the backend services, ending with the choice: User Guide, Developer Docs or Contribute.
* **Try the demo**: A link to [demo.compas.energy](https://demo.compas.energy/) and what to try there in 5 minutes. → *User Guide: Your first project*
* **FAQ**: Short answers to common first questions (license, browser support, offline use, do I need a backend?).
* **Glossary**: Short definitions of IEC 61850, OpenSCD and CoMPAS terms. Used by all tabs.

### User Guide *(later phase)*

* **Your first project in CoMPAS**: A walkthrough from opening an SCL file, through the main editors, to validating and saving, with links to the video tutorials. *(to be outlined later)* → *Working with SCL files*
* **Working with SCL files**: How to open, create, import, store in the backend and save SCL projects. → *Using the editors*
* **Using the editors**: How to use the main editors (substation, IEDs, communication, publisher, templates). → *Validating your project*
* **Validating your project**: How to run validation and fix the issues it reports. → *Adding plugins*
* **Adding plugins**: How to add a plugin by URL and manage the installed plugins.

### Developer Docs

1. **Getting Started**
   * **Introduction**: Who these docs are for, what you can build (plugins, backend integrations) and how the docs are organized. → *Set up your environment*
   * **Set up your environment**: How to install Node, pnpm and an editor, and how to get an OpenSCD to test in (local or demo). → *Quick start*
   * **Quick start: Hello plugin**: The smallest plugin that shows something in CoMPAS OpenSCD, in about 15 minutes. → *Tutorial: Chapter 1*

1. **Tutorial** *(to be outlined later: zero to hero, one plugin built across all chapters)*
   * **Chapters**: From a basic web component, through the core properties (`doc`, `docVersion`, `editor`), reading the document, the Edit API from insert to complex edits, storing data and theming, to integrating into CoMPAS. Each chapter ends with a working plugin and its finished code. → last chapter leads to *Core Concepts: Architecture*

1. **Core Concepts**
   * **Architecture**: How the shell loads plugins, which npm packages exist (`core`, `xml`, `forms`, `wizards`, `openscd`), and where distributions and the backend fit. → *The SCL document*
   * **The SCL document**: What an SCL file is, and the few IEC 61850 elements a plugin developer must know. → *How plugins work*
   * **How plugins work**: A plugin is a custom element loaded from a URL. It receives `doc`, `docs`, `docName`, `docVersion` and `editor` from the shell, and talks back through events. → *Editing the document*
   * **Editing the document**: Why plugins never change the DOM directly but send edit events, and how this enables undo/redo. → *Forms and wizards*
   * **Forms and wizards**: How plugins show forms to edit elements, and the move away from central wizarding. → *Plugins: Plugin kinds*

1. **Plugins**
   * **Plugin kinds** *(section start page)*: The three kinds (Editor, Menu, Validator), how to choose one, and a list of real plugins to learn from. → *Editor plugins*
   * **Editor plugins**: A plugin shown as a tab that displays and edits the document. Includes a minimal example. → *Menu plugins*
   * **Menu plugins**: A plugin started from the menu that runs one action through `run()`, such as an import or an export. Includes a minimal example. → *Validator plugins*
   * **Validator plugins**: A plugin that checks the document through `validate()` and reports issues. Includes a minimal example. → *Styling your plugin*
   * **Styling your plugin**: How the `--oscd-theme-*` variables work and how to use them, so the plugin looks right in every brand and in dark mode. → *Using frameworks*
   * **Using frameworks**: How to write plugins in Lit, plain JavaScript, Svelte or Vue, and what to watch out for. → *Storing plugin data*
   * **Storing plugin data**: When to store data in the SCL file, in the plugin state (`oscdApi`) or in the backend Custom Resources API. → *Using backend services*
   * **Using backend services** `CoMPAS only`: Which services exist, how to call them from a plugin, how to handle authentication and errors, and how to work without a backend. → *Testing plugins*
   * **Testing plugins**: How to unit test a plugin and test it in a running OpenSCD. → *Publishing your plugin*
   * **Publishing your plugin**: How to write the manifest (`plugin.json`), build and host your `index.js`, and get it into CoMPAS (`remote-plugins.json`) or the plugin list. → *Deployment*

1. **Deployment**
   * **Run CoMPAS with Docker**: How to start the full stack (OpenSCD, backend services, PostgreSQL, Keycloak) with Docker Compose, and how users and roles control access. → *Configure your distribution*
   * **Configure your distribution**: How to choose the plugins, the brand and the backend URLs for your own CoMPAS deployment. → *Reference*

1. **Reference**
   * **Plugin API**: All properties a plugin receives, all events it can send, and the plugin state API (`oscdApi`), with types.
   * **Edit API**: Every edit type (v2) with a short example, plus notes on the deprecated v1 and the Editor Action API.
   * **Theme variables**: A table of all `--oscd-theme-*` CSS variables and their meaning.
   * **npm packages**: What each OpenSCD package exports and when to use it, with a link to the generated TypeDoc.
   * **Backend APIs** `CoMPAS only`: Generated from the services' OpenAPI files, one page per API:
     * **SCL Data API**: Store, load, list and version SCL files.
     * **History API**: Search the history of stored SCL files.
     * **Archiving API**: Archive resources and search the archive.
     * **Locations API**: Manage locations and assign resources to them.
     * **Plugins Custom Resources API**: Let plugins store and load their own data entries.
     * **Other services**: CIM mapping, SCL auto alignment and SITIPE, each with a short summary and its API.

### Contribute

* **How to contribute**: Ways to help (code, plugins, docs, testing, feedback), the community (meetings, Slack, mailing list), the code of conduct and the DCO sign-off. → *Repositories*
* **Repositories**: A map of all CoMPAS repos, grouped by frontend, plugins, backend, deployment and docs, with archived repos marked and a link to the architecture decisions (ADRs). → *Development setup*
* **Development setup**: How to set up and test each part: the frontend (`open-scd`, `compas-open-scd`), the official plugins (`oscd-plugins`) and the backend (Java, Quarkus, Maven). → *Guidelines*
* **Guidelines**: Coding conventions (TypeScript, Java, commits, REUSE licensing), pull requests, the review process and the Definition of Done. → *Releases*
* **Releases**: How and when packages, plugins, services and the distribution are released. → *Writing documentation*
* **Writing documentation**: How to edit these docs, the style rules (simple language) and who owns each section.

---

## Reader Journeys

Example paths through the docs. Each one is a reader with a goal and the pages they visit in order.
Use them to check the structure: a journey should need no more than about 4 clicks and never end in a dead end.

| # | Reader | Goal | Path |
| - | ------ | ---- | ---- |
| 1 | New plugin developer | "I want to build a plugin for CoMPAS." | Home: What is CoMPAS → Architecture at a glance → **Developer Docs:** Introduction → Set up your environment → Quick start → Tutorial |
| 2 | Plugin developer who changes the document | "How do I insert an element so that undo works?" | Search "edit" → Editing the document (concept) → Edit API (reference) → Editor plugins (guide) |
| 3 | Plugin developer who stores data | "My plugin needs to save its settings." | Storing plugin data → Using backend services → Plugins Custom Resources API |
| 4 | Vendor developer | "How does my plugin get into a CoMPAS installation?" | Publishing your plugin → Configure your distribution |
| 5 | IT or operations person at a utility | "We want to run CoMPAS ourselves." | Home: Architecture at a glance → **Deployment:** Run CoMPAS with Docker → Configure your distribution |
| 6 | Engineer (end user) | "How do I configure a GOOSE message?" | Home: Try the demo → **User Guide:** Your first project → Using the editors → Glossary |
| 7 | Core contributor | "There's a bug in the wizard. Where is the code?" | **Contribute:** Repositories → Development setup → Guidelines |
| 8 | Backend contributor | "I want to add an endpoint to the SCL Data Service." | **Contribute:** Repositories → Development setup → Guidelines |
| 9 | Decision maker at a utility or vendor | "Should we use CoMPAS?" | Home: What is CoMPAS → Try the demo → FAQ → Contribute: How to contribute |

### Open Points from the Journeys

* **Deployment (journey 5).** Operators are not developers. If deployment content grows, move it to its own "Administration" tab, like the Nextcloud Admin manual.
* **Who uses CoMPAS (journey 9).** "What is CoMPAS" should show adopters, for example with company logos (each company must approve).
