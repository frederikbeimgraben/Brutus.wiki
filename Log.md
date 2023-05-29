This is a log where I keep all steps of this Project.

# 1 - Basic Algorithms:
## Caesar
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

A single character is handled by `shift_symbol(symbol: S, shift: int, table: A) -> S` for the Caesar code.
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

## Vigenère
> [7b25d5](https://github.com/frederikbeimgraben/Brutus/commit/7b25d54b03672e9efa2f187a60634896db86a08d) -> [b0563b](https://github.com/frederikbeimgraben/Brutus/commit/b0563b9fc5bc05fa263e569cface33148a71ec87)
The Vigenère cipher also uses the `shift_symbol` function. It uses the `hash_sequence` function to look up the shift for a character.

```python
def vigenere_shift_sequence(
        text: T,
        key: KS,
        reverse: bool=False,
        table: Optional[A]=None,
        assert_len=False) -> Generator[S, None, None]:
    ...
    
    if table is None:
        raise ValueError("The alphabet must be specified.")

    
    return (
        shift_symbol(
            symbol,
            (                                                         # Get Key
                (
                    hash_sequence(skey, table)
                    if not isinstance(skey := key[i % len(key)], int) # I am using the `walrus` notation to use the key in two loacations
                    else skey
                )
                * (-1 if reverse else 1)                              # Invert if reversed
            ),
            table
        ) for i, symbol in enumerate(text)
    )
```

These function were also wrapped as with the Caesar code.

# 2 - File Operations
As mentioned before the functions were built so that they support any stream of data. This was used to allow for encryption of any (ASCII or binary) file.
I built a command line tool to use it: ([`encrypt_file.py` - Wiki](https://github.com/frederikbeimgraben/Brutus/wiki/Encrypt-File-CLI-Tool))

# 3 - Basic Code Breaking
I first implemented the Caesar code breaking as it is fairly trivial. I first search for the most probable space character in the encrypted alphabet by using typical letter frequencies as well as word lengths. I then sort by standard deviation `∑[Δ²]` and return the shifts ordered by probability:

```python
    # Get the shifts (distance from space in alphabet)
    shifts = (
        (alphabet.index(char) - alphabet.index(' ')) % len(alphabet)
        for char, _ in sorted(
            (
                (
                    char, 
                    sum(
                        (len(word) - freqs['word_len']) ** 2
                        for word in text.split(char)
                    )
                ) for char in alphabet
            ),
            key=operator.itemgetter(1)
        )
    )
```

There is another method for alphabets where the space is ignored only using letter frequencies and a word lookup table.

# 4 - GUI

## First Iteration
I soon decided I wanted a graphical user interface so that this project could become actually useful.
My plans include adding more useful algorithms like AES or maybe even RSA signing.

The GUI was created in GTK3+ using [Glade](https://github.com/GNOME/glade). The UI-File is located in [`ui/main.ui`](https://github.com/frederikbeimgraben/Brutus/ui/main.ui).

The first iteration had a shared input entry, an alphabet selector and supported both Vigenére code and Caesar:
On the right messages can be written and the left shows the corresponding bytes.
![First UI](https://github.com/frederikbeimgraben/Brutus/blob/fe8441364f462d440d8e3071e073aefeed4b889a/img/UI_1.png)

## Redesign => Enigma

# 5 - Enigma
The enigma cipher follows the same design principle as the other two algorithms and can handle any iterable supported by the chosen rotor.
It was first implemented without a plug-board since I haven´t yet found a good way to add it to the GUI.

Planned features include:
- Reflector Rotor
- Turnover Stepping / Irregular Stepping
- Support for the `with`-Syntax

The Rotors are represented by the class `EnigmaRotor(Iterable[S])`:

```python
class EnigmaRotor(Iterable[S]):
    alphabet: A
    position: int
    init_mapping: List[S]
```

It has three dynamic properties:

- `mapping_list -> List[S]`
  - Return the initial mapping shifted by `self.position`
- `mapping -> Dict[S, S]`
  - Create a dictionary with every letter in the alphabet pointing to it´s encrypted counterpart.
- `reverse_mapping -> Dict[S, S]`
  - Inversed Mapping [FIXME: reverse -> inverse]

Currently the encryption is implemented like this:
```python
    ...
    return (
        rotor_c(
            rotor_b(
                rotor_a(
                    symbol
                )
            )
        )
        for symbol, *_ in zip(
            text, 
            rotor_a, 
            rotor_b, 
            rotor_c
        )
    )
```
The rotor implements the `__iter__` method so that with each iteration step it turns by one character and the `__call__` method returns the encryption of a symbol in the current state. This allows for the simple code above.

In later versions the rotor is wrapped even further:
```python
    ...
    with EnigmaContext(text, rotors, offsets) as ctx:
        return (
            enigma_apply_recursive(
                symbol,
                rotors, 
                inverted=inverted
            )
            for symbol, rotors in ctx
        )
```
