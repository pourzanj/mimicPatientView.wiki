Welcome to the mimicPatientView wiki!

## UI

- add headers: Patients, Events, Plot
- consolidate *.Rdata into 1 *.Rdata load, and chartLabEventsSummary() already processed for all patients

## Patients Table

- add DT::datatable filters to table of Subjects
- extend columns in original MIMIC db
- progress bar for table, like:

  ```r
  # progress bar
  progress <- shiny::Progress$new()
  progress$set(message = 'loading data')
  progress$close()
  ```

## Events Table

- `medNumEventsPerDay`: median number of events per day
- add beg/end aspects
- # of patients

## Plot

- include statistics, like regression params
- translate interactive time zoom to more intuitive interface
  - brushing shiny ggplot2
  - dygraphs
  - <https://plot.ly/ggplot2>, but not support for labels using `ggrepel`
 
## Alternative Use Cases / Workflows

- rather than start with patients, start with events, and limit patients
  - setup as tabs, so can tackle from multiple angles
  - provide better other summary plots, like boxplots

## Rationale for R, dplyr

- [Data wrangling in R](http://remi-daigle.github.io/2016-04-15-UCSB/dplyr/)
- [Week 3: Reading and Wrangling Data](http://ucsb-bren.github.io/env-info/wk03_dplyr.html#dplyr-demo)