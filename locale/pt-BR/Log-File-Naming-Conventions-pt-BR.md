# Convenção de nomes de arquivos de log de acesso

Caso haja apenas um arquivo de log por dia, o formato de nome a ser adotado é `YYYY-MM-DD_scielo.<CODE>.log.gz` em que `<CODE>` representa o código da coleção. Este código é, geralmente, ISO de duas letras que representa o país ao qual a coleção está vinculado. Por exemplo, para a coleção `Costa Rica`, um arquivo de log que representa o dia `20 de dezembro de 2024` deverá ser nomeado como:

- 2024-12-20_scielo.cr.log.gz

Caso haja mais de um arquivo de log por dia, deve ser adicionado um número entre `<CODE>` e `.log.gz`. Para o exemplo mencionado anteriormente, caso existam dois arquivos de log para um mesmo dia, os nomes deverão ser:

- 2024-12-20_scielo.cr.1.log.gz
- 2024-12-20_scielo.cr.2.log.gz

A Tabela 1 apresentada a seguir contem os formatos esperados de nomes de logs, considerando todas as coleções da Rede SciELO contempladas pela contagem de acessos.

| Coleção                   | Acrônimo | Código   | Data        | Nome de log                                                               | Logs por dia |
|---------------------------|----------|----------|-------------|--------------------------------------------------------------------------|--------------|
| África do Sul             | sza      | za       | 20/12/2024  | 2024-12-20_scielo.za.log.gz                                              | 1            |
| Argentina                 | arg      | ar       | 20/12/2024  | 2024-12-20_scielo.ar.log.gz                                              | 1            |
| Bolívia                   | bol      | bo       | 20/12/2024  | 2024-12-20_scielo.bo.log.gz                                              | 1            |
| Brasil                    | scl      | br       | 20/12/2024  | 2024-12-20_scielo.br.1.log.gz, 2024-12-20_scielo.br.2.log.gz             | 2            |
| Chile                     | chl      | cl       | 20/12/2024  | 2024-12-20_scielo.cl.log.gz                                              | 1            |
| Ciências Sociais          | sss      | ss       | 20/12/2024  | 2024-12-20_scielo.ss.log.gz                                              | 1            |
| Colômbia                  | col      | co       | 20/12/2024  | 2024-12-20_scielo.co.log.gz                                              | 1            |
| Costa Rica                | cri      | cr       | 20/12/2024  | 2024-12-20_scielo.cr.log.gz                                              | 1            |
| Cuba                      | cub      | cu       | 20/12/2024  | 2024-12-20_scielo.cu.log.gz                                              | 1            |
| Equador                   | ecu      | ec       | 20/12/2024  | 2024-12-20_scielo.ec.log.gz                                              | 1            |
| Espanha                   | esp      | es       | 20/12/2024  | 2024-12-20_scielo.es.1.log.gz, 2024-12-20_scielo.es.2.log.gz             | 2            |
| Índias Ocidentais         | wid      | wi       | 15/07/2021  | 2021-07-15_caribbean.scielo.org.1.log.gz, 2021-07-15_caribbean.scielo.org.2.log.gz | 2            |
| México                    | mex      | mx       | 20/12/2024  | 2024-12-20_scielo.mx.log.gz                                              | 1            |
| Paraguai                  | pry      | py       | 20/12/2024  | 2024-12-20_scielo.py.log.gz                                              | 1            |
| PePsic                    | psi      | pepsic   | 15/07/2021  | 2021-07-15_scielo.pepsic.log.gz                                          | 1            |
| Peru                      | per      | pe       | 20/12/2024  | 2024-12-20_scielo.pe.log.gz                                              | 1            |
| Portugal                  | prt      | pt       | 20/12/2024  | 2024-12-20_scielo.pt.log.gz                                              | 1            |
| Revistas de Enfermagem    | rve      | revenf   | 14/07/2021  | 2021-07-14_scielo.revenf.log.gz                                          | 1            |
| Saúde Pública             | spa      | sp       | 18/12/2024  | 2024-12-18_scielo.sp.1.log.gz, 2024-12-18_scielo.sp.2.log.gz             | 2            |
| SciELO Data               | dat      | dt       | 20/12/2024  | 2024-12-20_scielo.data.log.gz                                            | 1            |
| SciELO Preprints          | pre      | pr       | 20/12/2024  | 2024-12-20_scielo.preprints.log.gz                                       | 1            |
| Uruguai                   | ury      | uy       | 20/12/2024  | 2024-12-20_scielo.uy.log.gz                                              | 1            |
| Venezuela                 | ven      | ve       | 20/12/2024  | 2024-12-20_scielo.ve.log.gz                                              | 1            |
