# supply-chain-test

A test repository for the Plerion supply chain check.

The dependencies are invented names that exist in no registry. They are never
installed: the scanner reads the lock file to build an SBOM, so a declared
package appears in inventory without anything being fetched or run. Using
invented names keeps test campaigns from ever asserting that a real package
was compromised.

Run against a campaign naming two packages, one already on the default branch
and one this change adds, with blocking on.
