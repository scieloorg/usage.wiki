# Convenciones de nombres de archivos de registro de acceso

Si hay solo un archivo de registro por día, el formato de nombre a adoptar es `YYYY-MM-DD_scielo.<CODE>.log.gz` donde `<CODE>` representa el código de la colección. Este código es, generalmente, el ISO de dos letras que representa el país al cual la colección está vinculada. Por ejemplo, para la colección `Costa Rica`, un archivo de registro que representa el día `20 de diciembre de 2024` deberá ser nombrado como:

- 2024-12-20_scielo.cr.log.gz

Si hay más de un archivo de registro por día, se debe agregar un número entre `<CODE>` y `.log.gz`. Para el ejemplo mencionado anteriormente, si existen dos archivos de registro para un mismo día, los nombres deberán ser:

- 2024-12-20_scielo.cr.1.log.gz
- 2024-12-20_scielo.cr.2.log.gz

La Tabla 1 presentada a continuación contiene los formatos esperados de nombres de registros, considerando todas las colecciones de la Red SciELO contempladas por el conteo de accesos.

| Colección                 | Acrónimo | Código   | Fecha       | Nombre de registro                                                        | Registros por día |
|---------------------------|----------|----------|-------------|--------------------------------------------------------------------------|-------------------|
| Sudáfrica                 | sza      | za       | 20/12/2024  | 2024-12-20_scielo.za.log.gz                                              | 1                 |
| Argentina                 | arg      | ar       | 20/12/2024  | 2024-12-20_scielo.ar.log.gz                                              | 1                 |
| Bolivia                   | bol      | bo       | 20/12/2024  | 2024-12-20_scielo.bo.log.gz                                              | 1                 |
| Brasil                    | scl      | br       | 20/12/2024  | 2024-12-20_scielo.br.1.log.gz, 2024-12-20_scielo.br.2.log.gz             | 2                 |
| Chile                     | chl      | cl       | 20/12/2024  | 2024-12-20_scielo.cl.log.gz                                              | 1                 |
| Ciencias Sociales         | sss      | ss       | 20/12/2024  | 2024-12-20_scielo.ss.log.gz                                              | 1                 |
| Colombia                  | col      | co       | 20/12/2024  | 2024-12-20_scielo.co.log.gz                                              | 1                 |
| Costa Rica                | cri      | cr       | 20/12/2024  | 2024-12-20_scielo.cr.log.gz                                              | 1                 |
| Cuba                      | cub      | cu       | 20/12/2024  | 2024-12-20_scielo.cu.log.gz                                              | 1                 |
| Ecuador                   | ecu      | ec       | 20/12/2024  | 2024-12-20_scielo.ec.log.gz                                              | 1                 |
| España                    | esp      | es       | 20/12/2024  | 2024-12-20_scielo.es.1.log.gz, 2024-12-20_scielo.es.2.log.gz             | 2                 |
| Indias Occidentales       | wid      | wi       | 15/07/2021  | 2021-07-15_caribbean.scielo.org.1.log.gz, 2021-07-15_caribbean.scielo.org.2.log.gz | 2                 |
| México                    | mex      | mx       | 20/12/2024  | 2024-12-20_scielo.mx.log.gz                                              | 1                 |
| Paraguay                  | pry      | py       | 20/12/2024  | 2024-12-20_scielo.py.log.gz                                              | 1                 |
| PePsic                    | psi      | pepsic   | 15/07/2021  | 2021-07-15_scielo.pepsic.log.gz                                          | 1                 |
| Perú                      | per      | pe       | 20/12/2024  | 2024-12-20_scielo.pe.log.gz                                              | 1                 |
| Portugal                  | prt      | pt       | 20/12/2024  | 2024-12-20_scielo.pt.log.gz                                              | 1                 |
| Revistas de Enfermería    | rve      | revenf   | 14/07/2021  | 2021-07-14_scielo.revenf.log.gz                                          | 1                 |
| Salud Pública             | spa      | sp       | 18/12/2024  | 2024-12-18_scielo.sp.1.log.gz, 2024-12-18_scielo.sp.2.log.gz             | 2                 |
| SciELO Data               | dat      | dt       | 20/12/2024  | 2024-12-20_scielo.data.log.gz                                            | 1                 |
| SciELO Preprints          | pre      | pr       | 20/12/2024  | 2024-12-20_scielo.preprints.log.gz                                       | 1                 |
| Uruguay                   | ury      | uy       | 20/12/2024  | 2024-12-20_scielo.uy.log.gz                                              | 1                 |
| Venezuela                 | ven      | ve       | 20/12/2024  | 2024-12-20_scielo.ve.log.gz                                              | 1                 |

