---
name: PluralBridge
app_id: pluralbridge

# adopter | research | planned | inactive
status: adopter

# sort position on /apps
order: 15

description: >-
  Free, open-source, privacy-focused plurality platform developed by
  Needs of the Many. Provides data preservation, recovery, member
  management, fronting history, and a flexible architecture supporting
  Systems, Groups, Places, and their relationships.
  
  Source includes REST API server, SQL database scripts, browser front end application,
  copious documentation and design notes

summary: >-
  PluralBridge is an independent, open-source plurality platform
  developed by Needs of the Many following the July 2026 shutdown
  of Simply Plural.

  The project began by preserving existing Simply Plural exports
  and subsequently developed methods to recover locally stored
  Simply Plural data from Android devices after the servers
  became unavailable.

  PluralBridge has expanded into a browser-based application with
  an independently designed database, REST APIs, account management,
  member profiles, fronting history, and privacy architecture.

  Its Plural Maps describe how a plural understands their world,
  supporting Systems, Groups, Places, Members, structural
  memberships, placements, and relationships without requiring
  every plural to use the same organizational hierarchy.

  The project supports development and testing of import paths
  for Simply Plural, PluralKit, and PluralPort formats.
  PluralPort is treated as an external, versioned interchange
  specification rather than PluralBridge's internal data model.

  Needs of the Many also collaborates with Joshua Reid of
  Lighthouse DID Hub on the plural-synthetic data generator,
  including canonical Plural Maps and reproducible test cases
  for validating application architectures.

# PluralPort-format import/export conformance.
# These flags do not describe PluralBridge's other import/export paths.
export: false
import: false

export_shape: >-
  PluralBridge development includes JSON-based data export and
  import workflows, including preserved Simply Plural data and
  PluralBridge-shaped collections. A native canonical PluralBridge
  interchange representation is under development.
  PluralPort-format conformance is not yet declared.

# PluralPort specification version
spec_version: null

platform: Browser-based application; Python recovery and SQL tooling

license: GPL-3.0

repo: https://github.com/needsofmany/PluralBridge
last_verified: 2026-12-15
website: https://thepluralbridge.org

apple_store: null
google_play: null
logo: null
self_reported: true

# PluralPort v0.1 module conformance.
# null means no conformance claim has been made.
# Notes may describe independently implemented PluralBridge features.
modules:
  # Core records
  - key: systems
    support: null
    note: >-
      PluralBridge models Systems as one of several possible
      structural anchors. An account may contain multiple
      Systems or no Systems.

  - key: members
    support: null
    note: >-
      Member profiles are part of the browser application.
      Member data can also be recovered from preserved
      Simply Plural exports and supported device backups.

  - key: fronting
    support: null
    note: >-
      PluralBridge includes fronting history and active-front
      data modeling. Preserved Simply Plural fronting records
      include timestamps and historical entries.

  - key: groups
    support: null
    note: >-
      Groups are first-class objects in the PluralBridge
      architecture and can participate in structural
      relationships, memberships, and placements.

  - key: taxonomy
    support: null
    note: >-
      Plural Maps describe flexible structures and relationships
      among Systems, Groups, Places, and Members.

  - key: custom_fields
    support: null
    note: >-
      Custom-field data is represented in preserved
      Simply Plural exports and recovery datasets.

  - key: notes
    support: null
    note: >-
      PluralBridge's canonical design treats member Notes
      as belonging to Members, with contextual relationships
      represented separately from ownership.

  - key: assets
    support: null
    note: >-
      Avatar data is supported by historical export tooling.
      Recovery of avatars from post-shutdown Android backups
      remains a separate investigation.

  - key: privacy
    support: null
    note: >-
      PluralBridge separates structural relationships from
      access authority. Privacy, visibility, ownership,
      permission inheritance, and account isolation are
      central architectural concerns.

  # Optional modules
  - key: chat
    support: null
    note: null

  - key: boards
    support: null
    note: null

  # Provisional in PluralPort v0.1
  - key: relationships
    support: null
    note: >-
      PluralBridge models parent/child, sibling, related,
      associated, and evolving relationships. Structural
      relationships do not independently grant access.

  # Provisional in PluralPort v0.1
  - key: polls
    support: null
    note: null

  - key: reminders
    support: null
    note: null

  - key: habits
    support: null
    note: null

  - key: proxy
    support: null
    note: null

  - key: sharing
    support: null
    note: >-
      Visibility and permission rules are designed separately
      from structural placement and membership.

  - key: safety
    support: null
    note: >-
      Data ownership, privacy, validation, auditing, and
      controlled account deletion are part of the
      PluralBridge security architecture.

