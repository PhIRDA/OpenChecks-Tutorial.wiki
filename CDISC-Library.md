How to retrieve content from CDISC Library?

    from openchecks.common.cdisc_lib import CDISCLib

    sdtmig_version = '3-2'

    cdisc_lib = CDISCLib()
    df = cdisc_lib.get_df_sdtmig_datasets(sdtmig_version)