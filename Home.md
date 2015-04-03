(150126) I am now building a new "marking" application to generate shallow XML from English text. This has uncovered many problems not picked up in previous PyElly unit or integration testing. If the problems can be quickly solved, then I will make the code available in a quick v.1.0.* release.

(150207) The "marking" application still needs extensive work, but has been helpful in debugging PyElly. We are now up to v1.0.6 and and may go further before getting to v1.1.

(150212) First stage of "marking" application is done. Moving on to v1.1, which will include two new Python modules for handling personal names in text.

(150321) v1.1 has been released with four new modules. v1.2 will focus on the handling of biochemical nomenclature, but this will be coming about slowly. The current plan is to expand the "indexing", "chinese", "marking", and "name" applications for integration testing.

(150403) v1.2 replaces Berkeley Database with SQLite to keep PyElly under a BSD license. It is no longer necessary to download anything extra to support PyElly external vocabulary tables.