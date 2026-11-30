# Ada-RC4

RC4 in Ada

## Project Overview
An Ada implementation of the RC4 stream cipher, with the package in `SPARK_Mode`. RC4 is considered broken for real-world use; this repository is for learning.

## Features
- **Key-scheduling algorithm (KSA):** `Initialize` sets up the state from a key of 1 to 256 bytes.
- **RC4-drop:** `Initialize_Drop` discards the first `Drop_Count` keystream bytes after key setup.
- **Keystream (PRGA):** `Next_Byte` returns the next pseudo-random byte. It and `Process` advance the cipher state, so both carry the SPARK `Side_Effects` aspect.
- **Encryption and decryption:** `Process` returns a new array of the same length (the contract states this), and `Process_In_Place` works in place. Encryption and decryption are the same XOR operation.
- `Invalid_Key_Length` is raised for an invalid key length.

## Building
```bash
make
```
**Prerequisites:** GNAT toolchain and standard Unix Make.

## Usage
The API is exercised in `tests.adb`.

```bash
make test
```
**Expected Output:**

```text
Running tests...
--- RC4 Validation Suite ---
TEST 1 — Standard Vector 1 (Key / Plaintext)
...
===  39 passed,  0 failed ===
```

## Testing
13 test groups cover three standard key/plaintext vectors, in-place processing, 1-byte and 256-byte keys, empty input, invalid key lengths, RC4-drop (768 and 0 bytes dropped), streams longer than 256 bytes, chunked processing, and byte-by-byte use of `Next_Byte`.

## License
MIT. See `LICENSE`.
