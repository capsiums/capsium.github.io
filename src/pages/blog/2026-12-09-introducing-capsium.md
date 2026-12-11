---
layout: ../../layouts/Markdown.astro
date: 2026-12-09
authors:
  - Capsium
title: "Capsium: content applications as packages, served anywhere"
description: "Capsium defines the .cap package — a standard container that binds content, data, routes, and integrity into one file, under the CC 62001 specification — with a Ruby toolchain for packing, signing, encryption, a serving reactor, an OpenResty reactor, browser loading, and a public package registry."
---

A content application is three things that are usually deployed as three
projects. It carries content — documents, pages, media — authored and
versioned like any text; it carries data — datasets, indexes, structured
records — that the content references and that readers query; and it
carries the binding between them, the routes and metadata that state which
document appears at which address and which dataset backs which page.
Deploying such an application today is an exercise in reassembly: a static
host receives the files, a web server receives the routing rules, a
database receives the data, and the connections among the three live in
configuration that exists only on the deployment target.

The costs of that reassembly are familiar to anyone who has performed it
twice. The deployed result cannot be diffed against what was intended,
because the intent is spread across a build output, a server config, and a
database migration; a rollback is a memory exercise rather than a file
operation; and a package that works on one deployment target works there
only, because the wiring is the target's. Archive formats solved this
problem for software long ago — a package carries its dependencies, its
metadata, and its integrity evidence as bytes, and installers converged on
the contract — while content applications, whose ingredients are
stranger than binaries, kept the bespoke workflows.

Capsium is a standard container for that combination, with a toolchain for
its whole life. A Capsium package is a single `.cap` file — a zip archive
of content type `application/vnd.capsium.package` — that binds the
content, the data, the routes, and the integrity evidence into one
immutable artifact, and a family of tools packs, validates, signs,
encrypts, serves, and publishes it. The container format is specified in
the Capsium specification, CC 62001, and the tooling implements it; a
package created in 2026 opens in any conformant reactor, and a reactor
built by anyone who reads the specification serves any conformant package.
The project's own formulation is the contract view: a package is the
standardized contract between those who package and those who deploy, and
the contract is checkable rather than assumed.

## The anatomy of a package

The format's files divide the concerns, and each file is either authored
or generated, with the distinction stated in the specification. The
required `metadata.json` is the authored identity of the package: its
name in kebab case, its semantic version, its description, and two
persistent identifiers — a GUID and a UUID — with optional author,
license, repository, and dependency declarations. The generated files
describe what the packaging step found and decided. `manifest.json`
records every packaged path with its detected media type and visibility;
`routes.json` states the serving contract, enumerating static routes as
path-and-resource pairs, dataset routes exposed under the structured
prefix `/api/v1/data/`, and the dual routes that let an HTML document
appear both at its own path and as a directory index; `storage.json`
declares the datasets, each as a JSON Schema document or a SQLite
database, with optional overlay layers that a serving reactor may stack
above them; and `security.json` carries the checksums that the integrity
mechanism relies on, one SHA-256 digest per packaged file, computed at
pack time.

Two of the choices deserve their reasoning stated. The datasets may be
JSON Schema documents or SQLite databases because content applications
carry both kinds of data: reference data that a page consults is naturally
a schema-described document, while an application with real volume — a
searchable corpus, a photo index — is naturally a database, and the
format treats both as first-class datasets with the same route and
integrity treatment. The overlay layers exist because serving is not the
end of a dataset's life: a reactor that mounts a package can stack a
writable layer above the declared datasets, so an installation can record
its own state without mutating the package, whose immutability is the
property everything else depends on.

The division is deliberate: the human authors the identity, the tool
derives the facts, and a consumer of the package can tell which is which.
A reviewer of a package diff therefore sees the authored changes — a new
version, a dependency — separated from the generated ones, and a reactor
can trust the manifest because it can recompute it.

## Integrity, signing, and encryption

The integrity model is unconditional, and the project states it as a
serving precondition rather than a feature: a reactor checks every byte of
a package against `security.json` before it serves a single route, and a
package whose checksums fail is rejected rather than served. The property
this provides is stated in one line of the project's own description —
self-contained, immutable, untampered — and the mechanism behind it is
ordinary, verifiable cryptography. The check runs before serving rather
than after, because the useful moment to discover a corrupted transfer is
before the corrupted content has an address; a package that arrives
damaged fails loudly at mount time, with the failing file named by its
digest, instead of serving a silently wrong page to whoever requests it
first.

Beyond verification, the format carries trust and confidentiality in the
package itself. A package can be signed with RSA-SHA256, producing a
signature that standard tools such as OpenSSL can verify; it can be signed
in OpenPGP through the librnp library, placing the package in the web of
trust tooling that OpenPGP deployments already operate; and it can be
encrypted as a whole, with AES-256-GCM for the content and a key-encryption
wrapper in RSA-OAEP-SHA256, so that a package can be distributed through
untrusted channels and opened only by holders of the private key. An
optional `authentication.json` declares HTTP authentication requirements
for the served surface. The combination means the lifecycle questions —
who attests to this package, and who may read it — are answered inside
the artifact, independent of the channel that delivered it.

## The toolchain

