## Combining Local and External Randomness
To maximize security, this password generator combines randomness from the user's local machine with external randomness from [drand](https://drand.love).

### Local Randomness
The **Web Crypto API** ([W3C Web Cryptography API](https://www.w3.org/TR/WebCryptoAPI/)) is used to generate cryptographically secure pseudo-random numbers. This API is widely trusted and used in web browsers for secure applications, but is not _**truly**_ random.

```javascript
// Example of generating local randomness
const array = new Uint32Array(10);
window.crypto.getRandomValues(array);
```

### External Randomness
True randomness is pulled from Cloudflare's drand API, represented as a hexadecimal string of random bytes.

### Combining Process
The XOR (exclusive OR) operation is used to merge local and external randomness byte by byte. This creates a final output that is more secure and less predictable than using either source alone.

```javascript
// Example XOR operation combining local and Drand randomness
function xorRandomness(local, external) {
  let combined = [];
  for (let i = 0; i < local.length; i++) {
    combined.push(local[i] ^ external[i]);
  }
  return combined;
}
```

### Advantages of Combining Randomness
- **Increased Entropy**: The combined randomness provides more unpredictability than either source alone, making it ideal for secure password generation.
- **Fault Tolerance**: If one source is compromised, the other source maintains the overall security of the output.
- **Layered Security**: An attacker would need to compromise both the local system and Drand to predict the final output.

---

## Further Reading and References
- Learn more about [True Randomness](https://en.wikipedia.org/wiki/Randomness) on Wikipedia.
- Explore the [W3C Web Cryptography API](https://www.w3.org/TR/WebCryptoAPI/) for cryptographically secure randomness in browsers.
- Understand how the [Drand Distributed Randomness Beacon](https://drand.love) works and its security benefits.