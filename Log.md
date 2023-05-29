This is a log where I keep all steps of this Project.

## Phase 1 - Basic Algorithms:
> [d9cfef4](https://github.com/frederikbeimgraben/Brutus/commit/d9cfef4ad737ed058456983c6f0c6609cb327dc4)

At first I developed the encryption Algorithms from scratch. They were added to the file `encrypt.py`. I created abstract types for symbols, keys and alphabets to get consistent typing and keep an overview of what a function supports.

```python
S = str | bytes | int

A = List[S] | str | Tuple[S]

T = Iterable[S]

class KeyStr(List[S], Sized, SupportsIndex, Iterable[S]):
    pass

KS = KeyStr | str

K = int
```

A single character is handled by `shift_symbol(symbol: S, shift: int, table: A) -> S` for the caesar code.
The functions were built to support handling any `Iterable[S]` of data so that either a normal string, (with `S = T = str`) a byte stream (with `S = T = bytes`) or a `List` or a `Generator` of symbols could be handled.
This way the functions would even be viable for asynchronous operation.

```python
def caesar_shift_sequence(text: T, offset: int, table: A) -> Generator[S, None, None]:
    ...

    return (
        shift_symbol(symbol, offset, table)
        for symbol in text
    )
```

For easier usage the function was wrapped with an encryption and decryption function:

```python
def caesar_encrypt_sequence(text: T, key: int, table: A) -> Generator[S, None, None]:
    ...

    return caesar_shift_sequence(text, key, table)

def caesar_decrypt_sequence(text: T, key: int, table: A) -> Generator[S, None, None]:
    ...

    return caesar_shift_sequence(text, -key, table)
```

Also another wrapper for strings was implemented that reassembles the string:

```python
def caesar_encrypt_str(text: str, key: int, table: A) -> str:
    ...

    return "".join(
        str(symbol) for symbol in
        caesar_encrypt_sequence(text, key, table)
    )
```

I also added a file I created as a seperate project for later usage ([`parallel_stream.py`](https://github.com/frederikbeimgraben/PythonStuff/blob/main/parallelize_func_for_stream.py))