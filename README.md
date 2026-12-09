## Upstream contributions

### GNU C Library (glibc)

Commits authored by **JT Wang** in the [glibc](https://sourceware.org/glibc/) repository, reviewed and merged by the glibc maintainers. All of them ship in glibc 2.45.

| Bug | Role | Commit | Summary |
|---|---|---|---|
| [BZ 34774](https://sourceware.org/bugzilla/show_bug.cgi?id=34774) ([CVE-2026-121758](https://www.cve.org/CVERecord?id=CVE-2026-121758)) | Fix (reported by Ksawery Radziwiłowicz, Trail of Bits) | [`170ee485`](https://sourceware.org/git/?p=glibc.git;a=commit;h=170ee485fa) | iconv: ISO-2022-CN-EXT: fix SO handling without a designation |
| [BZ 34954](https://sourceware.org/bugzilla/show_bug.cgi?id=34954) | Reported and fixed | [`a785e472`](https://sourceware.org/git/?p=glibc.git;a=commit;h=a785e472) | elf: Bound note parsing in ldconfig PT_GNU_PROPERTY handling |
| [BZ 35025](https://sourceware.org/bugzilla/show_bug.cgi?id=35025) | Reported and fixed | [`c4a858b4`](https://sourceware.org/git/?p=glibc.git;a=commit;h=c4a858b4c7c5948b73dd94e4df8e19e21656a89c) | iconv: ISO-2022-CN-EXT: fix SS2 error position |
| [BZ 35025](https://sourceware.org/bugzilla/show_bug.cgi?id=35025) | Reported and fixed | [`3ffa5913`](https://sourceware.org/git/?p=glibc.git;a=commit;h=3ffa5913867aed17260f6604e73b00734ccf8db1) | iconv: ISO-2022-CN: fix SS2 handling with //IGNORE |
| [BZ 35036](https://sourceware.org/bugzilla/show_bug.cgi?id=35036) | Reported and fixed | [`13813d6a`](https://sourceware.org/git/?p=glibc.git;a=commit;h=13813d6a39c5d976a35ff0984aff8e7f668661ce) | iconvdata: Use pending base character state in IBM1390, IBM1399 encoders |
| — | Review follow-up for BZ 35049 | [`4b6dad8f`](https://sourceware.org/git/?p=glibc.git;a=commit;h=4b6dad8fb1686d9f53f73b4018f6554dae3a1667) | elf: Move the ldconfig test object builder to tst-ldconfig-elf.h |
| — | Review follow-up for BZ 35049 | [`1e3443c3`](https://sourceware.org/git/?p=glibc.git;a=commit;h=1e3443c3cc34a6651941ed6ca9b7802c8c857795) | elf: Remove the PT_INTERP case from ldconfig's process_elf_file |
| [BZ 35049](https://sourceware.org/bugzilla/show_bug.cgi?id=35049) | Reported and fixed | [`5583a4e1`](https://sourceware.org/git/?p=glibc.git;a=commit;h=5583a4e117ecdedcd8866671e1ac97604c3c1ae2) | elf: Bound program header and dynamic section reads in ldconfig |


Focus: robustness of glibc's stateful character-set converters (gconv / iconv) and ldconfig's ELF parsing.