# Relevant projects, specifications, and technical references
links:
  - label: PluralBridge project website
    href: https://thepluralbridge.org/

  - label: PluralBridge source repository
    href: https://github.com/needsofmany/PluralBridge

  - label: PluralBridge data recovery guidance
    href: https://thepluralbridge.org/export-now

  - label: PluralBridge technical documentation
    href: https://thepluralbridge.org/docs

  - label: PluralPort interchange specification
    href: https://pluralport.com/format/

  - label: PluralPort specification repository
    href: https://github.com/PluralPort/spec

  - label: PluralKit repository
    href: https://github.com/PluralKit/PluralKit

  - label: Simply Plural official shutdown announcement
    href: https://apparyllis.com/simply-plural-will-be-discontinued.html

  - label: Lighthouse DID Hub
    href: https://lighthousedid.com/

  - label: Lighthouse importer and interoperability discussion
    href: https://github.com/needsofmany/PluralBridge/issues/38#issuecomment-5227545557

  - label: Pluralpedia
    href: https://pluralpedia.org/w/PluralBridge

---

## About PluralBridge

PluralBridge is a free, open-source plurality platform developed
by Needs of the Many.

The project began in response to the shutdown of Simply Plural
on July 1, 2026. Its original purpose was to help people preserve
their existing System data and maintain access to information
they had accumulated over years of using the application.

The project subsequently expanded into a broader effort involving
data recovery, independent application development, interoperability,
and flexible architectural modeling.

PluralBridge is independently designed and is not affiliated with
Simply Plural, Apparyllis, PluralKit, or PluralPort.

## Data preservation and recovery

Simply Plural's shutdown created a significant problem for users
who had not exported their information before the servers went
offline.

Needs of the Many investigated whether data remaining on users'
devices could still be recovered.

That work resulted in documented procedures for extracting
locally preserved Simply Plural information from supported
Android backup configurations.

Recovered data can include:

- Member records and profile information.
- Fronting history and timestamps.
- Custom fields and privacy information.
- System records.
- Other locally cached Simply Plural information.

Device-specific recovery capabilities and limitations are
documented on the PluralBridge website.

Users retain control of their recovered information. Private
exports, credentials, and System data should not be submitted
to public repositories, GitHub issues, or project email accounts.

## Application architecture

PluralBridge is being developed as a browser-based application
using an independently designed database and REST API architecture.

The application is intended to provide a common environment for
managing plural information while accommodating substantial
differences in how individual plurals understand their worlds.

Its architecture includes:

- Accounts and identity management.
- Systems, Groups, Places, and Members.
- Structural membership and object placement.
- Relationships between objects.
- Member profiles and fronting history.
- Privacy and visibility controls.
- Permission inheritance.
- Import and export workflows.
- Validation, auditing, and data ownership controls.

The project separates structural relationships from access
authority. A relationship between objects does not automatically
grant permission to access or modify them.

## Plural Maps

A Plural Map describes how a plural understands their world.

Needs of the Many has developed twelve canonical Plural Maps
representing different structural arrangements, including
configurations involving multiple Systems and configurations
containing no System objects at all.

These examples demonstrate composable architectural principles,
rather than prescribing a single organizational model.

Plural Maps provide a vocabulary for discussing, testing,
and refining the representation of plurality across
different software applications.

Some example models:

* Simple Single-System Plural Map
A person signs in and has one System.

```text
Account
├── System: The Harbor
│   ├── Member: A
│   ├── Member: B
│   ├── Member: C
│   └── Groups
│       ├── Group: Dancers
│       │   ├── Member: B
│       │   └── Group: Ballet
│       │       └── Member: A
│       └── Group: Musicians
│           ├── Member: A
│           └── Member: C
├── Notes
└── Front history
```
This is the simple default: one Account, one System anchor, members and groups inside it, and one focused anchor context.

* Multiple Top-Level Systems Plural Map
A person has more than one root-level System. Neither root owns the other.

