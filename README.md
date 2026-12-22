

# DES Encryption Algorithm

A Python laboratory project implementing the DES (Data Encryption Standard) symmetric block cipher for educational purposes.

The program provides encryption and decryption modes and supports reading input data from the console or a file.

## Technologies

- Python 3
- Standard Python library (`typing`)

## Features

- DES-related block processing with a 64-bit block size.
- Encryption and decryption modes (`enc` / `dec`).
- Bit-level operations and permutation tables.
- Feistel round function with expansion, XOR operations, and S-box substitutions.
- Processing data in 8-byte blocks.
- Padding data to match the block size.
- Console and file input.
- Saving encrypted data to `cipher_des.bin`.
- Saving decrypted data to `plain_des.txt`.
- Hexadecimal representation of encrypted data.

## Main Components

| Function | Description |
|---|---|
| `permute()` | Rearranges bits according to a permutation table. |
| `xor()` | Performs bitwise XOR on two bit sequences. |
| `to_bits()` / `from_bits()` | Convert between bytes and bit sequences. |
| `feistel()` | Implements the Feistel round function using expansion, XOR, S-boxes, and permutation. |
| `des_block()` | Processes one 64-bit data block through 16 rounds. |
| `des_encrypt()` | Encrypts data block by block, adding padding when necessary. |
| `des_decrypt()` | Decrypts data and removes padding. |

## Running the Project

1. Make sure Python 3 is installed.
2. Clone the repository:

   ```bash
   git clone https://github.com/ttsnnn/des-encryption-algorithm.git
   ```

3. Navigate to the project directory:

   ```bash
   cd des-encryption-algorithm
   ```

4. Run the program:

   ```bash
   python des_cipher.py
   ```

5. Select the operation mode:
   - `enc` — encryption.
   - `dec` — decryption.

6. Enter an 8-character key and choose the input source:
   - `console` — enter data manually.
   - `file` — read data from a file.

Encrypted data is saved as `cipher_des.bin`, while decrypted data is saved as `plain_des.txt`.

## Academic Context

Developed as part of a university laboratory assignment to practice implementing symmetric block encryption, bitwise operations, permutation tables, and Feistel networks.

**Note:** This project is intended for educational purposes. DES is considered cryptographically insecure and should not be used to protect sensitive information.

