## Solving A Problem
Passwords are (still) the first line of defense against unauthorized access to most account. Unfortunately, many people still rely on weak passwords or reuse the same password across multiple platforms, making them susceptible to cyber attacks.

### The Problem:
- _Predictable Passwords_: Simple or commonly used passwords are easily cracked using brute-force attacks or password databases.
- _Weak Randomness Sources_: Many password generators rely solely on local pseudo-random number generators (PRNGs), which may not provide sufficient entropy or could be compromised.
- _Lack of Transparency_: Users often have little insight into how their passwords are generated or whether the methods used are secure.

### A Solution:
- _Combining Randomness Sources_: By integrating both local cryptographic randomness and external true randomness, this project significantly increase the entropy of the generated passwords.
- _Open-Source and Transparent_: Code is fully accessible and commented, allowing users and third parties to review and verify the security measures implemented.
- _Educational Approach_: The aim is not only to provide a tool, but also to educate users on the importance of randomness in cryptography and password security.

## Understanding Randomness

Randomness plays a crucial role in computer cryptography, particularly in the generation of secure keys and passwords. High-quality randomness ensures that generated passwords are unpredictable and resistant to various attack methods.

### Importance of Randomness:
- _Entropy_: A measure of unpredictability or disorder. Higher entropy means more possible combinations, making it harder for attackers to guess the password.
- _Security_: Randomness prevents patterns or predictability in password generation, which could be exploited by attackers.
- _Cryptographic Strength_: Secure systems rely on strong random numbers for encryption keys, initialization vectors, and nonces.