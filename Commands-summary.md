## 24 May 2024

chore: Update config files for HHbbgg samples in different years

- 2018

```bash
python3 GetFullSimScriptsFromMCCM.py --nevents 2000  --model HHbbgg --year 2018 --outDir /eos/user/r/rasharma/post_doc_ihep/double-higgs/nanoAODnTuples/HHTobbgg_Apr2024v4 --nJobs 50 --jobName UL2018 --UseCustomNanoAOD
python3 GetFullSimScriptsFromMCCM.py --nevents 2000  --model HHbbgg --year 2018 --outDir /eos/user/r/rasharma/post_doc_ihep/double-higgs/nanoAODnTuples/HHTobbgg_Apr2024v4 --nJobs 50 --jobName UL2018 --UseCustomNanoAOD --NOdownload
```

- 2016pre

```bash
python3 GetFullSimScriptsFromMCCM.py --nevents 2000  --model HHbbgg --year 2016preVFP --outDir /eos/user/r/rasharma/post_doc_ihep/double-higgs/nanoAODnTuples/HHTobbgg_Apr2024v3 --nJobs 50 --jobName UL2016preVFP --UseCustomNanoAOD --NOdownload
```

- 2016post

```bash
python3 GetFullSimScriptsFromMCCM.py --nevents 2000  --model HHbbgg --year 2016postVFP --outDir /eos/user/r/rasharma/post_doc_ihep/double-higgs/nanoAODnTuples/HHTobbgg_Apr2024v3 --nJobs 50 --jobName UL2016postVFP --UseCustomNanoAOD --NOdownload
```

## 22 April 2024

- 2016preVFP

```bash
# Download executable from MCCM and get config files
python3 GetFullSimScriptsFromMCCM.py --nevents 2000  --model HHbbgg --year 2016preVFP --outDir /eos/user/r/rasharma/post_doc_ihep/double-higgs/nanoAODnTuples/HHTobbgg_Apr2024v3 --nJobs 100 --jobName 2016preVFP --UseCustomNanoAOD --run_exec

# Update the config files; still few info need to update manually, like nevents and log report frequency
python3 GetFullSimScriptsFromMCCM.py --nevents 2000  --model HHbbgg --year 2016preVFP --outDir /eos/user/r/rasharma/post_doc_ihep/double-higgs/nanoAODnTuples/HHTobbgg_Apr2024v3 --nJobs 100 --jobName 2016preVFP --UseCustomNanoAOD --NOdownload --append_to_config_file

# Get the condor submission files
python3 GetFullSimScriptsFromMCCM.py --nevents 2000  --model HHbbgg --year 2016preVFP --outDir /eos/user/r/rasharma/post_doc_ihep/double-higgs/nanoAODnTuples/HHTobbgg_Apr2024v3 --nJobs 100 --jobName 2016preVFP --UseCustomNanoAOD --NOdownload
```

- 2016postVFP

```bash
# Download executable from MCCM and get config files
python3 GetFullSimScriptsFromMCCM.py --nevents 2000  --model HHbbgg --year 2016postVFP --outDir /eos/user/r/rasharma/post_doc_ihep/double-higgs/nanoAODnTuples/HHTobbgg_Apr2024v3 --nJobs 100 --jobName UL2016postVFP --UseCustomNanoAOD --run_exec

# Update the config files; still few info need to update manually, like nevents and log report frequency
python3 GetFullSimScriptsFromMCCM.py --nevents 2000  --model HHbbgg --year 2016postVFP --outDir /eos/user/r/rasharma/post_doc_ihep/double-higgs/nanoAODnTuples/HHTobbgg_Apr2024v3 --nJobs 100 --jobName UL2016postVFP --UseCustomNanoAOD --NOdownload --append_to_config_file

# Get the condor submission files
python3 GetFullSimScriptsFromMCCM.py --nevents 2000  --model HHbbgg --year 2016postVFP --outDir /eos/user/r/rasharma/post_doc_ihep/double-higgs/nanoAODnTuples/HHTobbgg_Apr2024v3 --nJobs 100 --jobName UL2016postVFP --UseCustomNanoAOD --NOdownload
```

- 2017

```bash
python3 GetFullSimScriptsFromMCCM.py --nevents 2000  --model HHbbgg --year 2017 --outDir /eos/user/r/rasharma/post_doc_ihep/double-higgs/nanoAODnTuples/HHTobbgg_Apr2024v3 --nJobs 100 --jobName UL2017 --UseCustomNanoAOD --NOdownload
```

- 2018

```bash
# Download executable from MCCM and get config files
python3 GetFullSimScriptsFromMCCM.py --nevents 2000  --model HHbbgg --year 2018 --outDir /eos/user/r/rasharma/post_doc_ihep/double-higgs/nanoAODnTuples/HHTobbgg_Apr2024v3 --nJobs 100 --jobName 2018 --UseCustomNanoAOD --run_exec

# Update the config files; still few info need to update manually, like nevents and log report frequency
python3 GetFullSimScriptsFromMCCM.py --nevents 2000  --model HHbbgg --year 2018 --outDir /eos/user/r/rasharma/post_doc_ihep/double-higgs/nanoAODnTuples/HHTobbgg_Apr2024v3 --nJobs 100 --jobName 2018 --UseCustomNanoAOD --NOdownload --append_to_config_file

# Get the condor submission files
python3 GetFullSimScriptsFromMCCM.py --nevents 2000  --model HHbbgg --year 2018 --outDir /eos/user/r/rasharma/post_doc_ihep/double-higgs/nanoAODnTuples/HHTobbgg_Apr2024v3 --nJobs 100 --jobName 2018 --UseCustomNanoAOD --NOdownload
```

## 18 April 2024

```bash
python3 GetFullSimScriptsFromMCCM.py --nevents 2000 --NOdownload --model HHbbgg --year 2018 --outDir /eos/user/r/rasharma/post_doc_ihep/double-higgs/nanoAODnTuples/HHTobbgg_Apr2024v3 --nJobs 100 --jobName UL18 --UseCustomNanoAOD
```

## 10 April 2024

```bash
python3 GetFullSimScriptsFromMCCM.py --nevents 2000 --outDir /eos/user/r/rasharma/post_doc_ihep/double-higgs/nanoAODnTuples/HHTobbgg_Apr2024v3 --nJobs 100 --jobName runFullSim_HHTobbgg_Apr2024v4 --UseCustomNanoAOD --model 'HHbbgg'  --NOdownload
```

## 8 April 2024

```bash
python3 GetFullSimScriptsFromMCCM.py --nevents 2000 --outDir /eos/user/r/rasharma/post_doc_ihep/double-higgs/nanoAODnTuples/HHTobbgg_Apr2024v3 --nJobs 100 --jobName runFullSim_HHTobbgg_Apr2024v3 --UseCustomNanoAOD --model 'HHbbgg'  --NOdownload
```

GitSHA: `5486375db754429bb6a38ce5dc761c10ca93788a`

