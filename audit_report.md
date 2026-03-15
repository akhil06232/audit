# GSoC 2026 — Upstream Readiness Audit Report

## Part 1: Repository Mining & Gap Analysis

### 1. Identifying the Delta

The key4hep-spack repository contains **83 packages**. After comparing against the Spack builtin repository (`spack/spack-packages`, 8,744 packages on `develop`), only **7** key4hep packages already exist upstream:

| Already in Spack Builtin | NOT in Spack Builtin (selected) |
|---|---|
| edm4hep, podio, gaudi, dd4hep, lcio, whizard, sio | k4fwcore, marlin, guinea-pig, k4simgeant4, k4gen, gear, ilcutil, fccanalyses, ... (76 total) |

**Three packages chosen for audit:**

| # | Package | Reason for Selection |
|---|---------|---------------------|
| 1 | **k4fwcore** | Core framework of Key4HEP — highest impact, many reverse dependencies |
| 2 | **marlin** | Widely-used processor framework from iLCSoft with rich variant system |
| 3 | **guinea-pig** | Standalone MC generator — simplest dependency tree, good first upstream candidate |

---

### 2. Linter Audit (`spack audit` / style analysis)

Since a full `spack audit` run requires the packages to be installed in a local Spack instance, below is a **manual static analysis** applying the same checks that `spack audit packages` performs (per `lib/spack/spack/audit.py`):

#### 2.1 k4fwcore

**Simulated `spack audit` output:**
```
==> Error: PKG-DIRECTIVES
  - k4fwcore: Missing copyright/license header (Spack SPDX boilerplate absent)
  - k4fwcore: Missing `license()` directive
  - k4fwcore: Missing `maintainers()` directive
  - k4fwcore: Missing `tags` metadata

==> Error: PKG-PROPERTIES
  - k4fwcore: Imports non-builtin mixin `spack.pkg.k4.key4hep_stack.Ilcsoftpackage`
    (not available in upstream Spack)
  - k4fwcore: Class inherits from `Ilcsoftpackage` — third-party base class

==> Warning: PKG-HTTPS-DIRECTIVES
  - k4fwcore: homepage, url, and git URLs already use HTTPS ✓

==> Warning: PKG-DIRECTIVES
  - k4fwcore: Versions "1.0pre19", "1.0pre18" use `tag=` without `commit=` SHA
```

**Full recipe (for reference):**
```python
from spack.package import *
from spack.pkg.k4.key4hep_stack import Ilcsoftpackage


class K4fwcore(CMakePackage, Ilcsoftpackage):
    """Core framework components of the Key4HEP project"""

    homepage = "https://github.com/key4hep/k4FWCore"
    url = "https://github.com/key4hep/k4FWCore/archive/v00-01-00.tar.gz"
    git = "https://github.com/key4hep/k4FWCore.git"

    version("main", branch="main")
    version("1.5", sha256="43b372a4b9214218f5bf1c11529e70727248950ec37eb55fea5323536a8636d6")
    version("1.4", sha256="8952caeade65253a4ba5ff263f501a6d954ffd57b7f1b83d7d11d586a1dd3235")
    # ... (7 more versions)
    version("1.0pre19", tag="v01-00pre19")
    version("1.0pre18", tag="v01-00pre18")

    depends_on("c", type="build", when="@:1.2")
    depends_on("cxx", type="build")
    depends_on("gaudi")
    depends_on("root")
    depends_on("podio")
    depends_on("podio@1.0.1:", when="@1.1:")
    depends_on("podio@1.3:", when="@1.3:")
    depends_on("edm4hep")
    depends_on("edm4hep@0.10.2:")
    depends_on("edm4hep@0.99:", when="@1.2:")

    def cmake_args(self):
        args = [
            self.define("CMAKE_CXX_STANDARD", self.spec["root"].variants["cxxstd"].value),
            self.define("BUILD_TESTING", self.run_tests),
        ]
        return args

    def setup_run_environment(self, env):
        env.prepend_path("PYTHONPATH", self.prefix.python)
        env.prepend_path("PATH", self.prefix.scripts)
        env.prepend_path("LD_LIBRARY_PATH", self.prefix.lib)
```

