Welcome to the mimicPatientView wiki!

## Upgrades

* UI
  - add headers: Patients, Events, Plot

* Patients Table
  - add DT::datatable filters to table of Subjects
  - extend columns in original MIMIC db

* Events Table
  - `medNumEventsPerDay`: median number of events per day
  - add beg/end aspects

* Plot
  - include statistics, like regression params
  - translate interactive time zoom to more intuitive interface
    - brushing shiny ggplot2
    - dygraphs
    - <https://plot.ly/ggplot2>, but not support for labels using `ggrepel`
 
* Alternative Use Cases / Workflows
  - rather than start with patients, start with events, and limit patients
  - setup as tabs, so can tackle from multiple angles