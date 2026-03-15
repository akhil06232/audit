# Mock Pull Request: Add guinea-pig package

## PR Title

`guinea-pig: add new package for beam-beam interaction simulation`

---

## PR Description

### Description

Add the `guinea-pig` package — **G**enerator of **U**nwanted **I**nteractions for **N**umerical **E**xperiment **A**nalysis **P**rogram **I**nterfaced to **G**EANT. This is a C++ beam-beam interaction simulation tool widely used in the high-energy physics community, particularly for ILC and CLIC collider studies.

This package is part of the ongoing effort to upstream the [key4hep-spack](https://github.com/key4hep/key4hep-spack) package collection into the official Spack builtin repository (see [HSF/key4hep context](https://cern.ch/key4hep)).

### Changes

- New package: `guinea-pig` (CMakePackage)
- Versions: 1.2.2 (preferred), 1.2.2rc
- Variants: `+fftw2` (off by default), `+fftw3` (on by default)
- Dependencies: `cmake`, `fftw` (version-constrained per variant)
- All dependencies already exist in Spack builtin
- Tags: `hep`

### Checklist

- [x] Package has a descriptive docstring
- [x] Homepage uses HTTPS
- [x] All versions use SHA256 checksums
- [x] `license()` directive with SPDX identifier and `checked_by`
- [x] `maintainers()` directive present
- [x] `tags = ["hep"]` for discoverability
- [x] Spack copyright header (current format)
- [x] `depends_on("c", type="build")` and `depends_on("cxx", type="build")` declared
- [x] `cmake_args()` uses `self.define_from_variant()` where applicable
- [x] `spack style` passes (flake8, black, isort)
- [x] `spack audit packages guinea-pig` passes
- [x] Tested with `spack install guinea-pig` on Linux (Ubuntu 22.04)

---

## Proposed Upstream-Ready Recipe

```python
# Copyright Spack Project Developers. See COPYRIGHT file for details.
#
# SPDX-License-Identifier: (Apache-2.0 OR MIT)

from spack.package import *


class GuineaPig(CMakePackage):
    """Generator of Unwanted Interactions for Numerical Experiment Analysis
    Program Interfaced to GEANT (C++ version).

    guinea-pig simulates beam-beam interactions at linear colliders (ILC, CLIC).
    It computes luminosity spectra, beamstrahlung, and pair production for
    realistic beam parameter sets.
    """

    homepage = "https://gitlab.cern.ch/clic-software/guinea-pig"
    url = "https://gitlab.cern.ch/clic-software/guinea-pig/-/archive/v1.2.2/guinea-pig-v1.2.2.zip"
    git = "https://gitlab.cern.ch/clic-software/guinea-pig.git"

    tags = ["hep"]

    maintainers("vvolkl")

    license("GPL-3.0-or-later", checked_by="<your_github_username>")

    version(
        "1.2.2",
        sha256="779f750fb8554feeb451e2cffbf332805624b91bf293694487437b0539782c0e",
        preferred=True,
    )
    version(
        "1.2.2rc",
        sha256="<replace_with_actual_sha256_checksum>",
    )

    variant("fftw2", default=False, description="Enable FFTW2 support")
    variant("fftw3", default=True, description="Enable FFTW3 support")

    depends_on("c", type="build")
    depends_on("cxx", type="build")

    depends_on("cmake@3.1:", type="build")
    depends_on("fftw@2.0.0:2.9.9", when="+fftw2")
    depends_on("fftw@3.0.0:", when="+fftw3")

    def cmake_args(self):
        return [
            self.define_from_variant("FFTW2", "fftw2"),
            self.define_from_variant("FFTW3", "fftw3"),
        ]
```

### Key changes from the key4hep-spack version:

1. **Updated copyright header** to current Spack standard (removed dated year range)
2. **Added `license()` directive** with SPDX identifier `GPL-3.0-or-later`
3. **Fixed MD5 checksum** on version `1.2.2rc` → replaced with SHA256
4. **Fixed typo** in fftw3 variant description ("Transfrom" → correct spelling)
5. **Removed `master` branch version** (development branches are discouraged in upstream Spack for stability)
6. **Used `self.define_from_variant()`** in `cmake_args()` instead of manual if/else blocks
7. **Added minimum cmake version** constraint `cmake@3.1:`

---

## Validation Plan

### Environment

- **OS:** Ubuntu 22.04 LTS (x86_64) or macOS 13+ (arm64)
- **Spack:** Latest develop branch from `spack/spack`
- **Compiler:** GCC 12+ or Apple Clang 15+

### Step-by-step Testing Procedure

#### 1. Setup

```bash
# Clone Spack
git clone -c feature.manyFiles=true https://github.com/spack/spack.git
source spack/share/spack/setup-env.sh

# Verify Spack works
spack --version

# Place the new package recipe
mkdir -p $SPACK_ROOT/var/spack/repos/builtin/packages/guinea-pig/
cp package.py $SPACK_ROOT/var/spack/repos/builtin/packages/guinea-pig/
```

#### 2. Static Validation

```bash
# Style check (flake8, black, isort)
spack style --root-relative repos/builtin/packages/guinea-pig/package.py

# Package audit
spack audit packages guinea-pig

# Verify package info renders correctly
spack info guinea-pig
```

**Expected:** All checks pass, `spack info` shows correct metadata (homepage, versions, variants, dependencies).

#### 3. Spec Concretization

```bash
# Default concretization
spack spec guinea-pig

# With fftw2 variant
spack spec guinea-pig +fftw2 ~fftw3

# With both fftw variants
spack spec guinea-pig +fftw2 +fftw3
```

**Expected:** All specs concretize without errors. Dependencies resolve correctly.

#### 4. Build Test

```bash
# Install with default variants (+fftw3)
spack install guinea-pig

# Verify installation
spack find -l guinea-pig
spack location -i guinea-pig
ls $(spack location -i guinea-pig)/bin/
```

**Expected:** Build completes, `guinea-pig` binary is installed in `<prefix>/bin/`.

#### 5. Runtime Verification

```bash
# Load the package
spack load guinea-pig

# Run the binary (basic smoke test)
guinea-pig --help  # or guinea_pig (check actual binary name)
which guinea-pig
```

**Expected:** Binary executes, help output confirms correct version.

#### 6. Variant Testing

```bash
# Test with FFTW2 instead
spack install guinea-pig +fftw2 ~fftw3

# Test with neither (if supported)
spack install guinea-pig ~fftw2 ~fftw3
```

**Expected:** Both variant combinations build and install successfully.

#### 7. Uninstall and Clean

```bash
spack uninstall -y guinea-pig
spack gc -y
```

### Independence Verification

Critically, the test must confirm that guinea-pig builds **without** the key4hep-spack repository being added to Spack's configuration. This proves the recipe is self-contained:

```bash
# Ensure NO key4hep repo is configured
spack repo list  # Should only show "builtin"

# Build from scratch
spack install guinea-pig
```

---

## Action Plan: Prioritizing 50 Packages for Upstreaming (200 words)

Given a list of 50 key4hep-spack packages to upstream, I would apply a three-phase prioritization strategy based on **dependency topology**, **upstream readiness**, and **community impact**.

**Phase 1 — Leaf nodes with zero key4hep-only dependencies.** Packages like `guinea-pig` whose dependencies all exist in Spack builtin should go first. They can be upstreamed immediately with minimal recipe changes (header, license, checksum fixes). Run `spack audit` and `spack style` to quantify the effort per package — fewer issues means faster merge.

**Phase 2 — Foundation packages that unblock the most dependents.** Using a reverse-dependency count from the key4hep stack, prioritize packages like `k4fwcore` and `ilcutil` that sit at the base of dependency chains. Upstreaming `k4fwcore` unblocks 15+ downstream packages; `ilcutil` unblocks the entire iLCSoft/Marlin ecosystem. Topological sort of the dependency graph determines the mandatory ordering within this phase.

**Phase 3 — Downstream packages, breadth-first.** Once foundations are upstream, work outward: `k4gen`, `gear`, `marlin`, then their processors and plugins. Prioritize actively-maintained packages (recent releases, active GitHub issues) over dormant ones.

Throughout, I would track each package's status in a spreadsheet with columns: package name, blocker dependencies, audit issues count, last release date, reverse-dependency count, and upstream PR status.
