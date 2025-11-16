# Question

Pastebin web service enable users to store plain text over the network and generate unique URLs to access the uploaded data. It is also used to share data over the network quickly, as users would just need to pass the URL to let other users see it.

## Functional Requirements:

- Users should be able to upload plain text called as "Pastes".
- Upon uploading the paste user should be provided unique url to access it.
- Users should only be able to upload text.
- Url's should be expired after certain period of time, if expiration time not provided by the user.
- The system must return a unique paste ID for each Paste.
- The client visiting the paste ID must be able to view the paste
- The system must support only text-based data for a paste
- The paste ID should be readable
- The paste ID should be collision-free
- The paste ID should be non-predictable
- The client should be able to choose a custom paste ID
- The paste ID should generate an analytics report (not real-time) such as the total number of access to a paste
- The client should be able to define the expiration time of the paste
- The client should be able to delete a paste
- The client must be able to set the visibility of the paste (public, private)
- The client must be able to set an optional password for the paste
- A paste must be filtered by Pastebin to prevent questionable content


## Non-Functional Requirements:

- System should be highly reliable i.e no data loss.
- System should be highly available i.e user should be able to access their paste most of the time.
- Minimum latency to fetch user pastes.

# Questions to ask

- Max size of text.
- Exepcted scale.
- Need authentication?

# Assumptions

- More reads than write, 1:10 write to read ratio.
- Max text size: 10MB
- Default expiration is 1 Month, max 1 year.
- Anonymous paste creation allowed
- 1M texts per day added.

# Capacity Estimation

## Storage 

- 1M * 10KB (avg) = 10 GB per day.
- Over 10 years: 10GB × 365 × 10 = ~36TB
- With replication (3x): ~108TB

## Bandwidth

- Write: 1M pastes/day × 10KB = 10GB/day = ~115KB/s
- Read: 10M reads/day × 10KB = 100GB/day = ~1.15MB/s

## Queries per second

- Write: 1M / (24×3600) = ~12 writes/sec
- Read: 10M / (24×3600) = ~120 reads/sec

# Schema

```

Paste
- id: UUID
- content: TEXT
- expiry: DATETIME (DEFAULT = now + 1M)
- passwordHash: TEXT NULLABLE
- userId: UUID NULLABLE
- created: DATETIME

User
- id: UUID
- name: TEXT
- Email: Text


```

# KGS

## Why KGS?

- No collisions
- Fast (no computation needed)
- Can generate keys offline
- Keys are short and random

KGS maintains two tables:
- unused_keys (millions of pre-generated keys)
- used_keys (keys currently in use)

Process:
1. KGS generates millions of 6-8 character keys offline
2. When app server needs a key, it requests from KGS
3. KGS marks key as used and returns it
4. App server uses this key for the paste

# Partitioning

Since on singel DB server can't handle (network limit, IO limit, CPU limit, memory limit) big data, we need partitioning or sharding.

We can parition data onto servers on ring of consistent hashing.

## How many shards?

Keep each shard under 1-2TB for manageability

Our calculation: 36TB / 2TB = ~18 shards minimum

## Query load per shard

Each shard should handle comfortable QPS
With 120 reads/sec total: 120 / 16 shards = 7.5 QPS/shard (very light)

# Replication

We need replication for availability on data loss

On consistent hashing, if replication factor is `N`, we have to store data in `N` consecutive servers after the primary server on the ring.

- Natural fallback: if primary fails, next server takes over
- Load distribution: each server is primary for ~1/N keys
- Automatic rebalancing: when nodes added/removed, replicas adjust naturally

