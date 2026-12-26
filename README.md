# pyphonetics-blood: a port of the Python library pyphonetics in Blood

pyphonetics-blood is an independent port of part of the Python library [pyphonetics](https://github.com/Lilykos/pyphonetics) 0.5.3 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: Soundex, Metaphone and four more codes for words that sound alike. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/text.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`Soundex`, `RefinedSoundex`, `FuzzySoundex`, `Metaphone`, `MatchingRatingApproach` and `Lein`, with `phonetics`, `sounds_like` and `distance`

**Limits:** ASCII words only, because the original turns other letters into ASCII with a separate library.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/pyphonetics-blood.git
cd pyphonetics-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("pyphonetics")
```

## Tests

3 tests in Blood, and 8664 cases with the same result as the original. The port refused 6 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Soundex of 61 names | 0.231 | 0.125 | 1.8 times faster |
| Metaphone of 61 names | 1.44 | 0.181 | 8.0 times faster |
| Fuzzy Soundex of 61 names | 0.933 | 0.133 | 7.0 times faster |
| Soundex distance of 60 pairs | 0.894 | 0.132 | 6.8 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can pyphonetics-blood replace the Python library pyphonetics?

Only for the part it covers: `Soundex`, `RefinedSoundex`, `FuzzySoundex`, `Metaphone`, `MatchingRatingApproach` and `Lein`, with `phonetics`, `sounds_like` and `distance`. ASCII words only, because the original turns other letters into ASCII with a separate library. For input it does not cover it stops with an error. You build it yourself, and importing pyphonetics still loads the original.

### Is pyphonetics-blood faster than pyphonetics?

In the main task (Soundex of 61 names) this project measured 0.231 ms for the original and 0.125 ms for the Blood version, which is 1.8 times faster. No measured task was slower.

### Does pyphonetics-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
