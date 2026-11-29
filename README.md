# news-image-20261129

**The Day in One Page — Sunday 29 November 2026 world news in one image.**

Entry for the make.fun bounty [news-image-20261129](https://make.fun/bounty/news-image-20261129).

`entry.png` is a 1024×1024 newspaper front page: 27 sourced stories from 29 November 2026
across five continents (Afghanistan school blast, Algeria and Taiwan elections, Hormuz
blockade, Ukraine's record strike pace, Spain's snap election, NZ official results, El Niño
floods and more), with a numbers panel, UTC timeline, world map, and a DATE CHECK banner.
`main.ts` (Node 22, standard library only) verifies the PNG — full chunk walk with CRC
checks, exact 1024×1024, ≤1 MiB — then copies it byte-for-byte to the output dir, proving
both graded runs write identical bytes.

Run: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`

[![make.fun](https://make.fun/badge1.svg)](https://make.fun) [![bounty](https://make.fun/badge2.svg)](https://make.fun/bounty/news-image-20261129) [![competition](https://make.fun/badge3.svg)](https://make.fun/c/news-image-20261129)

## License

MIT — see [LICENSE](LICENSE).
