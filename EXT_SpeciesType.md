Convention for Specifying Particle Species 
==========================================

openPMD extension name: `SpeciesType`

Introduction
------------

This convention is for standardizing the names of particle species, e.g. in
particle physics.

Mesh Based Records
------------------

### Additional Attributes for each `mesh record`

The following additional attribute for `mesh records` is defined in this
extension:

- `speciesType`
  - type: *(string)*
  - description:
      the particle species in this record;
      multiple species can be indicated at the same time as a semicolon-separated list
  - allowed values:
    - a single *particle species*, which is either:
      - a species name defined in *Species Names* below, or
      - `other:` followed by any number of spaces (ascii 0x20) or
        visible ("printing") ascii characters, i.e. ascii 0x21 to 0x7e
    - a *particle species list*, which is multiple species names
      separated by a single semicolon character `;`.
      A trailing semicolon `;` is allowed, but not required.
  - note:
      a file that uses this attribute must list `SpeciesType` in `openPMDextension`
  - note:
      a species name in this attribute **must not** include a charge state;
      the charge state is given per particle
  - note:
      a particle species list containing only a single item **must** be treated as a single species
  - note:
      `other:` can *only* be used for single species, it is forbidden in lists
  - note:
      the list separator is a sole `;`. Neither spaces around it nor empty list items
      (two semicolons following each other `;;`) are allowed.
      However, a single trailing semicolon `;` **must** be ignored.
  - note:
      the following values **should not** be used, even if they are allowed above:
      `other:`, as it does not specify any content,
      and trailing spaces, as they can lead to ambiguous display
  - examples:
    - `electron`: an electron density
    - `electron;proton;#12C`: a plasma's local charge density

Particle Records
----------------

### Additional Attributes for each `particle group`

The following additional attribute for `particle groups` is defined in this
extension:

- `speciesType`
  - type: *(string)*
  - description:
      the particle species in this particle group;
      the allowed values and rules are those of `speciesType` for a `mesh record`
  - examples:
    - `electron`: an electron `particle group`
    - `other:apple`: an apple `particle group`

Species Names
-------------

### Elementary Particles

Namings for fundamental fermions and their anti-matter particles.

Quarks:

- `up`, `anti-up`
- `down`, `anti-down`
- `charm`, `anti-charm`
- `strange`, `anti-strange`
- `top`, `anti-top`
- `bottom`, `anti-bottom`

Leptons:

- `electron`, `positron`
- `electron-neutrino`, `anti-electron-neutrino`
- `muon`, `anti-muon`
- `muon-neutrino`, `anti-muon-neutrino`
- `tau`, `anti-tau`
- `tau-neutrino`, `anti-tau-neutrino`

Gauge & Higgs Bosons:

- `photon`
- `gluon`
- `w-plus-boson`
- `w-minus-boson`
- `z-boson`
- `higgs`

### Hadrons and Jets

We currently do not define spellings of hadrons besides the commonly used ones
below.

- `proton`, `anti-proton`
- `neutron`, `anti-neutron`
- `pion+`, `pion-`, `pion0`
- `deuteron`, `anti-deuteron`
- `triton`, `anti-triton`
- `helion`, `anti-helion`

A `deuteron`, `triton` or `helion` is the nucleus of `#2H`, `#3H` or `#3He`.

Other hadrons are given by their PDG number (see *PDG Numbers* below).

### PDG Numbers

A particle species not named in this document is written as `pdg:` followed by
its number in the [Monte Carlo particle numbering scheme][pdg-numbering] of the
Particle Data Group (PDG). An antiparticle has the negative of its particle's
number. Examples:

- `pdg:321` for a positive kaon, and `pdg:-321` for a negative kaon
- `pdg:3122` for a lambda baryon
- `pdg:3222` for a positive sigma baryon

Geant4, PYTHIA, HepMC and other Monte Carlo codes use the same numbers.

A species that this document names **should** be written by that name, not by
its PDG number: `proton`, not `pdg:2212`.

Unlike `other:`, a `pdg:` species can be used in a species list.

[pdg-numbering]: https://pdg.lbl.gov/2026/reviews/rpp2026-rev-monte-carlo-numbering.pdf

### Atoms & Isotopes

Valid element names are the symbols of the periodic table, defined
by *The International Union of Pure and Applied Chemistry* (IUPAC).
An example would be `Si` for silicon.

The names are case sensitive.

Specifications of isotopes are denoted by a pound symbol `#` followed
by the isotopic number followed by an element, e.g.: `#3He` for
Helium-3.

An anti-atom is written with `anti-` in front of the atom, e.g. `anti-H` for
antihydrogen and `anti-#4He` for anti-helium-4.

### Molecules

A molecule is written as its chemical formula: a sequence of atoms (elements
or isotopes, as above), each followed by the number of that atom in the
molecule. A count of one is left out. A group of atoms can be put in
parentheses `( )` or square brackets `[ ]`, followed by a count for the whole
group. The two mean the same, and groups can be nested.

Examples:

- `H2` for molecular hydrogen
- `H2O` for water
- `#2H2O` for heavy water (two deuterium atoms and one oxygen atom)
- `CH3COOH` for acetic acid
- `Ca(OH)2` for calcium hydroxide
- `K4[Fe(CN)6]` for potassium ferrocyanide

As for atoms, the names are case sensitive: `CO` is carbon monoxide and `Co`
is cobalt. A single atom with no count, such as `He` or `#3He`, is an atom and
not a molecule.

Only the number of each kind of atom matters. An atom that appears more than
once is counted each time, so `CH3COOH` and `C2H4O2` name the same species.
Isomers, which have the same atoms arranged differently, are not distinguished.

### Charge State

The charge of an atom or molecule is written after it as `+` or `-` followed
by the size of the charge in units of the elementary charge. For a charge of
one, the number can be left out, so `Cl-` and `Cl-1` are the same. For a
charge of up to three, the sign can be repeated instead, so `He++` and `He+2`
are the same. Examples:

- `H+` for a hydrogen ion
- `#3He+2` or `#3He++` for a fully ionized helium-3 atom
- `Au+79` for a fully ionized gold atom
- `Cl-` for a chloride ion
- `SO4-2` for a sulfate ion
- `anti-#4He-2` for a fully ionized anti-helium-4 atom

An atom or molecule written without a charge is neutral, except in openPMD
files. There the charge state is given per particle, not by the species, so
the `speciesType` attribute **must not** include a charge.
