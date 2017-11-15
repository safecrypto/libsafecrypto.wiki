Tables for the reviewed sections of code. I've tried to pick out some areas that people may be interested in or are critical, just add any comments to the table or add things to the Issues list if they're important - then they will get looked at.

| Folder | Files | Reviewer | Comments |
| ------ | ----- | -------- | -------- |
| ./include | ALL | NS | The API - in a binary distributable these headers are the only source code provided/needed |
|  |  |  |  |
|  |  |  |  |

| Folder | Files | Reviewer | Comments |
| ------ | ----- | -------- | -------- |
| ./src  | ALL | NS | The top-level used to abstract access to the schemes |
|  |  |  |  |
|  |  |  |  |

| Folder | Files | Reviewer | Comments |
| ------ | ----- | -------- | -------- |
| ./src/schemes/sig/bliss_b | ALL | NS | The BLISS-B scheme |
|  |  |  |  |
|  |  |  |  |

| Folder | Files | Reviewer | Comments |
| ------ | ----- | -------- | -------- |
| ./src/utils/sampling | ALL | NS | Gaussian samples, only CDT is practical, the others are research output, Ziggurat is still missing |
|  |  |  |  |
|  |  |  |  |

| Folder | Files | Reviewer | Comments |
| ------ | ----- | -------- | -------- |
| ./src/unit | unit_bliss_b.c | NS | A few unit tests, they all use the same framework (GNU check) |
|  | unit_sampling.c |  |  |
|  | unit_sc_math.c |  |  |
|  |  |  |  |
|  |  |  |  |

| Folder | Files | Reviewer | Comments |
| ------ | ----- | -------- | -------- |
| ./test/functional | func_alg_bliss_b.c | NS | A few functional tests, they're broadly similar in format |
|   | func_alg_2way_ake.c |  |  |
|   | func_samplers.c |  |  |
|   | func_hash_comparison.c |  |  |
|  |  |  |  |
|  |  |  |  |

