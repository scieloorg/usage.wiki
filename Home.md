# Welcome to the SciELO Usage Wiki!

## Access Log File Format

If there is only one log file per day, the naming format to be adopted is `YYYY-MM-DD_scielo.<CODE>.log.gz`, where `<CODE>` represents the collection's code. This code is typically a two-letter ISO code representing the country to which the collection belongs. For example, for the `Costa Rica` collection, a log file for the day `December 20, 2024` should be named as follows:

- 2024-12-20_scielo.cr.log.gz

If there is more than one log file per day, a number should be added between `<CODE>` and `.log.gz`. For the example mentioned above, if there are two log files for the same day, the names should be:

- 2024-12-20_scielo.cr.1.log.gz
- 2024-12-20_scielo.cr.2.log.gz

Table 1 below contains the expected naming formats for log files, considering all SciELO Network collections included in the access count.

| Collection                | Acronym  | Code     | Date        | Log Name                                                                 | Logs per Day |
|---------------------------|----------|----------|-------------|--------------------------------------------------------------------------|--------------|
| Argentina                 | arg      | ar       | 2024-12-20  | 2024-12-20_scielo.ar.log.gz                                              | 1            |
| Bolivia                   | bo       | bo       | 2024-12-20  | 2024-12-20_scielo.bo.log.gz                                              | 1            |
| Brazil                    | scl      | br       | 2024-12-20  | 2024-12-20_scielo.br.1.log.gz, 2024-12-20_scielo.br.2.log.gz             | 2            |
| Chile                     | cl       | cl       | 2024-12-20  | 2024-12-20_scielo.cl.log.gz                                              | 1            |
| Colombia                  | col      | co       | 2024-12-20  | 2024-12-20_scielo.co.log.gz                                              | 1            |
| Costa Rica                | cr       | cr       | 2024-12-20  | 2024-12-20_scielo.cr.log.gz                                              | 1            |
| Cuba                      | cu       | cu       | 2024-12-20  | 2024-12-20_scielo.cu.log.gz                                              | 1            |
| Ecuador                   | ec       | ec       | 2024-12-20  | 2024-12-20_scielo.ec.log.gz                                              | 1            |
| Mexico                    | mx       | mx       | 2024-12-20  | 2024-12-20_scielo.mx.log.gz                                              | 1            |
| Nursing Journals          | rve      | revenf   | 2021-07-14  | 2021-07-14_scielo.revenf.log.gz                                          | 1            |
| Paraguay                  | py       | py       | 2024-12-20  | 2024-12-20_scielo.py.log.gz                                              | 1            |
| PePsic                    | psi      | pepsic   | 2021-07-15  | 2021-07-15_scielo.pepsic.log.gz                                          | 1            |
| Peru                      | pe       | pe       | 2024-12-20  | 2024-12-20_scielo.pe.log.gz                                              | 1            |
| Portugal                  | pt       | pt       | 2024-12-20  | 2024-12-20_scielo.pt.log.gz                                              | 1            |
| Public Health             | spa      | sp       | 2024-12-18  | 2024-12-18_scielo.sp.1.log.gz, 2024-12-18_scielo.sp.2.log.gz             | 2            |
| SciELO Data               | dat      | dt       | 2024-12-20  | 2024-12-20_scielo.data.log.gz                                            | 1            |
| SciELO Preprints          | pre      | pr       | 2024-12-20  | 2024-12-20_scielo.preprints.log.gz                                       | 1            |
| Social Sciences           | sss      | ss       | 2024-12-20  | 2024-12-20_scielo.ss.log.gz                                              | 1            |
| South Africa              | za       | za       | 2024-12-20  | 2024-12-20_scielo.za.log.gz                                              | 1            |
| Spain                     | es       | es       | 2024-12-20  | 2024-12-20_scielo.es.1.log.gz, 2024-12-20_scielo.es.2.log.gz             | 2            |
| Uruguay                   | uy       | uy       | 2024-12-20  | 2024-12-20_scielo.uy.log.gz                                              | 1            |
| Venezuela                 | ve       | ve       | 2024-12-20  | 2024-12-20_scielo.ve.log.gz                                              | 1            |
| West Indies               | wi       | wi       | 2021-07-15  | 2021-07-15_caribbean.scielo.org.1.log.gz, 2021-07-15_caribbean.scielo.org.2.log.gz | 2            |