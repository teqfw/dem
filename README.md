# @teqfw/dem

<img src="skills/teqfw-dem/assets/teqfw.png" alt="TeqFW" width="64">

[![npm version](https://img.shields.io/npm/v/@teqfw/dem)](https://www.npmjs.com/package/@teqfw/dem)
[![CI](https://github.com/teqfw/dem/actions/workflows/ci.yml/badge.svg)](https://github.com/teqfw/dem/actions/workflows/ci.yml)
[![License](https://img.shields.io/npm/l/@teqfw/dem)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-included-blue)](skills/teqfw-dem/SKILL.md)

> **Human-governed. Agent-built. Agent-ready.**

Compose declarative logical data models from independent package fragments and use portable repository contracts. Hosts choose the physical storage and integrate the selected entities.

## Why use it

DEM compiles Format 2 schemas, resolves dependencies and identifies the resulting model. Shared repository semantics let application features use the same logical model in Node.js and browsers.

## Getting started

Requires Node.js 22 or newer for this example. Install `@teqfw/di` as a peer:

```sh
npm install @teqfw/dem @teqfw/di
```

From a host package with DEM installed, run this Node.js composition root. It prints the compiled entity and fingerprint.

```js
import Container from '@teqfw/di';
import NamespaceRegistry from '@teqfw/di/node/registry/namespace';
import * as fs from 'node:fs/promises';
import * as path from 'node:path';

const namespaces = await new NamespaceRegistry({fs, path, appRoot: process.cwd()}).build();
const container = new Container({
    namespaces: namespaces.map(({prefix, dirAbs, ext}) => ({prefix, target: dirAbs, defaultExt: ext})),
});
const registry = await container.get('TeqFw_Dem_Registry$');
registry.finalize();
const compiler = await container.get('TeqFw_Dem_Compile$');
const result = await compiler.exec({
    schemas: [{
        packageName: '@example/app',
        filename: 'etc/dem-schema.json',
        document: {
            $format: 2,
            $namespace: '/app/',
            user: {attributes: [{name: 'id', type: {name: 'identity'}}]},
        },
    }],
});
compiler.assertResult({value: result});
console.log(result.model.entities['/app/user'], result.fingerprint);
```

## Agent Skill

The package includes the version-matched [teqfw-dem skill](skills/teqfw-dem/SKILL.md).
A host can mount it in its agent catalog:

```sh
mkdir -p .agents/skills
ln -s ../../node_modules/@teqfw/dem/skills/teqfw-dem .agents/skills/teqfw-dem
```

A global skill is another option. Installation does not activate skills automatically.

## Scope and limitations

DEM does not provide storage, migration, synchronization or cross-storage transactions. Adapters implement supported capabilities and reject unsupported requirements. Host maps use Format 1; legacy Format 1 schemas are rejected. See the skill for composition, identity, history, extensions and repository contracts.

## Part of Tequila Framework

Tequila Framework (TeqFW) is an open-source JavaScript platform for building and
evolving modular web applications with AI coding agents under human direction.
Alex Gusev created and governs the platform; Codex agents write and maintain its
code under his direction. Package Agent Skills give coding agents version-matched
guidance; deployed applications do not require an agent to run.

[TeqFW website](https://teqfw.com/) · [TeqFW packages](https://github.com/teqfw) ·
[ADSM](https://leanpub.com/adsm-en) ·
[Platform Agent Skill on npm](https://www.npmjs.com/package/@flancer32/skill-teqfw-platform) ·
[Alex Gusev](https://wiredgeese.com/) · [GitHub](https://github.com/flancer64)

## License

[Apache License 2.0](LICENSE).
