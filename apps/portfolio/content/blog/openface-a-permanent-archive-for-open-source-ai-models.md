---
title: "OpenFace – A Permanent Archive for Open-Source AI Models"
description: "OpenFace just launched as a community‑run “permanent archive” for open‑source AI models and datasets. By exposing Hugging Face repositories through BitTorr"
pubDate: 2026-12-11
category: "AI & LLMs"
readTime: 11
cover: "/blog-covers/openface-a-permanent-archive-for-open-source-ai-models.png"
blocks: {"tldr":["OpenFace provides a permanent, community‑run archive for open‑source AI models via BitTorrent v2, HTTP WebSeeds and HF_ENDPOINT mirrors.","Volunteer nodes auto‑seed the most endangered Tier‑0 archives within a user‑defined storage budget, ensuring fast downloads even with few pe","Integrity is guaranteed by SHA‑256 Merkle trees on 16 KiB pieces and Ed25519 signatures on the torrent manifest.","Endangered models (health score < 3) are automatically replicated up to each node’s pledged storage, preserving research assets."],"stats":[{"value":"20TB","label":"Maximum Tier‑0 storage pledge (Full Ark)"},{"value":"3","label":"Health score threshold for endangered archives"},{"value":"16KiB","label":"Block size used for SHA‑256 Merkle trees"}],"chart":null,"flow":{"kind":"steps","title":"How OpenFace archive operates","steps":[{"label":"Catalog creation","text":"Models/datasets are turned into BitTorrent v2 .torrent files with SHA‑256 Merkle trees and Ed25519 s"},{"label":"Node pledges storage","text":"Operators choose a storage budget (e.g., 50 GB‑20 TB) and run the Docker image or native binary seed"},{"label":"Auto‑healing seeding","text":"The seeder automatically adopts the most endangered Tier‑0 archives that fit the budget and seeds th"},{"label":"Download & verification","text":"Clients fetch pieces via P2P or HTTP WebSeeds, verifying each 16 KiB block against the Merkle root a"}]}}
slides: ["/blog-covers/openface-a-permanent-archive-for-open-source-ai-models-slide-1.png","/blog-covers/openface-a-permanent-archive-for-open-source-ai-models-slide-2.png"]
---

OpenFace just launched as a community‑run “permanent archive” for open‑source AI models and datasets. By exposing Hugging Face repositories through BitTorrent v2, HTTP WebSeeds and drop‑in HF_ENDPOINT mirrors, it lets anyone seed verified archives without relying on a central storage hub. The service is MIT‑licensed, non‑commercial, and designed to auto‑heal: volunteer nodes automatically replicate the most endangered Tier‑0 releases up to a user‑defined storage budget, keeping downloads fast even when peer count is low.

In this post we’ll walk through how OpenFace’s catalog and seeding workflow operate, show you how to spin up a Docker‑based seeder (or a native binary) that mirrors the archive using your spare disk, and explain the integrity guarantees built on SHA‑256 Merkle trees and Ed25519 signatures. We’ll also cover how to submit a Hugging Face model for permanent archival and what the tier system means for long‑term availability.

## what happened

OpenFace went live with a permanent archive that stores open‑source AI models and datasets outside any single data centre. The catalogue can be accessed through three parallel delivery methods: BitTorrent v2 for peer‑to‑peer swarming, HTTP WebSeeds that fall back to full‑speed HTTP when peers are scarce, and drop‑in mirrors that expose the same torrents via a Hugging Face endpoint. By exposing the same content through these channels, OpenFace aims to keep downloads fast even if the P2P swarm is thin, while still giving developers the convenience of a familiar HTTP URL.

The service is released under an MIT licence and is explicitly non‑commercial. It does not keep any central copy of the files; instead, the archive lives in the collective storage of volunteer nodes. Anyone can spin up a mirror node—either with the provided Docker image, a native binary, or an existing torrent client—and pledge a portion of spare disk space. Those nodes automatically seed the most “endangered” archives, contributing both storage and bandwidth without requiring the operator to host the original weights.

Integrity is a core part of the design. Every entry in the OpenFace catalogue is accompanied by a real .torrent file whose pieces are organised into SHA‑256 Merkle trees, allowing clients to verify each 16 KiB block as it arrives. In addition, the manifest is signed with an Ed25519 witness signature, providing a cryptographic proof that the torrent was generated from the exact commit hash of the source repository. The combination of Merkle‑tree verification and Ed25519 signatures lets users confirm that the data they receive matches the verified upstream model or dataset.

Finally, the catalogue only lists “verified” archives—those that have passed the SHA‑256 and signature checks. The UI groups them into tiers (Tier‑0, Tier‑1, Tier‑2) based on health and availability, and it shows live seeder counts so contributors can see which archives need more replication. By making the archive immutable, verifiable, and fully distributed, OpenFace provides a resilient fallback for the open‑source AI ecosystem.

