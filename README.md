# nmp-ui

Native, open-code Nostr UI primitives and components for
[NMP](https://github.com/pablof7z/nmp).

This repository is under active construction. Follow
[the production component epic](https://github.com/pablof7z/nmp-ui/issues/1)
for the implementation sequence and current truth.

The boundary is deliberate:

- NMP owns live event truth, relay routing, storage, and evidence.
- Linked `nmp-ui` primitives own reusable native behavior and accessibility.
- Source-installed components own polished, editable visual composition.
- Applications own navigation, product policy, and local customization.

No component in this repository opens its own relay connection or maintains a
second event cache.