```text
Account
├── System: The Harbor
│   ├── Member: A
│   ├── Member: B
│   └── Groups
│       └── Group: Harbor Group
│           ├── Member: A
│           └── Member: B
├── System: The Observatory
│   └── Member: C
├── Notes
└── Front history
```
This supports two distinct top-level Systems. 
Both are root anchors because neither is placed beneath another anchor.

* Related Systems Plural Map
Two Systems are related without a parent / child placement.

```text
Account
├── System: The Archive (related->The Harbor)
│   └── Member: C
├── System: The Harbor (related->The Archive)
│   ├── Member: A
│   ├── Member: B
│   └── Groups
│       └── Group: Harbor Group
│           ├── Member: A
│           └── Member: B
├── Notes
└── Front history
```
This could represent shared history, partial overlap, a past structure, 
or a loosely connected internal organization.

* Non-Tree / Graph Plural Map
Some Systems may have overlapping or cross-linked relationships.

```text
Account
├── System: A (related->B)
│   ├── Member: A1
│   ├── Member: A2
│   └── Groups
│       └── Group: A Group
│           ├── Member: A1
│           └── Member: A2
├── System: B (sibling->C)
│   └── Member: B1
├── System: C (associated->A)
│   └── Member: C1
├── Notes
└── Front history
```
Relationship examples:

A --related--> B
B --sibling--> C
C --associated--> A
This breaks the ordinary tree assumption. The structure becomes a graph 
of relationships instead of a single trunk with branches.

* Non-System Anchors Plural Map
A top-level Place contains Group and Place anchors, with no Systems anywhere in the structure.

```text
Account
├── Place: Central Hub
│   ├── Group: The Harbor
│   │   ├── Member: Popeye
│   │   └── Member: Gilligan
│   └── Group: Main House
│       └── Place: Waiting Room
│           ├── Member: Mickey
│           └── Member: Minnie
├── Notes
└── Front history
```
Members can be organized through Groups and Places without requiring a System.

## Interoperability

PluralBridge is developing import and export capabilities
with attention to the formats used by other plural applications.

Relevant formats include:

- Simply Plural
- PluralKit
- PluralPort / OpenPlural

The project uses source-specific import handling and an
independent internal data model.

PluralPort is recognized as a versioned interchange
specification. PluralBridge intends to support compatible
interchange without requiring its database architecture
to conform to another application's internal assumptions.

Compatibility and conformance claims will be updated as
implementation and testing progress.

## Synthetic data generation and Lighthouse DID Hub

Needs of the Many collaborates with Joshua Reid of
Lighthouse DID Hub on the plural-synthetic generator.

The collaboration includes incorporating canonical
Plural Maps into synthetic test fixtures and using those
examples to examine architectural assumptions.

The work explores:

- Faithful representation of canonical Plural Maps.
- Structural membership and placement.
- Relationships between Systems, Groups, Places, and Members.
- Zero-System configurations.
- Reproducible synthetic datasets.
- Parameterized member counts for scalability testing.
- Import/export and interoperability test scenarios.

Joshua developed the original synthetic generator.
Needs of the Many contributes architectural examples,
testing requirements, and related development work.

The collaboration supports the broader goal of producing
software models and test data that other developers can
examine, challenge, and reuse.

## Development status

PluralBridge is targeting our first release in January 2027.

Work includes the browser application, account and
identity infrastructure, member management, data import,
fronting history, structural relationships, permissions,
and supporting developer documentation.

Historical recovery tools and documentation remain
available in the public repository.

The project is also developing its native data interchange
representation and reviewing compatibility with
external formats.

PluralPort-specific import/export conformance has not
yet been declared.

## Project philosophy

PluralBridge is designed around the principle that plurals
should be able to represent their experiences and manage
their information without being forced into a single
structural model.

Simple configurations should remain simple to use.
More complex configurations should have access to
additional capabilities when needed.

Needs of the Many welcomes technical discussion,
community feedback, and collaboration with other
open-source projects.

The objective is to build with the community and
contribute useful ideas, tools, and architectural
principles to the wider plural software ecosystem.

## Additional information

Website: https://thepluralbridge.org/

Repository: https://github.com/needsofmany/PluralBridge

Documentation: https://thepluralbridge.org/docs

Data recovery: https://thepluralbridge.org/export-now
