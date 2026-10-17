DNS checker
whoisdomain

Create a domain in godaddy or hostinger and create hosted zone in azure,map ns servers into godaddy domain

**TTL:**
if i have 100 servers,if one server goes and gets data, it will based on set TTL so that other servers can leverage and fetch.

Yes, TTL (Time To Live) is only a cache setting. It does not fetch or share anything by itself. It simply tells the cache how long an entry is valid before it must be thrown away and refreshed.

So the sharing you described depends on two things:

Where the cache sits: if all 100 servers read from the same cache (Redis, Memcached, a DNS resolver, a CDN), one fetch serves everyone. If each server has its own local cache, each one fetches separately.
What the TTL is set to: this decides how long the data is reused before the next fetch.

Short TTL means fresher data but more load on the source. Long TTL means less load but a higher chance of stale data.

The same idea applies wherever you see TTL: DNS records, CDN caching, HTTP cache headers, Redis keys, and so on.