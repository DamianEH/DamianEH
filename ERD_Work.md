## ERD Work

### Entities
* project_for_awesome 
    - project_desc: more general description
    - glossary: term definitions
    - accum_total_projects_raised:
* charities:
	- community_chosen_charities:
	- partnered_charities: 
* year: the year we are discussing (contains and connects year based info)
    - annual_money_raised: includes stream money raised
    - annual_project_period_start:
    - annual_project_period_end:
    (which should, progr. provide the length of P4A year)
* stream: describes and contains info on streams
	- stream_desc: describes the stream
	- stream_hosts: the hosts, people involved in the stream (on the stream)
	- stream_start:
	- stream_end:
	(which should, progr. provide the length of stream)
	- stream_mascot: the mascot of stream
	- stream_money_raised:
	- stream_theme: theme of the stream
	- stream_perks: desc of how perks work in stream
	- hosting_service_used:
	- platform_used:
    * year_fk_id: to do this by year somehow
    (which should, progr. provide the length of P4A year)
    for these attribute/entities, basically, who got what, how was it divied up
    - partnered_charities_dollar_portion:
    - community_voted_charities_dollar_portion: