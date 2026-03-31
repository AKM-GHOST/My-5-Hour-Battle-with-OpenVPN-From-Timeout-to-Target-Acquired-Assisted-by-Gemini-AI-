---
### Phase 2: Differential Audit Protocol (AI-Injected Code)
**[Differential Inspection: The "Delta-Only" Security Gate]**

Yesterday, during the 5-hour struggle to establish the VPN, I didn't blindly apply the configurations suggested by Gemini. Instead, I established a "Delta Audit" to mitigate the risks of AI-generated poisoning.

1. **Isolation of Risk:** - Baseline: Original `.ovpn` from TryHackMe (Trusted).
   - AI Delta: Specific lines for DCO/Routing errors (Untrusted).
2. **The "Point-Blank" Review:** I focused exclusively on the injected rows to detect "Routing Poisoning" or malicious redirects.
3. **Execution with Resolve:** After scanning the "Delta" and confirming the absence of "the scent of a killer," I made the high-stakes decision to execute.

**Key Insight:** In real-world security, the ability to see **where the change occurred** is more vital than scanning everything.
