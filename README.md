# Fixing mojibake

[![Built on QuiddityML](https://img.shields.io/badge/Built%20on-QuiddityML-e8b44a)](https://quiddityml.com)

Text read with the wrong encoding turns "café" into "cafÃ©", and the junk ends up in training data as if it were real words. Find where the damage happens, then write a repair that undoes it without touching good text.

*In progress: the notebook grows one step per commit.*

