# CoMPAS Documentation Outline (for Review)

This is the proposed structure of the central CoMPAS documentation.
Please review it and give feedback or approve it. The full version with details is in [docs-outline.md](docs-outline.md).

**Tool:** Docusaurus, published on GitHub Pages.

## Header

**Home** · **User Guide** · **Developer Docs** · **Contribute**

## Home
Landingpage *For everyone.*

LF Energy Project - OpenSSF Status 

* **What is CoMPAS**: What it does, who uses it.
* **Try the demo**: A link to the online demo.
* ** Features **: Core Featuers
* **Architecture at a glance**: One diagram of the frontend, plugins and backend.
* **FAQ**: Common first questions.
* **Contributors**: List of contributor logos

## User Guide
*For engineers who use CoMPAS. Written in a later phase.*

* **Your first project in CoMPAS**: A walkthrough from opening a file to saving it.
* **Working with SCL files**: Open, create, import and save.
* **Using the editors**: The main built-in editors.
* **Validating your project**: Find and fix issues.
* **Adding plugins**: Add a plugin by URL.

## Developer Docs
*For developers who build plugins.*

**Getting Started**
* **Introduction**: Who the docs are for and what you can build.
* **Set up your environment**: Tools you need.
* **Quick start**: Your first plugin in about 15 minutes.

**Tutorial**
* **Build a plugin from zero to hero**: One plugin, built step by step over several chapters.

**Core Concepts**
* **Architecture**: How the shell, packages and plugins fit together.
* **The SCL document**: What a plugin developer must know about SCL.
* **How plugins work**: Plugin properties and events.
* **Editing the document**: Edit events and undo/redo.
* **Forms and wizards**: How plugins show forms.

**Plugins**
* **Plugin kinds**: Editor, Menu and Validator, and how to choose.
* **Editor plugins**: Plugins shown as a tab.
* **Menu plugins**: Plugins that run one action.
* **Validator plugins**: Plugins that check the document.
* **Styling your plugin**: Theme variables and dark mode.
* **Using frameworks / libs**: Lit, JavaScript, Svelte or Vue.
* **Storing plugin data**: Where to save data. (custom-resource-api)
* **Testing plugins**: Unit tests and testing component etc.
* **Publishing your plugin**: Build, host and add it to CoMPAS.
* **Integrate your plugin**: Build, host and add it to CoMPAS.

**Deployment**
* **Run CoMPAS with Docker**: Start the full stack.
* **Configure your distribution**: Choose plugins, brand and backend.

**Reference**
* **Plugin API**: All plugin properties and events.
* **Edit API**: All edit types.
* **Theme variables**: All CSS theme variables.
* **npm packages**: What each package exports.
* **Backend APIs**: The REST APIs, generated from OpenAPI. *CoMPAS only*

## Contribute
*For people who change CoMPAS itself.*

* **How to contribute**: Ways to help and how to join the community.
* **Repositories**: A map of all CoMPAS repos.
* **Development setup**: Run the frontend, plugins and backend locally.
* **Guidelines**: Coding rules, pull requests and reviews.
* **Releases**: How releases work.
* **Writing documentation**: How to edit these docs.

## Please Decide

1. Do you approve the four tabs and this outline?
1. Do you agree with Docusaurus on GitHub Pages?
1. Should existing plugin docs from `oscd-api` and `open-scd` move here?
1. Who owns which section?
