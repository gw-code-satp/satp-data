# SATP Data

The coded South Asia Terrorism Portal (SATP) data on India's Maoist insurgency, 2005-2016, with the codebook and the code that cleans the data and scrapes newer SATP reports. This is the living version of the data: corrections and new codings go here.

The paper repositories keep frozen copies of the files they read, each with a `data/SOURCE.md` naming the commit of this repository it came from, so a correction here changes a paper only when its copy is refreshed.

## Origin

This repository was split from [code-satp](https://github.com/gw-code-satp/code-satp) on 14 December 2026, with `git filter-repo`, so the history of these folders is kept. It combines `code-satp`'s main branch with the data corrections made on its branch `ready-to-resume-ai-assisted-labeling` (dates settled from SATP, two summaries fixed, swapped coordinate headers; `code-satp` #10 and #12). Issue numbers in older commit messages refer to `code-satp`'s issues.

## Layout

```
data/                     the coded data, cleaning code and data README (how the data were made, coding rules, files)
documentation/            the coding manual and coding procedure
scraping/                 scraper for SATP's Maoist-insurgency pages, 2017 onward
models/event-splitting/   test of splitting multi-incident SATP entries with an LLM
```

See [data/README.md](data/README.md) for how the data were made and what each file holds. SHRUG's place names, used for geocoding, are not redistributed here. [satp-geocoding](https://github.com/gw-code-satp/satp-geocoding) says where to get them.

The scraper and the splitting test write SATP's text outside the repository (`--out`). Do not commit or publish SATP's text.

## License

- **Code** is released under the [MIT License](LICENSE).
- **Our codings** are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Incident reports** come from the [South Asia Terrorism Portal](https://www.satp.org). See SATP's [terms of use](https://www.satp.org/disclaimer).
