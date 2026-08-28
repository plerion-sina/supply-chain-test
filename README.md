# supply-chain-test

A test repository for the Plerion supply chain check.

The dependencies are invented names that exist in no registry. They are never
installed: the scanner reads the lock file to build an SBOM, so a declared
package appears in inventory without anything being fetched or run. Using
invented names keeps test campaigns from ever asserting that a real package
was compromised.

Re-run against a campaign that names two packages: one this branch adds, and
one the default branch already had, with every service on the branch under
test.
