The Process (Brute-force Debugging):

I didn't know why it was failing, so I just kept copying and pasting every single raw log and error message into Gemini AI.

Even when the AI gave me "hallucinations" or outdated info, I executed the commands anyway. I treated the AI as my external brain—a "co-pilot" for a suicide mission into the Windows OS kernel.

We identified that Windows 11's DCO (Data Channel Offload) and the local routing table were the enemies.

The Solution (The "Hack"):
After dozens of failures, I manually injected these lines into my .ovpn file and the Windows CMD:

disable-dco (Killing the conflicting driver)

mssfix 1300 (Shrinking the packets so they don't get stuck)

route add 10.0.0.0 mask 255.0.0.0 192.168.128.1 (Manually forcing the OS to find the target)

Result:
Success. I finally reached the machine 10.10.x.x.

Reflection:
I still don't fully understand the underlying networking theory, but I learned something more important: How to use AI as a weapon to solve problems that are way above my current pay grade. 1KB of error in the log is a 1KB hole in my defense. I'm here to find those holes.
