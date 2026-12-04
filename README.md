# pytz

Brings the IANA tz database into Python. This library allows accurate and
cross platform timezone calculations.

pytz contains generated code, and this branch generates it. The actual
pytz code and documentation can be found in the src/ directory.

> [!WARNING]
> Deprecated. This library fails for dates starting 2038. Use modern Python and the Python standard library.
> Updates continue to be made for legacy systems.

## Usage Information / Documentation

See [the pytz README](src/README.rst).

## Release process ##

    1) Untar upstream tarballs into elsie/src
    2) Update VERSION & OLSON_VERSION in src/pytz/__init__.py, and EXPECTED_VERSION in
       src/pytz/tests/test_tzinfo.py
    3) make test
    4) make dist