## why it matters

OpenFace’s decentralized design tackles a risk that many of us have already run into: a model that lives on a single repository can vanish the moment the host shuts down, the project is abandoned, or a legal takedown occurs. By spreading each archive across a swarm of volunteer nodes, the data no longer depends on any one server. Even if the original Hugging Face page disappears, the torrent’s pieces remain verifiable through SHA‑256 Merkle trees and Ed25519 signatures, so the model can be reconstructed from the peers that continue seeding it. This redundancy turns the archive into a true “permanent” store rather than a convenience that might disappear tomorrow.

Performance‑wise, the peer‑to‑peer layer is not a compromise. OpenFace couples BitTorrent v2 with HTTP WebSeeds that act as a day‑1 fallback, guaranteeing full‑link speed when no peers are available. As soon as the first seed appears, the swarm scales automatically: popular releases fan out across many nodes, and the multi‑source swarming algorithm lets each client pull different pieces simultaneously. The result is download speeds comparable to a direct HTTP mirror, but without ever over‑loading a single origin server. This is especially valuable for large models that can be tens or hundreds of gigabytes, where a single bottleneck would otherwise make distribution painfully slow.

Perhaps the most compelling benefit is the preservation of “endangered” models—those flagged with a health score below 3. OpenFace’s volunteer seeding automatically replicates these at‑risk archives up to each operator’s pledged storage budget. By giving a dedicated seed to the most fragile artifacts, the system reduces the chance that a valuable research result is lost forever because its maintainer stopped supporting it or the original dataset was removed. In practice, this means that experimental checkpoints, niche datasets, or early‑stage community contributions remain accessible for future reproducibility studies, even when the broader ecosystem moves on.

Together, these properties give us a resilient, high‑throughput, and community‑driven safety net for open‑source AI assets. The archive doesn’t just store models—it safeguards the continuity of research, enabling us to build on past work without fearing sudden disappearance or crippling download bottlenecks.

## how it works (background)

Each model or dataset that lands in OpenFace is first turned into a BitTorrent v2 `.torrent` file whose pieces are aligned according to BEP‑52. Piece‑alignment means the torrent’s 16 KiB blocks map cleanly to individual files or logical shards inside a repository, so a client can request just the config file, a specific checkpoint shard, or a subset of a dataset without pulling the rest of the archive. This selective pulling keeps bandwidth low and lets downstream tools fetch only what they need.

Integrity is enforced at the block level. Every 16 KiB piece is hashed with SHA‑256 and assembled into a Merkle tree that is baked into the torrent metadata. When a file is streamed, the client verifies each block against the Merkle root. The hash tree itself is signed by an Ed25519 witness that runs a “stream‑hash” worker: the worker reads the raw bytes directly into RAM, computes the SHA‑256 blocks, builds the Merkle tree and produces an Ed25519 signature, all without ever writing the model to persistent storage. The signature is then attached to the torrent manifest, giving a cryptographic proof that the data matches the upstream commit.

Volunteer nodes keep the archive alive with an auto‑healing seeder. Whether run as the official Docker image or a native binary, the seeder monitors the Tier‑0 “Ark” catalog and automatically adopts the most endangered archives that fit inside the operator’s `STORAGE_BUDGET`. It then announces those torrents into the BitTorrent DHT and begins seeding, pulling pieces from peers as needed. Because the seeder continuously reconciles its local copy against the signed Merkle roots, any missing or corrupted block is fetched from the swarm and repaired on the fly, ensuring the archive remains healthy without manual intervention.

## the key details and numbers

OpenFace splits its catalog into three logical tiers. Tier‑0, dubbed the “Noah’s Ark,” holds the most critical and endangered archives that the community agrees must survive indefinitely. Tier‑1 serves the broader ecosystem, offering a larger but still curated set of models and datasets that are useful for everyday development. Tier‑2 is the on‑demand tier, where newer or less‑vital assets are stored and can be pulled when a node’s spare capacity permits.  

When you run a node you choose a storage pledge that caps how much of the archive you will mirror. The planner lists discrete options from 50 GB, 100 GB, 500 GB, 2 TB up to a 20 TB “Full Ark” budget that can hold the entire Tier‑0 catalog. Selecting a custom budget is also possible, but the predefined tiers give a quick way to see how much of the most important content you’ll be able to seed.  

OpenFace is format‑agnostic: it indexes models and datasets in GGUF, Safetensors and Parquet containers. The catalog spans a wide size range, with filters for files under 10 GB, between 10 GB and 250 GB, and those larger than 250 GB. In practice this means a node can seed tiny quantized weights as well as massive multimodal checkpoints that exceed 250 GB, all while the underlying BitTorrent v2 swarm handles piece‑aligned transfers and SHA‑256 verification.  

