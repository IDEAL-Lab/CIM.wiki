## Running Environment (used in paper)

##### Machine Configuration
> Apple **Mac Pro** (Late 2013) with **Intel Xeon 3.70GHz** CPU, **64GB** main memory

> **Platform:** [Mono 64bit](http://www.mono-project.com/)

The current framework is implemented in C# (data processing part is in Python, plotting part is in R with ggplot2), any platform with **C# .NET** or **Mono** (64bit) is capable of running and repeating the experiments.

##### Seed Probability Functions
<img src="https://github.com/IDEAL-Lab/CIM/blob/master/misc/func_plot.PNG" alt="Seed Probability Functions" width="260px">

## Datasets
In the paper, we used four real network data sets that are publicly available in [SNAP](http://snap.stanford.edu/
data/index.html). We processed the data sets and they can be found at [here]( https://www.dropbox.com/sh/9rxtvcf8ilkoued/AABBo2R_nRorJLlvFygycRsia?dl=0).

| Network        | n         | m          | Average Degree | mH    |
|----------------|-----------|------------|----------------|-------|
| [wiki-Vote](http://snap.stanford.edu/data/wiki-Vote.html)      | 7,115     | 103,689    | 14.6           | 0.25M |
| [ca-AstroPh](http://snap.stanford.edu/data/ca-AstroPh.html)     | 18,772    | 396,220    | 21.1           | 1M    |
| [com-dblp](http://snap.stanford.edu/data/com-DBLP.html)       | 317,080   | 2,099,732  | 6.6            | 20M   |
| [com-LiveJournal](http://snap.stanford.edu/data/com-LiveJournal.html) | 3,997,962 | 69,362,378 | 17.3           | 40M   |

