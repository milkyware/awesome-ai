# Breaking Change Check

A breaking change requires a consumer to modify code, configuration or data to keep working after merge. Commit markers are evidence but not proof: labelled commits can be harmless to consumers, and unlabelled commits can still break them. Review both the commit messages and the diff.

## Commit markers

Inspect every commit in `origin/<base>..HEAD` for either marker:

- a `!` immediately before the colon in the prefix, as in `feat(api)!: drop the v1 token endpoint`;
- a `BREAKING CHANGE:` or `BREAKING-CHANGE:` footer.

A marker is a candidate, not a verdict. Confirm the impact against the diff and report what breaks.

## Diff signals

Treat a change as a candidate breaking change when it does any of the following:

- Removes, renames or changes the signature of a public API, command, endpoint, event or exported type.
- Removes or renames a CLI flag, environment variable or configuration key, or changes its meaning or default.
- Changes persisted data, a schema or a migration without backward compatibility.
- Changes an output format, protocol or file layout that a consumer parses.
- Upgrades a dependency across a major version with breaking changes that reach the public surface.
- Changes a distributed contract, such as a package manifest, template, plugin or agent interface.

Internal refactors, tests, documentation, comments and formatting are not breaking unless they change documented behaviour. When it is unclear whether a surface is public, report the candidate instead of clearing it silently.

## Mitigation

Mitigation removes or bounds the impact on consumers. Examples include:

- the product is pre-release or not yet live;
- a migration path or upgrade guide ships with the change;
- a deprecation window keeps the old behaviour available;
- a compatibility shim or feature flag preserves the old contract.

Ask the user whether mitigation exists; never infer it from the diff. A breaking change with mitigation keeps an unmarked title and records the break and mitigation in the body. A breaking change with no mitigation uses the `!` marker and explains the break in the body.