Because the system does not rely on a central storage pool, each contributor’s pledged disk becomes part of a resilient, distributed mirror. Nodes automatically adopt the most endangered Tier‑0 archives up to their budget, ensuring that the most valuable assets stay available even as the community’s storage capacity fluctuates.

## what it means for developers

Developers can now contribute to OpenFace without having to duplicate the massive model files that already sit in their `~/.cache/huggingface/hub` directory. The seeder reads the existing cache and creates zero‑copy symlinks into its own storage volume, so the disk usage on the contributor’s machine stays exactly the same. Because the files are never copied, the process works even when the cache holds only a partial `from_pretrained()` download; OpenFace will seed whatever pieces are present and fill in the rest from the swarm.

Getting a node up and running is as simple as a single Docker command. Running  

```bash
docker run -d --name openface-seeder \
  -v openface-data:/data \
  -p 6881:6881/tcp -p 6881:6881/udp \
  -e STORAGE_BUDGET=250GB \
  ghcr.io/openface-ai/openface-seeder:latest
```  

installs the auto‑healing seeder, registers the node, and starts mirroring verified archives immediately. The container handles BitTorrent v2 swarming, DHT discovery, and HTTP WebSeeds for you, so you don’t need to install a separate torrent client or write any custom scripts.

By mirroring models through the OpenFace swarm, developers gain faster and more reliable access to weights and datasets. Large files that would normally depend on a single Hugging Face CDN endpoint are now fetched from many peers, which keeps download speeds high even when the origin server is under load. The multi‑source approach also adds redundancy: if one host goes offline, the remaining peers continue to serve the pieces, reducing the chance of a stalled or failed download.

Overall, the zero‑copy seeding workflow and one‑command node setup lower the barrier to participation while improving the robustness of the model‑distribution ecosystem. As more developers add their spare disk and bandwidth, the collective mirror grows, making it easier for everyone to pull the latest open‑source AI assets without hitting bottlenecks.

## limits and caveats

OpenFace’s commitment to openness also means a hard line on licensing: the archive will never accept models that carry a commercial‑type or otherwise restrictive license. Only assets released under MIT or similarly permissive terms are eligible for inclusion, so any proprietary or paid‑for model stays out of the catalog. This protects the “open‑source only” promise but also limits the breadth of what can be preserved, especially for newer research that still carries a non‑commercial clause.

The replication model relies on volunteers who pledge spare disk space through the Storage Pledge Planner. Nodes automatically adopt the most endangered Tier‑0 archives up to the size of the user’s `STORAGE_BUDGET`. If the community’s total pledged capacity falls short of the total size of the endangered set, some archives will remain under‑replicated. In practice, a low aggregate pledge can leave a handful of “endangered” items with fewer than the three seeds the UI marks as the health threshold, increasing the risk of loss until more volunteers expand their caps.

Download speed benefits from the built‑in HTTP WebSeeds, which act as a fallback when peer availability is low. However, the actual throughput still hinges on the health of the BitTorrent swarm: if few peers are seeding a particular torrent, the client will fall back to the origin server and may see slower rates, especially on congested networks. Conversely, a well‑seeded swarm can saturate a user’s link even without heavy reliance on the WebSeed.

Finally, the system’s integrity checks (SHA‑256 Merkle trees and Ed25519 signatures) guarantee that the bits you receive match the pinned commit, but they do not compensate for missing pieces caused by insufficient peers. Users should therefore monitor the “Live Seeders” count for the models they care about and consider contributing additional storage or bandwidth if they notice a model drifting toward the “endangered” health band.

## Key takeaways

- OpenFace provides a permanent, MIT‑licensed archive for open‑source AI models and datasets that relies on BitTorrent v2, HTTP WebSeeds, and optional Hugging Face endpoint mirrors instead of central storage.  
- Volunteer nodes can pledge spare disk space; the system automatically seeds the most “endangered” Tier‑0 archives up to each node’s configured storage budget.  
- All files are verified with SHA‑256 Merkle trees and signed with Ed25519 witness signatures, ensuring integrity without requiring the archive to host the data centrally.  
- Contributors can archive any public Hugging Face repository by running a zero‑disk witness worker that streams‑hashes files in RAM and publishes a canonical .torrent file.  
- OpenFace offers a one‑command Docker seeder (or native binary) that auto‑heals by adopting endangered archives and serving them over BitTorrent v2 + DHT, simplifying deployment for developers.  
- The platform supports zero‑copy seeding of an existing Hugging Face cache, allowing developers to share cached weights without duplicating data on disk.

## Sources

- [OpenFace – A permanent archive for open-source AI models](https://openface.co/)
- [Claude tried to hide its thinking in a made-up language. A linguist decodes it](https://twitter.com/echinaceous/status/2130878499208724658)
- [Understanding and Harnessing Latent Knowledge in Large Foundation Models](https://arxiv.org/abs/2612.17246)
