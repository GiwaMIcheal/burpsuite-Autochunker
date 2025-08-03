 🚀 Autochunker: Your HTTP Chunking Sidekick 🥷✨



<img width="1536" height="1024" alt="ChatGPT Image Aug 4, 2025, 01_24_49 AM" src="https://github.com/user-attachments/assets/be278e34-e12c-4798-87ea-c7d6f9011604" />


 What Is Autochunker?

Autochunker stealthily converts ordinary HTTP requests into chunked streams—perfect for slipping past rigid security controls and probing server behavior in new ways.



 How It Works

1. **Silent Interception**
   Autochunker sits in Burp Suite’s proxy, capturing requests without interrupting your workflow.
2. **Configurable Chunking**
   Split request bodies into byte-sized fragments—from as small as 1 B up to 1024 B—based on your chosen chunk size.
3. **Header Alchemy**
   Swap out `Content-Length` for `Transfer-Encoding: chunked` automatically, so the server reassembles your pieces on the fly.
4. **Seamless Integration**
   Built on the Montoya API, Autochunker embeds directly into Burp’s interface with zero friction.



Key Features 🎮

* **One-Click Enable/Disable**
* **Chunk-Size Slider**: Pick anywhere between 1 B and 1 KB
* **URL Filtering**: Apply regex rules to target only the requests you care about
* **Real-Time Dashboard**: Live chunk counts and success/failure stats
* **Detailed Logs**: Timestamped actions for full visibility



Why Use Autochunker?

1. WAF Evasion 🛡️

Break your payload into innocuous fragments. Many firewalls block large, contiguous attacks—but micro-chunks often pass unnoticed.

2. API Robustness Testing 🧪

Discover how APIs react to non-standard chunked inputs. Do they merge correctly? Validate sizes? Now you’ll know.

3. Security Research 🕵️

Explore HTTP’s edge cases: improper reassembly, boundary-checking flaws, and more. Autochunker turns every request into a lab experiment.

---

Performance & Stability ⚡

* **Multi-threaded**: Chunk and forward hundreds of requests per second
* **Memory-Smart**: Efficient buffer handling for large payloads
* **Thread-Safe**: Reliable under heavy loads

---

Sleek, Intuitive UI 🎨

* **Color-Coded Status**: Ready/Standby indicators
* **Live Counters**: Watch your chunk tally climb
* **Clean Controls**: No steep learning curve—chunking made simple

---

The Chunking Mindset

In security testing, finesse often outperforms force. While others rely on blunt-force payloads, Autochunker lets you navigate defenses with surgical precision. It’s not just about reshaping requests—it’s about transforming them into strategic puzzles that catch targets off-guard.

---

Ready to Master Chunked Chaos?

Transform your HTTP traffic into a playground of micro-chunks. Install Autochunker today and bring a new level of subtlety to your security toolkit! 🚀
