# MDT - the multidiciplinary team meeting for cancer


## Kidney 

ISUP Grade
https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5345524/

### GFR 
https://en.wikipedia.org/wiki/Glomerular_filtration_rate
- eGFR  https://qxmd.com/calculate/calculator_251/egfr-using-ckd-epi 


## TNM Classification 
The question is: How to do terminology binding for TNM classification? 

TNM classification is well described here: [tnm-classification-of-malignant-tumours-8th-edition.pdf](https://www.legeforeningen.no/contentassets/201604933ce448e888a101ab969a4205/tnm-classification-of-malignant-tumours-8th-edition.pdf) 

The first option is to look into SNOMED-CT to find terminologies. SNOMED-CT have terminologies for specific. One example is T1a for prostate _ (369833007) T1a: Prostate tumor incidental histologic finding in 5 percent or less of tissue resected (finding)_ 

openEHR use information models combined with terminology. For such solutions we like to destructure the varibales like "T1a and prostate cancer". Based on this we would like to have a shared codeset for the TNM codes. 

Alt. 1: DIPS Local terminology binding of the grades 
```
T1	T1a
T2	T1b
T3	T2a
T4	T2b
T5	T3a
T6	T3b
T7	T3c
T8	T4
```

Alt. 2: SNOMED-CT binding for T classification of prostate cancer 
```
369833007	T1a - Histologisk påvist kreft ≤ 5% av transuretralt reseceret prostatavev
369834001	T1b - Histologisk påvist kreft > 5% av transuretralt reseceret prostatavev
369835000	T1c - Histologisk kreft påvist ved nålebiopsi
384984004	T2a - Tumor involverer halvdelen eller mindre av den ene prostatahalvdelen
384985003	T2b - Tumor involverer mer enn en prostatahalvdel
384986002	T2c - Tumor involverer begge halvdeler av prostata
369838003	T3a - Ekstraprostatisk vekst
369839006	T3b - Innvekst i vesikler
384990000	T4 - Innvekst i omkringliggende vev
```