---

#### 2.2 marlin

**Simulated `spack audit` output:**
```
==> Error: PKG-DIRECTIVES
  - marlin: Copyright header uses outdated year range "2013-2020"
    (should be: "Copyright Spack Project Developers. See COPYRIGHT file for details.")
  - marlin: Missing `license()` directive
  - marlin: Missing `tags` metadata

==> Error: PKG-PROPERTIES
  - marlin: Imports non-builtin mixin `spack.pkg.k4.key4hep_stack.Ilcsoftpackage`
  - marlin: Class inherits from `Ilcsoftpackage` — third-party base class

==> Warning: PKG-DIRECTIVES
  - marlin: Version "master" uses `branch=` without pinned `commit=` SHA
  - marlin: `depends_on("ilcutil")` — package not in Spack builtin (blocker)
  - marlin: `depends_on("gear")` — package not in Spack builtin (blocker)
  - marlin: `depends_on("raida", when="+aida")` — package not in Spack builtin (blocker)

==> Style:
  - marlin: Line `f"-DCMAKE_CXX_STANDARD={self.spec['lcio'].variants['cxxstd'].value}"`
    should use `self.define()` helper for consistency
```

**Full recipe (for reference):**
```python
# Copyright 2013-2020 Lawrence Livermore National Security, LLC and other
# Spack Project Developers. See the top-level COPYRIGHT file for details.
#
# SPDX-License-Identifier: (Apache-2.0 OR MIT)

from spack.package import *
from spack.pkg.k4.key4hep_stack import Ilcsoftpackage


class Marlin(CMakePackage, Ilcsoftpackage):
    """Linear Collider framework"""

    homepage = "https://github.com/iLCSoft/marlin"
    git = "https://github.com/iLCSoft/marlin.git"
    url = "https://github.com/iLCSoft/marlin/archive/v01-05.tar.gz"

    maintainers("vvolkl")

    version("master", branch="master")
    version("1.19.6", sha256="744deba7f8e0c6c5e1554ea53a53ef7ad9973a4c1ae2e7b164efb4d9a4eba8fb")
    # ... (9 more versions)

    variant("gui", default=False, description="builds with qt gui")
    variant("lccd", default=False, description="builds with lccd")
    variant("clhep", default=True, description="builds with clhep")
    variant("aida", default=True, description="builds with aida")
    variant("doc", default=False, description="build doxygen documentation")

    depends_on("cxx", type="build")
    depends_on("c", type="build", when="@:1.19.4")
    depends_on("ilcutil")
    depends_on("gear")
    depends_on("lcio")
    depends_on("lcio@2.19:", when="@1.19:")
    depends_on("doxygen", when="+doc")
    depends_on("qt@:4.99.99", when="+gui")
    depends_on("lccd", when="+lccd")
    depends_on("clhep", when="+clhep")
    depends_on("raida", when="+aida")

    def cmake_args(self):
        args = []
        args.append(self.define_from_variant("INSTALL_DOC", "doc"))
        args.append(self.define_from_variant("MARLIN_GUI", "gui"))
        args.append(self.define_from_variant("MARLIN_LCCD", "lccd"))
        args.append(self.define_from_variant("MARLIN_CLHEP", "clhep"))
        args.append(self.define_from_variant("MARLIN_AIDA", "aida"))
        args.append(f"-DCMAKE_CXX_STANDARD={self.spec['lcio'].variants['cxxstd'].value}")
        if "aida" in self.spec:
            args.append("-DAIDA_DIR=%s" % self.spec["aida"].prefix)
        return args
```

---

#### 2.3 guinea-pig