The Ruby gem `capsium` implements the format and the workflow, and its
command surface follows the life of a package. `capsium package` carries
the creation and inspection commands — `pack`, `unpack`, `validate`,
`info`, and the direct readers `manifest`, `routes`, `metadata`, and
`storage` — together with the trust commands `sign`,
`verify-signature`, `encrypt`, and `decrypt`, the quality command
`test`, and the registry command `push`. `capsium reactor` serves a
package: it verifies the checksums, mounts the declared routes, exposes
the datasets at their structured paths, and serves on port 8864 by
default. The reactor supports multiple packages mounted side by side,
writable overlay layers above declared datasets, a GraphQL endpoint at
`/graphql`, and an introspection interface, so a single reactor can serve
an assembly of packages as one application. Auxiliary commands — `init`
to begin a package, `diff` to compare two, `convert` to adapt existing
content — cover the edges of the workflow, and `capsium install`,
`search`, and `info` reach the public registry.

The `validate` command deserves particular mention, because it is where
authoring mistakes stop being deployment surprises: it checks the
authored files against the specification's requirements — the metadata
completeness, the route references resolving to packaged resources, the
dataset declarations matching the packaged data — and reports the
violations before a package exists to deploy. The `test` command runs the
package's declared tests inside the reactor, so the serving behavior —
routes resolving, datasets answering — is exercised on the artifact that
will ship, not on a development directory that resembles it.

The workflow in three lines, from the gem's own documentation, is
complete enough to state here: fetch a published package, serve it, open
it.

```
wget https://github.com/capsiums/cap-story/releases/download/v0.9.0/story_of_claire-0.9.0.cap
capsium reactor serve story_of_claire-0.9.0.cap
open http://localhost:8864
```

Nothing between the fetch and the browser touches configuration: the
package carries its routes, and the reactor honors them.

## Reactors on other platforms

The Ruby reactor is the reference, and the serving contract has been
carried to the platforms where content is actually served. The
capsium-lua project implements the reactor as an OpenResty and Nginx
module: a package dropped into the packages directory is checksummed,
signature-checked, decrypted if necessary, and served by the Lua reactor,
and the project ships a Docker image definition for the OpenResty base.
The capsium-js project serves packages from a service worker in the
browser, and a WebAssembly build carries the format's parsing and
verification to any WebAssembly host. A browser extension loads a package
directly: it verifies the checksums and signatures, decrypts where
required, and renders the package at a synthetic origin derived from the
package's identifier, so a reader can open a `.cap` file as a site
without a server at all. Each of these implementations is a separate
conformant reader of the same specification, and the existence of four
independent reactors is the format's own conformance evidence.

The reactors differ in environment and agree in contract, and that
agreement is testable rather than aspirational. The conformance kit
implements the classes that the specification's conformance clause
defines, and a reactor that passes the kit accepts the packages that any
other passing reactor accepts. For a deploying organization this is the
practical meaning of the standard: the choice of serving platform is
reversible, because the packages do not change when the reactor does.

## The registry and the pipeline

Publishing completes the lifecycle, and it too is standardized. The
public registry is a static index — an `index.json` with the packages
beside it, served at capsium.org/registry — which makes the registry
itself a snapshotable, mirrorable artifact rather than a service. At the
time of writing it holds eleven packages, among them a personal blog, a
photo gallery, the story-of-claire demonstration package, and a signed
and encrypted demonstration package that exercises the trust features end
to end. The packaging steps are carried into continuous integration by
two GitHub Actions: `capsiums/pack-action` validates and packs a
repository's content into a `.cap` artifact on every build, and
`capsiums/publish-action` validates, packs, and opens a pull request
against the registry repository, so publication travels through the same
review that code does. A conformance kit implements the conformance
classes of the specification, and reactors — including the Lua one — are
badged against it.

The registry's static form is a deliberate design decision with
operational consequences. A registry that is a directory of files can be
mirrored by any web server, snapshotted by any archiving process, and
verified by the same digest discipline that the packages themselves use;
an organization that cannot reach the public registry can run the same
index on its own infrastructure, because the index is data rather than a
protocol. The two actions close the loop with the same economy: a
repository that produces content declares the pack action, and every
green build ends with a valid package; a maintainer who decides to
publish declares the publish action, and every release candidate arrives
at the registry as a reviewed pull request.

## History and specification

The project has been built in the open in order: the specification
repository was created in May 2024, the Ruby gem followed within days of
it, the browser extension and the demonstration package arrived the same
year, and the registry, the packaging actions, the WebAssembly build, and
the conformance kit completed the ecosystem in 2026. The specification
itself, CC 62001, is drafted in Metanorma and published at
standards.capsium.org, so the format's definition and its reference
implementation are maintained as separate, citable documents from the
first. The full name that the specification records for the project —
Common Architecture for Portable Secure Information Interchange and
Unified Management — describes exactly the three concerns this
announcement has described: portability of the artifact, security inside
it, and unified management of it across every platform that serves it.

## Availability

Capsium is developed in the open under the capsiums organization. The Ruby
gem is published on RubyGems as `capsium`, currently at version 0.6.0
under the MIT license, and installs with `gem install capsium` or
`bundle add capsium`; the specification is published at
standards.capsium.org; and the reactors, the actions, the registry, the
browser extension, and the conformance kit are available in the
organization's repositories. A content application that packs cleanly
today will pack identically tomorrow, because the format is versioned,
the tooling is deterministic, and the contract between the packager and
the deployer is a file that both can read.
