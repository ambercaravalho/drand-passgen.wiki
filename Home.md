## Solving a Problem in Password Security
Passwords are still a primary defense against unauthorized access, yet many people use weak passwords or reuse them across platforms, exposing themselves to cyberattacks.

### The Problem:
- _Predictable Passwords_: Weak or reused passwords are easily cracked via brute-force or exposed databases.
- _Weak Randomness Sources_: Many generators rely on [pseudo-random number generators (PRNGs)](https://en.wikipedia.org/wiki/Pseudorandom_number_generator) that can be predictable if compromised.

> Learn more on the [True Randomness vs. Pseudo-Randomness](https://github.com/ambercaravalho/drand-passgen/wiki/True-Randomness-vs.-Pseudo%E2%80%90Randomness) page. ➡️

- _Lack of Transparency_: Users often don’t know how their passwords are generated or if the process is secure.

### A Solution
- _Combining Randomness_: This project strengthens password security by merging local cryptographic randomness with external true randomness from sources like [drand](https://drand.love). This increases entropy, making passwords harder to predict. 

> See how this project [combines randomness](https://github.com/ambercaravalho/drand-passgen/wiki/Combining-Randomness) for enhanced security. ➡️

- _Open-Source & Transparent_: The project's code is fully open-source, giving users confidence in the security methods we use.
- _Educational_: This tool doesn’t just create passwords — it teaches the importance of randomness in security. 

> For a deep dive, visit the [Introducing drand](https://github.com/ambercaravalho/drand-passgen/wiki/Introducing-drand) page. ➡️

## Why Randomness Matters
- **Higher Entropy**: More entropy means stronger, less predictable passwords.
- **Increased Security**: Strong randomness prevents patterns that attackers can exploit.
- **Cryptographic Strength**: Secure systems depend on random numbers for encryption and authentication.

> For more about randomness in cryptography, check out the [True Randomness vs. Pseudo-Randomness](https://github.com/ambercaravalho/drand-passgen/wiki/True-Randomness-vs.-Pseudo%E2%80%90Randomness) page. ➡️