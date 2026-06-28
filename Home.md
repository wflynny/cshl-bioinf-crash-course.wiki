![](https://camo.githubusercontent.com/697d6b0b829f3f9debd7575e3e9d018294ddd5df15047a04fa9b2e9c3bf5beb2/68747470733a2f2f7777772e6373686c2e6564752f77702d636f6e74656e742f75706c6f6164732f323031382f30372f4353484c2d5374616e646172642d646973706c61792e706e67)

# Welcome to the 2026 Cold Spring Harbor Single Cell Course - Bioinformatics Crash Course!

This is a prelude for the [analysis portions of the course led by the Navin Lab](https://github.com/navinlabcode/CSHL_workshops/wiki). 

## Learning Objectives

This short module is aimed to introduce you to high-performance computing (HPC)
environments, the computing terminal, and necessary tools for later in the
workshop (e.g. R).  Importantly, this aims to be a resource you can take
back home with your to better leverage computational resources at your home
institution.

Some simple takeaways will be:
- Ability to navigate directory trees and edit files via the command line
- Understand HPC computing environments
- Submit remote computing jobs to an HPC job scheduler
- Setup and run 10x Genomics CellRanger jobs to process single cell datasets
- Load RStudio, manipulate dataframes in R

## Agenda

| Day | Session | Module | Description |
|---|---|---|---|
| June 30 | AM | 01 | From Cells to Counts (concepts; no terminal, ~60 min) |
| June 30 | AM | 02 | Introduction to HPC |
| June 30 | AM | 03 | Introduction to the Terminal |
| June 30 | AM | 04 | SSH & Remote Connections |
| June 30 | AM | 05 | Commandline (CLI) navigation |
| June 30 | -- | -- | Lunch |
| June 30 | PM | 06 | Editing files on the CLI |
| June 30 | PM | 07 | Scripts & executables |
| June 30 | PM | 08 | HPC Job Scheduler & Remote Execution |
| June 30 | PM | 09 | Finding & Installing Tools on HPC |
| June 30 | PM | 10 | Putting it all together |
| June 30 | PM | 11 | Overflow, Q&A, Assorted topics |

### [Click here for the start of Day 1](https://github.com/wflynny/cshl-bioinf-crash-course/wiki/1.00-Prerequisite-Installs)

For Day 2, we will largely focus on using R and RStudio.  There are fantastic
resources available for this kind of course, so we will not reinvent the wheel
and instead will utilize the [Software Carpentry Intro to
R](https://swcarpentry.github.io/r-novice-gapminder/01-rstudio-intro.html)
course.  By design, this course contains more content than can be learned in one
day, so we will jump around a little.  The module IDs below correspond with the
SWCarpentry module IDs

| Day | Session | Module | Description |
|--|--|--|--|
| July 1 | AM | 01 | Introduction to R & RStudio|
| July 1 | AM | 02 | Project Management|
| July 1 | AM | 03 | Getting help with R |
| July 1 | AM | 03 | Data Structures |
| July 1 | -- | -- | Lunch |
| July 1 | PM | 05 | Dataframes |
| July 1 | PM | 06 | Subsetting Data |
| July 1 | PM | 09 | Vectorization |
| July 1 | PM | 12 | DataFrame manipulation with dplyr |
| July 1 | PM | 10 | Functions |
| July 1 | PM | 08 | Plotting with ggplot2 |

### [Click here for the start of Day 2](https://swcarpentry.github.io/r-novice-gapminder/01-rstudio-intro.html)

## Instruction Style

This course is intended to be interactive.  Each module contains a bit of
lecture, a bit of demonstration, a bit of question and answer, and some modules
contain exercises.  

If you have any feedback to share, please share via [this anonymous form](https://forms.gle/PqHQV7nodPM4iae39).

## Instructors

- Bill Flynn, Single Cell Biology, The Jackson Laboratory [link](https://www.jax.org/research-and-faculty/resources/scientific-research-services/single-cell-biology)
- Elaheh Alizadeh, JAX Data Science, The Jackson Laboratory [link](https://www.jax.org/people/elaheh-alizadeh)

## Additional Learning Resources

See this page here for [additional resources](https://github.com/wflynny/cshl-bioinf-crash-course/wiki/0.01-Additional-Resources).

## Contributing

This is new additional to the CSHL Single Cell Course.  If you have feedback,
please [create an
issue](https://github.com/wflynny/cshl-bioinf-crash-course/issues/new) or clone
this wiki and make a pull request!
```{bash}
git clone https://github.com/wflynny/cshl-bioinf-crash-course.wiki.git
git checkout -b wiki-fix
...
git commit -am "Made a fix to the wiki"
git push
```