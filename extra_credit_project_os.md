# Extra Credit Project
## Overview
> Script for describing, recording, and celebrating Project for Awesome (P4A). A Charity event that is celebrating its' 20th year raising money for community chosen charities.  
> Script will contain lots of information. It will focus on first, a base description and overview history with a flair and vibe that matches the community that this event has been led by. It will then go year by year with options to choose a random year, or choose the year you'd like to look into.
- Main question for complexity would be if I can nest getopts or if I can use optarg opts to choose specific information shown in each year, such as mascots, catchprases, monetary achievements, etc, or the whole thing if not specified.  
> Information included in the help menu and in each year indicates:  
- mascots
- out-of-context quotes
- total raised
- charities spotlighted
- sponsors (if any)
- basic setup
- fun facts

> Will use database (erd) to organize this project.
- getopts
- random year
- sleep 60 then do things
- aliases

> plan out documentation
* commit history and issues

- I am working the most in erd since that's a very basic step in designing this since it is very database focused
- start teasing out issues

## Outline
### Diagram
![Screenshot of diagram/spreadsheet](png)
**ERD diagram**
* overview*
* year
    - year
    - live_stream_date
    - live_stream_length
    - live_stream_desc
    - overview
    - fun_facts
    - monetary_data*
    - charity_recipients
    - nominated_charities
    - sponsors
    - video_participants
    - mascot_name
    - mascot_desc

#### Normalization
![Screenshot of normalized diagram/spreadsheet](png)
* normalized diagram of og diagram

### Psuedocode
* scripts
* features

#### Report and Programmatic notes
* Combines Report (with data to be collected)
* and pseudocode
* and required scripts, features, and outlines, etc
    - writing out what resources I have
    - what I need 
    - how I need to modify existing code to fit my needs

### Data Collection
**Collecting material**
- Year by year info
- spreadsheet info
- docs info