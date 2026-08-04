# Villages

> **Status: data model and API are complete, but no in-game commands exist yet.** `VillageCommand` in the `paper` module is currently an empty class — the plugin registers it, but there's no player-facing way to found, join, or manage a village through this repository yet. If you're looking to contribute, implementing commands against the API below is exactly the kind of thing this repo needs.

Villages is a larger-scale player settlement system for [Eternal Empires](https://eternalempires.net) — similar in spirit to [guilds](https://github.com/eternalempires/guilds), but modeling a whole settlement with a mayor, inhabitants, a level, and its own bank, rather than a smaller player group.

## The design

A `Village` has a name, a level, a `VillagePlayer` mayor, a list of inhabitant `VillagePlayer`s, and a `steer` value (a tax/upkeep rate). Its `VillageBank` holds a balance that inhabitants can deposit into or withdraw from. A `VillagePlayer` in turn tracks which villages they own (as mayor) and which they belong to as a resident. None of this is exposed through commands yet — the model exists and is persisted (`VillageModel`, `VillagePlayerModel`), but building or joining a village currently has to happen through the API directly.

## The API

`VillageProvider` is the entry point for looking up villages and village players. From a `Village` you get its mayor, inhabitants, level, bank, and tax rate; `VillageBank` exposes `deposit`/`withdraw` against a specific `VillagePlayer`.

## Modules

- **`api`** — the public interfaces (`Village`, `VillagePlayer`, `VillageBank`, `VillageBankActionType`, `VillageProvider`). Complete and published for other plugins to depend on.
- **`common`** — the MongoDB-backed data model (`VillageModel`, `VillagePlayerModel`) via Morphia. Complete.
- **`paper`** — the Paper plugin. Registers an empty command class; no actual player-facing commands exist yet.

## Requirements

Java 21, Paper 1.21 or newer, and a MongoDB instance.

## Building

```bash
./gradlew build
```

## Using the API from another plugin

If you're building tooling against villages, or contributing the missing commands, depend on `villages-api`:

```groovy
repositories {
    maven {
        url 'https://packages.eternalempires.net'
    }
}

dependencies {
    compileOnly 'net.eternalempires:villages-api:VERSION'
}
```

Replace `VERSION` with the release you want to target — see the [Releases](https://github.com/eternalempires/villages/releases) page for available versions.

## License

See [LICENSE](LICENSE).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Implementing the in-game commands (found/join/leave/bank management) against the existing `api`/`common` is an especially good starting point.
