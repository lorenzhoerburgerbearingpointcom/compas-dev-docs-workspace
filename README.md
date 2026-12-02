# CoMPAS Developer Documentation

This project creates one developer documentation for CoMPAS OpenSCD.
It includes a tutorial that shows how to build a plugin.

The CoMPAS Meetup on 14 September 2026 decided to start this work.


## Strategy

CoMPAS grows when people use it and contribute to it.
Both need a platform that is easy to start with.
Good documentation is the key to this.

We serve two audiences:

* **End users** configure IEC 61850 systems with CoMPAS. They need to learn the tool quickly.
* **Developers** extend CoMPAS with plugins and fixes. They need to understand the architecture and the plugin API.

This project starts with the developer documentation.
More developers bring more plugins and features, and this makes CoMPAS more useful for end users.
The end user documentation follows in a later phase.

## Objectives

1. **Fast onboarding.** A new developer understands what CoMPAS is and how it is built after reading the introduction.
1. **First plugin.** A new developer can build, run and integrate a plugin by following the tutorial alone.
1. **One place.** All developer documentation lives in one location. It is easy to find for new and existing developers.
1. **Community owned.** The community reviews the documentation. Each section has an owner who keeps it up to date.

## Scope

**In scope:** Documentation and tutorials for developers.

**Out of scope:** Documentation for end users.
We will add it later, so the structure should leave room for it.

## Roadmap

| When    | Milestone                                  |
| ------- | ------------------------------------------ |
| Q4 2026 | Existing docs are collected and gaps are known |
| Q4 2026 | Outline and publishing approach are agreed |
| Q1 2027 | Documentation is written and reviewed      |
| Q1 2027 | Documentation goes live                    |

## Tasks

**Status:** ⬜ Open · 🟡 In progress · ✅ Done · ⛔ Blocked

1. ⬜ **Collect existing docs.** List which documentation exists and where it lives. See [Existing Docs](existing-docs.md).
1. ⬜ **Choose a publishing approach.** Options are Confluence (as Seapath does) or Markdown in a dedicated repository.
1. ⬜ **Decide how people find the docs.** One option is a central CoMPAS website. See [Option: CoMPAS Website](#option-compas-website).
1. ⬜ **Write the documentation outline.** Add a short description for each section.
1. ⬜ **Write the tutorial outline.**
1. ⬜ **Assign writers** to each section.
1. ⬜ **Present and review** with the community.
1. ⬜ **Publish** the documentation.

## Example Documentation Outline

### Introduction

* What is CoMPAS?
* Architecture. CoMPAS OpenSCD is plugin based.

### Plugin API Reference

A complete reference of the plugin API.

### Tutorial: Build Your First Plugin

1. Learn the plugin API
1. Style your plugin
1. Integrate your plugin into CoMPAS OpenSCD
1. Examples and libraries for Svelte, JavaScript, TypeScript and LitElement

**Idea:** Provide an `npx` generator that creates a new plugin project.

## Publication Options

- [Confluence](https://lf-energy.atlassian.net/wiki/spaces/SHP/overview?homepageId=32538629)
    - ✅ Easy to Maintain
    - ✅ Non "technical ususer" can contribute
    - ✅ CMS Management
    - ✅ Already exists
    - ❌ Need to change existing structure for easy user guidance
- Documentation as dedicated Website (Markdown)
    - ✅ Version Control
    - ✅ Some documentation parts already published like this (e.g. [Contributing Guide](https://com-pas.github.io/contributing/))
    - ✅ Version Control
    - ❌ Ony managable for "technical" users
    - ❌ Needs publishing infra (e.g. GH Pages)

### Access

- [LF Energy CoMPAS Project](https://lfenergy.org/projects/compas/)
  - ✅ already exists
  - ❌ noise by other projects
  - ❌ limited customizations
- Dedicated Project Websites
  - Done my LF Energy Projects: [Seapath](https://seapath.energy/), [CityLearn](https://www.citylearn.net/),[Dynawo](https://dynawo.github.io/),[OpenSTEF](https://openstef.energy/)
    - OpenSTEF and Seapath have same website template: does LF Enegry Provide WP with Theme?
  - ✅ central source of project (end-users, developers, contributors)
  - ✅ customizations
  - ❌ need to create website

## Option: Dedicated CoMPAS Project Website

A central website is one way to publish and promote the documentation.
It helps new and existing users find CoMPAS.
It shows what CoMPAS does, offers a demo and links to all resources.

The website is a single page application. The [Seapath landing page](https://seapath.energy/) is the reference.
Website could reference to documentaiton in Confluent.

**SEO keywords:** CoMPAS OpenSCD, OpenSCD, IEC 61850 System Configuration Tool (SCT), IEC 61850 Configurator

### Page Content

* Linux Foundation banner and Silver Badge as social proof
* Social links: LinkedIn, GitHub and email if applicable
* Hero section with a short text and a high quality YouTube video of about 15 minutes. The video explains what CoMPAS is, shows the features and gives a demo.
* Detailed explanation of CoMPAS
* Link to the demo page: [Try it yourself]()
* Links to the developer documentation
* Features
* Meeting calendar
* FAQs
* Logos of contributors and users. Each company must approve this first.
* How to get involved and contribute
* Blog (optional), for example about the LF Energy Meetup

### Visibility and Traffic

* **Backlinks:** Change the link on the [LF Energy project page](https://lfenergy.org/projects/compas/) from Confluence to the new website.
* **LinkedIn:** Share updates and new content.
