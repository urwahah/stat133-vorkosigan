# Text Analysis: Vorkosigan Novels

[![dashboard](https://img.shields.io/badge/launch_dashboard-purple)](https://urwahah-dashboard.share.connect.posit.cloud/)

**Author**: Urwa Irfan

**Date last updated**: 15 Dec 2026

This dashboard was created for an assignment for STAT 133 at UC Berkeley in Spring 2026. I analysed three books from Lois McMaster Bujold’s science fiction book series [The Vorkosigan Saga](https://en.wikipedia.org/wiki/Vorkosigan_Saga), performing a simple token sentiment and frequency analysis. The three books are _Brothers in Arms_ (1989), _Mirror Dance_ (1994), and _A Civil Campaign_ (1999).

## Inputs

This project uses the original text of the three novels made freely available by [Baen](https://hell.pl/szymon/Baen/Cryoburn/index.htm). The datasets (`.epub`) are distributed by the publisher under terms permitting copying and sharing. All commercial rights are reserved by the original copyright holders.

## Dependencies

The provided `environment.yml` contains the packages necessary to replicate the scripts. Please follow the instructions below to replicate:
- Clone the repository.
- In the project's root, run the commands below to create the R environment:
```bash
conda env create -f environment.yml
conda activate vk_dashboard
```
- In the R console, run the commands below to install developmental packages not available via Anaconda:
```R
# install.packages("pak")
pak::pak("ropensci/epubr")
pak::pak("benmarwick/words2number")
pak::pak("cttobin/ggthemr")
```
- To deploy the Shiny dashboard, run the commands below in the R console, with the working directory one level above the project:
```R
library(rsconnect)
deployApp("./stat133-vorkosigan")
```

## Licensing

The original assets in this repository are split under different licenses to ensure maximum reproducibility of this work and any work derived from it:

- **Code:** All source code is licensed under the [GNU GPL v3 License](LICENSE).

- **Narrative & Visuals:** All documentation, text, and figures are licensed under [CC BY-SA 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/).