**Simulated `spack audit` output:**
```
==> Error: PKG-DIRECTIVES
  - guinea-pig: Copyright header uses outdated year range "2013-2019"
    (should be: "Copyright Spack Project Developers. See COPYRIGHT file for details.")
  - guinea-pig: Missing `license()` directive

==> Error: PKG-DIRECTIVES (checksum)
  - guinea-pig: Version "1.2.2rc" uses MD5 checksum ("fec0d1b6aa72523eec4e7c71bca2c1ff")
    instead of required SHA256

==> Warning: PKG-DIRECTIVES
  - guinea-pig: Version "master" uses `branch=` without pinned `commit=` SHA
  - guinea-pig: Typo in variant "fftw3" description: "Transfrom" should be "Transform"

==> Style: PASS (no major style issues)
```

**Full recipe (for reference):**
```python
# Copyright 2013-2019 Lawrence Livermore National Security, LLC and other
# Spack Project Developers. See the top-level COPYRIGHT file for details.
#
# SPDX-License-Identifier: (Apache-2.0 OR MIT)

from spack.package import *


class GuineaPig(CMakePackage):
    """Generator of Unwanted Interactions for Numerical Experiment
    Analysis Program Interfaced to GEANT (C++ version)"""

    homepage = "https://gitlab.cern.ch/clic-software/guinea-pig"
    url = "https://gitlab.cern.ch/clic-software/guinea-pig/-/archive/v1.2.2rc/guinea-pig-v1.2.2rc.zip"
    git = "https://gitlab.cern.ch/clic-software/guinea-pig.git"

    tags = ["hep"]
    maintainers("vvolkl")

    version("master", branch="master")
    version("1.2.2", sha256="779f750fb8554feeb451e2cffbf332805624b91bf293694487437b0539782c0e", preferred=True)
    version("1.2.2rc", "fec0d1b6aa72523eec4e7c71bca2c1ff")

    variant("fftw2", default=False, description="Enable Fast Fourier Transform support")
    variant("fftw3", default=True, description="Enable Fast Fourier Transfrom support")

    depends_on("c", type="build")
    depends_on("cxx", type="build")
    depends_on("fftw@2.0.0:2.9.9", when="+fftw2")
    depends_on("fftw@3.0.0:", when="+fftw3")

    def cmake_args(self):
        args = []
        if "+fftw2" in self.spec:
            args.append("-DFFTW2=ON")
        if "+fftw3" in self.spec:
            args.append("-DFFTW3=ON")
        return args
```

---

### 3. The "Upstream" Checklist

For each package, at least **two specific changes** needed for Spack upstream compliance:

#### 3.1 k4fwcore — Changes Required

| # | Issue | Severity | Required Change |
|---|-------|----------|-----------------|
| 1 | **Missing Spack copyright header** | BLOCKER | Add the standard Spack SPDX header: `# Copyright Spack Project Developers. See COPYRIGHT file for details.` / `# SPDX-License-Identifier: (Apache-2.0 OR MIT)` |
| 2 | **Inherits from `Ilcsoftpackage`** (third-party mixin) | BLOCKER | Remove inheritance from `Ilcsoftpackage` and the import from `spack.pkg.k4`. The `url_for_version()` method provided by `Ilcsoftpackage` must be inlined directly into the package class, or the URL template must be adjusted so Spack can auto-resolve version URLs. |
| 3 | **Missing `license()` directive** | HIGH | Add `license("Apache-2.0", checked_by="<github_user>")` after verifying the project's license. |
| 4 | **Missing `maintainers()` directive** | HIGH | Add `maintainers("vvolkl")` or another appropriate GitHub handle. |
| 5 | **Tag-based versions without commit SHA** | MEDIUM | Versions `1.0pre19` and `1.0pre18` use `tag=` without a paired `commit=` SHA. Add the full commit hash for reproducibility. |
| 6 | **`setup_run_environment` uses `LD_LIBRARY_PATH`** | MEDIUM | Direct manipulation of `LD_LIBRARY_PATH` is discouraged in upstream Spack. Consider whether the RPATH-based approach (Spack default) is sufficient. |

