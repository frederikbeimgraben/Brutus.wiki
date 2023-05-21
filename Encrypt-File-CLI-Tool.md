Use this tool to encrypt or decrypt a whole file on byte level.
```txt
usage: encrypt_file.py [-h] -i INPUT -o OUTPUT -k KEY [-f {caesar,vigenere}]
                       [-d]

Encrypts a file using the local "encrypt.py" library.

options:
  -h, --help            show this help message and exit
  -i INPUT, --input INPUT
                        The path to the input file.
  -o OUTPUT, --output OUTPUT
                        The path to the output file.
  -k KEY, --key KEY     The key to use for encryption.
  -f {caesar,vigenere}, --function {caesar,vigenere}
                        The encryption function to use.
  -d, --decrypt         Decrypts the input file instead of encrypting it.
```