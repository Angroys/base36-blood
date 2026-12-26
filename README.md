# base36-blood: a port of the Python library base36 in Blood

base36-blood is an independent port of part of the Python library [base36](https://github.com/tonyseek/python-base36) 0.1.1 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: whole numbers as short text with the digits 0-9 and a-z. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/encoding.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`dumps` and `loads`, with numbers of any size, signs, spaces and underscores

**Limits:** `loads` takes ASCII only, so it refuses digits from other scripts, which Python's `int` accepts. The original's `loads` is Python's built-in `int(text, 36)`, which is C.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/base36-blood.git
cd base36-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("base36")
```

## Tests

4 tests in Blood, and 514 cases with the same result as the original. The port refused 2 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Write 500 numbers of 63 bits | 0.933 | 0.923 | about the same |
| Read 500 numbers of 63 bits | 0.0761 | 0.465 | 6.1 times slower |
| Write 500 numbers of 128 bits | 1.94 | 1.06 | 1.8 times faster |
| Write a number of 8192 bits | 1.08 | 0.0955 | 11 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can base36-blood replace the Python library base36?

Only for the part it covers: `dumps` and `loads`, with numbers of any size, signs, spaces and underscores. `loads` takes ASCII only, so it refuses digits from other scripts, which Python's `int` accepts. The original's `loads` is Python's built-in `int(text, 36)`, which is C. For input it does not cover it stops with an error. You build it yourself, and importing base36 still loads the original.

### Is base36-blood faster than base36?

In the main task (Write 500 numbers of 63 bits) this project measured 0.933 ms for the original and 0.923 ms for the Blood version, which is about the same. 1 of the 4 measured tasks was slower.

### Does base36-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
