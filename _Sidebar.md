[Home](https://github.com/SEED-platform/seed/wiki/Home)<br>
Information for Contributors
- [Overview](https://github.com/SEED-platform/seed/wiki/Overview)
- [Coding standards](https://github.com/SEED-platform/seed/wiki/Coding-Standards)
- Documentation guide
- [API Documentation](https://github.com/SEED-platform/seed/wiki/API-Documentation)
- [Development Coordination Process](https://github.com/SEED-platform/seed/wiki/Development-Coordination-Process)
- [Database Schema](https://github.com/SEED-platform/seed/wiki/Database-Schema)  

- [Installation](https://github.com/SEED-platform/seed/wiki/Installation)
- [Installation on OSX](https://github.com/SEED-platform/seed/wiki/Development-version-of-SEED-on-a-Mac-OSX)

- [Mapping](SEED-Mapping)
- [Matching](SEED-Matching)

[Code Review](https://github.com/SEED-platform/seed/wiki/Code-Review)

[Development roadmap](https://github.com/SEED-platform/seed/wiki/Development-Roadmap)

Address Normalization
4/15/2015

We have deleted the fuzzy matching that happened after the ID matching. We have implemented an address normalization algorithm. After normalizing the address for the building record and the imported data, the program does an exact match on address.

We are using the following Python library for the address normalization:
https://pypi.python.org/pypi/street-address/0.2.1