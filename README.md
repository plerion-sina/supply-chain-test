# supply-chain-test

A test repository for the Plerion supply chain check.

The dependencies are invented names that exist in no registry. They are never
installed: the scanner reads the lock file to build an SBOM, so a declared
package appears in inventory without anything being fetched or run. Using
invented names keeps test campaigns from ever asserting that a real package
was compromised.

Final run: a campaign naming one package the default branch already has and
one this change adds, with the review follow-ups in.
