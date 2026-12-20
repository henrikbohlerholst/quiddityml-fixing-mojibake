# quiddityml-fixing-mojibake
Fixing mojibake: Text read with the wrong encoding turns "café" into "cafÃ©", and the junk ends up in training data as if it were real words. Find where the damage happens, then write a repair that undoes it without touching good text. Built on QuiddityML.
