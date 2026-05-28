# RemoteGraph `interleave` → sdk-py `interleave_projections` (sequenced PR)

**Date:** 2026-05-28
**Branch:** `nh/remote-graph-interleave`, stacked on `nh/remote-graph-v3-streaming` (PR #7927).
**PR base:** `nh/remote-graph-v3-streaming` (sequenced / stacked PR).

## Goal

Wire the sync RemoteGraph v3 streaming adapter's `interleave(*names)` — currently a
`raise NotImplementedError` stub left by PR #7927 — to the `interleave_projections`
method added to the SDK's `SyncThreadStream` by PR #7935. This unblocks
flat-namespace multi-channel interleaving over a `RemoteGraph` run, matching the
local `GraphRunStream.interleave` surface.

This is the deferred "Phase 7" follow-up from
`docs/superpowers/plans/2026-05-28-sdk-py-interleave-projections.md` (on the #7935
branch), realized as a sequenced PR rather than waiting for #7927 to land on `main`.

## Context

- **PR #7927** (`nh/remote-graph-v3-streaming`): adds v3 streaming to `RemoteGraph`
  via `libs/langgraph/langgraph/pregel/_remote_run_stream.py`. The **sync** adapter
  `_RemoteGraphRunStream.interleave(*names)` raises `NotImplementedError`. The
  **async** adapter `_AsyncRemoteGraphRunStream` deliberately has **no** `interleave`
  (mirroring local `AsyncGraphRunStream`; async callers compose with
  `asyncio.gather`).
- **PR #7935** (`nh/sdk-py-interleave-projections`): adds `interleave_projections(channels)`
  to both `SyncThreadStream` and `AsyncThreadStream` in `libs/sdk-py`. It yields
  `(channel_name, item)` tuples over a flat namespace of channels (`"values"`,
  `"messages"`, `"tool_calls"`, `"subgraphs"`, plus extension names).
- `self._sdk` on the sync adapter is a `SyncThreadStream`.

## Decisions

1. **Sync only.** Wire only `_RemoteGraphRunStream.interleave`. The async adapter
   stays without `interleave`, honoring PR #7927's deliberate parity with local
   `AsyncGraphRunStream`. `AsyncThreadStream.interleave_projections` exists but is
   not surfaced on the async RemoteGraph adapter.
2. **No dependency pin — logical dependency on #7935.** A git-branch pin of
   `langgraph-sdk` was attempted and rejected: this monorepo has a circular editable
   path-source relationship (`libs/langgraph` sources `langgraph-sdk` from `../sdk-py`;
   `libs/sdk-py` dev-depends on `langgraph` from `../langgraph`). Pinning `langgraph-sdk`
   to a git URL makes one package simultaneously the local workspace member (`sdk-py`)
   and a git checkout, which uv cannot resolve — every lib whose resolution pulls in
   `langgraph` (sdk-py, cli, prebuilt) then fails `uv sync`. In-repo, `langgraph` already
   uses the local editable `../sdk-py` (never PyPI), so no pin is needed: `interleave_projections`
   becomes available automatically once #7935 lands. The `langgraph-sdk` source stays the
   editable path. This PR is logically sequenced after #7935.

## Changes

### 1. Production change — `libs/langgraph/langgraph/pregel/_remote_run_stream.py`

Replace the sync stub:

```python
def interleave(self, *names: str) -> Iterator[tuple[str, Any]]:
    raise NotImplementedError
```

with delegation:

```python
def interleave(self, *names: str) -> Iterator[tuple[str, Any]]:
    yield from self._sdk.interleave_projections(list(names))
```

`interleave_projections(channels)` yields `(channel_name, item)` tuples in arrival
order — the same shape the adapter's signature already declares and that local
`GraphRunStream.interleave` returns. No other adapter surface changes.

### 2. No dependency change — `libs/langgraph/pyproject.toml` untouched

`langgraph-sdk` stays the editable path source (`{ path = "../sdk-py", editable = true }`).
See decision 2 for why a git pin is incompatible with the monorepo. `interleave_projections`
resolves from the local workspace once #7935 is in the tree.

### 3. Test change — `libs/langgraph/tests/test_remote_graph_v3.py`

- **Replace** `test_sync_interleave_raises_not_implemented` with
  `test_sync_interleave_delegates_to_interleave_projections`: set
  `sdk_thread.interleave_projections.return_value` to a known list of `(channel, item)`
  tuples, then assert `list(stream.interleave("values", "messages"))` equals that list
  **and** `sdk_thread.interleave_projections.assert_called_once_with(["values", "messages"])`
  (verifies the `*names` → list conversion, passthrough, and order).
- **Keep** `test_async_adapter_has_no_interleave` unchanged.

## Verification

- `cd libs/langgraph && make format && make lint && TEST="tests/test_remote_graph_v3.py -v" make test`.
  The delegation test mocks `sdk_thread`, so it proves the wiring regardless of whether the
  local `../sdk-py` yet has `interleave_projections`.

## Scope / risks / follow-ups

- Diff is ~1 production line + 1 test swap. No dependency change, no async surface change,
  no server change.
- **Sequencing:** the `interleave` method calls `self._sdk.interleave_projections(...)`, which
  only exists once #7935 is in the tree. The unit test mocks the SDK, so CI is green now;
  the feature activates at runtime once #7935 merges to `main` (the editable `../sdk-py`
  then provides the method). No follow-up cleanup needed (no pin to revert).
- Rebase onto `main` after #7927 lands.

## Out of scope

- Adding `interleave` to the async RemoteGraph adapter or local `AsyncGraphRunStream`.
- Any change to `libs/sdk-py` (owned by #7935).
- Server-side plumbing.