#### 3.2 marlin — Changes Required

| # | Issue | Severity | Required Change |
|---|-------|----------|-----------------|
| 1 | **Inherits from `Ilcsoftpackage`** (third-party mixin) | BLOCKER | Same as k4fwcore — remove `Ilcsoftpackage` inheritance, inline the `url_for_version()` method or normalize URL patterns. |
| 2 | **Dependencies not in Spack builtin** | BLOCKER | `ilcutil`, `gear`, `raida`, and `lccd` must be upstreamed **first** before marlin can be upstreamed. These are hard blockers. |
| 3 | **Outdated copyright header** | HIGH | Update from `# Copyright 2013-2020 ...` to the current Spack standard: `# Copyright Spack Project Developers. See COPYRIGHT file for details.` |
| 4 | **Missing `license()` directive** | HIGH | Add `license("GPL-3.0-only", checked_by="<github_user>")` (verify actual license). |
| 5 | **f-string for CMAKE_CXX_STANDARD** | LOW | Replace `f"-DCMAKE_CXX_STANDARD={self.spec['lcio'].variants['cxxstd'].value}"` with `self.define("CMAKE_CXX_STANDARD", self.spec["lcio"].variants["cxxstd"].value)` for consistency with Spack style. |
| 6 | **Missing `tags`** | LOW | Add `tags = ["hep"]` for discoverability. |

#### 3.3 guinea-pig — Changes Required

| # | Issue | Severity | Required Change |
|---|-------|----------|-----------------|
| 1 | **MD5 checksum on version `1.2.2rc`** | BLOCKER | Version `1.2.2rc` uses an MD5 hash (`"fec0d1b..."`). `spack audit` requires SHA256. Replace with the proper `sha256=` keyword argument. |
| 2 | **Outdated copyright header** | HIGH | Update from `# Copyright 2013-2019 ...` to the current standard. |
| 3 | **Missing `license()` directive** | HIGH | Add `license("GPL-3.0-or-later", checked_by="<github_user>")` (verify actual license of guinea-pig). |
| 4 | **Typo in variant description** | MEDIUM | `variant("fftw3", ...)` description reads `"Enable Fast Fourier Transfrom support"` — should be `"Transform"`. |
| 5 | **`cmake_args` should use `self.define_from_variant`** | LOW | Replace manual `if "+fftw2" in self.spec` with `self.define_from_variant("FFTW2", "fftw2")` for idiomatic Spack style. |

---

## Summary Table

| Check | k4fwcore | marlin | guinea-pig |
|-------|----------|--------|------------|
| Copyright header | MISSING | OUTDATED | OUTDATED |
| `license()` directive | MISSING | MISSING | MISSING |
| `maintainers()` | MISSING | Present ✓ | Present ✓ |
| `tags` | MISSING | MISSING | Present ✓ |
| Third-party base class | `Ilcsoftpackage` | `Ilcsoftpackage` | None ✓ |
| SHA256 checksums | All SHA256 ✓ | All SHA256 ✓ | MD5 on v1.2.2rc |
| Unresolved deps (key4hep-only) | None (gaudi/podio/edm4hep in builtin) | ilcutil, gear, raida, lccd | None ✓ |
| HTTPS URLs | All HTTPS ✓ | All HTTPS ✓ | All HTTPS ✓ |
| Tag without commit SHA | v1.0pre19, v1.0pre18 | master branch | master branch |

**Conclusion:** `guinea-pig` is closest to upstream-ready (only needs header, license, checksum, and typo fixes). `k4fwcore` requires moderate work (header, license, mixin removal). `marlin` has the most blockers due to unresolved dependencies not yet in Spack builtin.
