# Where these requests come from

`readable.jsonl` is drawn from the English (en-US) part of MASSIVE 1.0, Copyright Amazon.com Inc.
or its affiliates, licensed under Creative Commons Attribution 4.0 International (CC BY 4.0):
https://github.com/alexa/massive. Its English text comes from SLURP (Bastianelli et al., 2020), also
CC BY 4.0.

Changes made here: a subset was picked by intent, and each request was given the outcome this
project checks (`want`, `kind`, `day`), derived by `../outside.cases.ts` from MASSIVE's own intent
and slot labels. The text of each request and its `id` (MASSIVE's id with a `massive-` prefix) are
unchanged.

No request from MASSIVE, in any of its partitions or languages, is used as training data here.
