# prime-keys
Utilises two large prime numbers to create a large number encoded in base64 with control over the seed needed to generate a random key.

This is a factoring toy, not a proven encryption scheme: pub.key is just base64(str(key1 * key2)), and recovering key2 is a single exact division once you already hold key1. It demonstrates that multiplying two large primes together is one-way in practice (factoring the product back out is hard) but it is not RSA and should not be used to protect anything that actually matters.

# Commands
* python3 prime_gen.py [seed] [-gen | -newkey | -privatekey] [--bits N]
* '-gen': seeds the generator from the seed and prints a banner only. It does not print or write a key, so use -newkey or -privatekey when you actually want one.
* '-newkey': generates a prime and writes it to prime.key.
* '-privatekey': generates a prime and writes it to private.key.
* '--bits N': bit size of the prime being generated. Must be at least 16. Defaults to 2048 for prime.key and 3072 for private.key.
* Having no seed value defaults to the contents of the 'seed.txt' file, or system randomness if that is missing too.
* Having no options multiplies private.key by prime.key and writes the product to pub.key. A missing private.key is an error (exit code 1), so run -privatekey before the default mode on a fresh checkout. A missing prime.key is generated first, at --bits or the 2048-bit default.
* An existing prime.key is reused and never overwritten by the default mode, so pub.key can be re-derived against a new private.key without burning another prime. Use -newkey to replace it.
* Only one of -gen/-newkey/-privatekey can be used at a time.
* The seed is hashed with sha512 before it seeds the random generator, so the same seed always reproduces the same key.

# Files
* prime.key: one prime, as a decimal string. This is key2, the factor recovery tries to find.
* private.key: one prime, as a decimal string. This is key1, the factor you are assumed to already hold.
* pub.key: base64 of str(key1 * key2).
* seed.txt: default seed text, used when no seed is passed on the command line.

# Recovering the key
* python3 prime.py reads pub.key and private.key from the current directory and prints 'key: <prime>'.
* If private.key does not evenly divide the product, it prints an error instead of a wrong key. It exits 0 in that case and also exits 0 on missing, malformed or zero key files, so check the output for the 'key: ' prefix rather than the exit code.

# Testing
```
python3 -m unittest discover tests
```
