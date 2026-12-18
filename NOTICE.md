# Source attribution and notices

Original project code is copyright (c) 2026 Jason Duncan and licensed under MIT
(see LICENSE). Portions retain the upstream terms below; Cargo therefore describes
the combined package as `MIT AND Python-2.0 AND Unicode-3.0`.

## CPython accurate summation

The `accurate_sum` routines in src/answer.rs, src/rerank.rs and src/bench.rs follow
CPython's math.fsum nonoverlapping partial sums and final half-even correction.
We preserve the Python notices for these adapted portions. CPython attributes the
summation algorithm to Raymond Hettinger, with exact partial summation and roundoff
enhancements by Mark Dickinson.

Source: CPython 3.13.13, Modules/mathmodule.c, math_fsum and its preceding notes,
commit `01104ce1beb3135c2e0c01ec835b994c1f55a1c0`:
https://github.com/python/cpython/blob/01104ce1beb3135c2e0c01ec835b994c1f55a1c0/Modules/mathmodule.c

Copyright (c) 2001-2024 Python Software Foundation; All Rights Reserved.
The complete upstream license and historical notices are retained verbatim in
LICENSE-PYTHON from that same revision.

Changes: translated arithmetic into safe Rust with Vec-backed partials; removed
Python object/iterator/runtime integration; restricted inputs through validated
semantic distributions; benchmark/reranking variants report typed errors for
nonfinite values or intermediate overflow. These are local Rust routines, not a
Python runtime dependency. This attribution does not imply PSF endorsement.

## Unicode printability boundaries

The wire formatter's generated table records CPython 3.13 printability for the
Unicode Character Database 15.1.0. Its values match the General_Category rule
for C and Z categories, with ASCII space printable, against Unicode's
[15.1.0 data](https://www.unicode.org/Public/15.1.0/ucd/extracted/DerivedGeneralCategory.txt)
(© 2023 Unicode®, Inc.). The table is regenerated with
[tools/export_repr_boundaries.py](https://github.com/jasonduncan/semantic-operators-rs/blob/c5a1f2f8f514d1053afb2a55f5b1c8c2c2354803/tools/export_repr_boundaries.py) and does not
copy CPython implementation code.

Unicode's [copyright and permission notice](https://www.unicode.org/license.txt):

```text
UNICODE LICENSE V3

COPYRIGHT AND PERMISSION NOTICE

Copyright © 1991-2026 Unicode, Inc.

NOTICE TO USER: Carefully read the following legal agreement. BY
DOWNLOADING, INSTALLING, COPYING OR OTHERWISE USING DATA FILES, AND/OR
SOFTWARE, YOU UNEQUIVOCALLY ACCEPT, AND AGREE TO BE BOUND BY, ALL OF THE
TERMS AND CONDITIONS OF THIS AGREEMENT. IF YOU DO NOT AGREE, DO NOT
DOWNLOAD, INSTALL, COPY, DISTRIBUTE OR USE THE DATA FILES OR SOFTWARE.

Permission is hereby granted, free of charge, to any person obtaining a
copy of data files and any associated documentation (the "Data Files") or
software and any associated documentation (the "Software") to deal in the
Data Files or Software without restriction, including without limitation
the rights to use, copy, modify, merge, publish, distribute, and/or sell
copies of the Data Files or Software, and to permit persons to whom the
Data Files or Software are furnished to do so, provided that either (a)
this copyright and permission notice appear with all copies of the Data
Files or Software, or (b) this copyright and permission notice appear in
associated Documentation.

THE DATA FILES AND SOFTWARE ARE PROVIDED "AS IS", WITHOUT WARRANTY OF ANY
KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT OF
THIRD PARTY RIGHTS.

IN NO EVENT SHALL THE COPYRIGHT HOLDER OR HOLDERS INCLUDED IN THIS NOTICE
BE LIABLE FOR ANY CLAIM, OR ANY SPECIAL INDIRECT OR CONSEQUENTIAL DAMAGES,
OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS,
WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION,
ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THE DATA
FILES OR SOFTWARE.

Except as contained in this notice, the name of a copyright holder shall
not be used in advertising or otherwise to promote the sale, use or other
dealings in these Data Files or Software without prior written
authorization of the copyright holder.
```

## Semantic operator references and fixtures

The Python semantic-operators 0.12.0 source at
`07fb1f3109dac2e69a7dafe9fa349d0daa52012d` and C++ libsemop source at
`dc3b28f2d22ac6ca27ddcf0b7529a7082de56d82` both carry the same MIT license and
copyright (c) 2026 Jason Duncan. The Rust port preserves that notice in LICENSE.
Repository fixtures are synthetic reference outputs with pinned generator/source
hashes; there are no copied customer documents or external image assets.
