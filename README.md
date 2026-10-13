> **Stood down, 13 October 2026.**
>
> Lodestar is offline, and so is everything else I was running for The Graph.
>
> I answered 55 support issues, wrote over 50 forum posts, built and tested over 100 open repos, and helped subgraph devs, indexers and Lodestar users nearly every day. Alone, and unpaid.
>
> Every ask for funding, from a tiny grant ([GIP-0090](https://forum.thegraph.com/t/gip-0090-community-allocation-of-0-1-of-issuance-to-the-nights-watch/7083/2)) to part-time work for the Foundation, was met with hostility. I cant keep going without funding.
>
> To follow my work: [nuthatch-indexer.com](https://nuthatch-indexer.com/)

---

# Epoch Block Oracle nest

A Nuthatch nest for the Graph Epoch Block Oracle transport on Arbitrum One, replacing the on-chain
surface of deployment `QmeqJqJTZg3xqYaYhvc35JzyB7RBqEyJeexjTBDykvxNkJ`.

```sh
nuthatch init --from https://github.com/nuthatch-org/epoch-block-oracle-nest
```

`ebo_data_edge_messages` provides the canonical EventfulDataEdge payload, block, timestamp, and
transaction identity. It is installable as a raw, verifiable message feed now.

It is not yet an EBO semantic replacement: packed message decoding into epoch-block attestations
and fixed-block parity fixtures remain the release gate. The next implementation step is a
deterministic decoder for the EventfulDataEdge packed-message format, followed by state-fold and
fixed-block tests. The contract is
`0x633bb9790d7c4c59991cebd377c0ed6501a35ebe`, from block `53,564,458`; its ABI is vendored.
