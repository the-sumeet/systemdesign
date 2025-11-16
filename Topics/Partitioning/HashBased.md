```python
class ShardRouter:
    def __init__(self, num_shards):
        self.num_shards = num_shards
        self.shard_connections = [
            connect_to_db(f"shard-{i}") 
            for i in range(num_shards)
        ]
    
    def get_shard(self, paste_key):
        # Use consistent hash function
        hash_value = hashlib.md5(paste_key.encode()).hexdigest()
        shard_id = int(hash_value, 16) % self.num_shards
        return self.shard_connections[shard_id]
    
    def save_paste(self, paste_key, data):
        shard = self.get_shard(paste_key)
        shard.execute(
            "INSERT INTO pastes VALUES (%s, %s, %s)",
            (paste_key, data['content_url'], data['expiration_time'])
        )
    
    def get_paste(self, paste_key):
        shard = self.get_shard(paste_key)
        return shard.query(
            "SELECT * FROM pastes WHERE paste_key = %s",
            (paste_key,)
        )
```

---

# Handling Partitioning Challenges

## Challenge 1: Adding New Shards (Rebalancing)

**Problem:** If we start with 4 shards and add a 5th:
- `hash(key) % 4` vs `hash(key) % 5` gives different results
- Most keys would need to move!

**Solution Options:**

**Option A: Directory-Based Partitioning**
```
Maintain a lookup table:
Key Range      → Shard
[a-d]          → Shard 0
[e-h]          → Shard 1
[i-l]          → Shard 2
...

When adding shard, update directory, migrate specific ranges
```

**Option B: Consistent Hashing**
- Only ~1/N keys need to move (where N = number of servers)

**Option C: Virtual Shards**
```
Create many virtual shards (e.g., 256) from the start
Map multiple virtual shards to each physical shard

Physical:   [Shard 0]  [Shard 1]  [Shard 2]  [Shard 3]
Virtual:    [0-63]     [64-127]   [128-191]  [192-255]

When adding Shard 4, reassign some virtual shards:
[Shard 0]: 0-50
[Shard 1]: 51-101
[Shard 2]: 102-152
[Shard 3]: 153-203
[Shard 4]: 204-255
```

**Recommended:** Start with more shards than needed (over-provision) or use virtual shards.

---

### Challenge 2: Hot Shards

**Problem:** Even with hash partitioning, some data might be used more, like viral tweets.

- One shard gets overwhelmed with reads
- Other shards are idle

**Solutions:**

**1. Caching Layer (Primary defense)**
```
[Cache] ← Popular pastes served from here
   ↓
[Shards] ← Only cache misses hit database
```

**2. Read Replicas per Shard**
```
Shard 0: [Master] ← Writes
          ↓
      [Replica 1] [Replica 2] ← Reads distributed