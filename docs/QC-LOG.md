# QC Log

Every discrepancy found during QC is logged here: what differed, why, and how it was resolved.
Cause categories:

- **Language** - SAS and R behave differently for the same logic
- **Interpretation** - the spec allowed more than one reading
- **Bug** - one of the programs was wrong
- **Process** - the code was right, the way it was run or compared was not

---

## Summary

SAS is the production program, R the independent QC program written from the spec. Outputs are compared with {diffdf} (SDTM/ADaM by key, TLFs cell by cell). Key results are also checked against the CSR.

| Layer | Compared | Result |
|---|---|---|
| SDTM | 12 domains | Match |
| ADaM | 10 datasets | Match |
| TLF | 5 displays | Match, key results equal the CSR |

### All findings

| # | Step | Finding | Cause | Wrong program | Found by |
|---|---|---|---|---|---|
| 1 | 1-5 | EPOCH: blank string vs missing | Language | R | SAS vs R comparison |
| 2 | 1-5 | DSSEQ order of same-day records | Interpretation | Spec | SAS vs R comparison |
| 3 | 1-5b | Early termination visit flagged as telephone call | Bug | SAS | Code review while writing R |
| 4 | 1-5b | Lookup not sorted before merge in a macro | Bug | SAS | SAS log (run error) |
| 5 | 1-5b | Blank removed from VSTPTREF by `cats()` | Language | SAS | SAS vs R comparison |
| 6 | 1-5b | Compared against an old output file | Process | - | SAS vs R comparison |
| 7 | 1-8 | ACTARM for subjects who stopped during titration | Interpretation | Spec (both) | Check against the CSR |
| 8 | 1-9 | STUDYID lost in a one-to-many merge | Bug | SAS | SAS vs R comparison |
| 9 | 1-9 | Tie in the first dermatologic event | Language | R | {admiral} warning |
| 10 | 1-11 | SOC and PT names truncated at 40 characters | Bug | SAS | SAS vs R comparison |
| 11 | 1-11 | Formatted strata used as column names | Bug | SAS | SAS log (run error) |
| 12 | 1-11 | Kaplan-Meier columns swapped (stratum order) | Bug | SAS | SAS vs R comparison |
| 13 | 1-11 | WHERE= on a renamed variable dropped the ANCOVA rows | Bug | SAS | SAS vs R comparison |
| 14 | 1-13 | `_SAME_` used in a `value` format, LB came out empty | Bug | SAS | SAS log (run error) |
| 15 | 1-13 | Lower limit 5.4E-79 instead of 0, R2A1LO = Inf | Bug | Raw data | P21 (AD0133C) |
| 16 | 1-13 | ADURU `DAY`, CT value is `DAYS` | Bug | Both | P21 with define.xml (CT2002) |
| 17 | 1-14 | ADLBC drops HBA1CHGB; spec method and codelist did not say so | Interpretation | Spec | Rebuild from the spec |
| 18 | 1-14 | ADQSCIBC has LOCF records; spec LOCF method named ACTOT only | Interpretation | Spec | Rebuild from the spec |
| 19 | 1-14 | ADQSADAS drops NOT DONE item records; not in the spec | Interpretation | Spec | Rebuild from the spec |
| 20 | 1-15 | QSSCAT values for MMSE not listed in the spec | Interpretation | Spec | Rebuild from the spec |
| 21 | 1-15 | DS treatment record visit: matched by page, spec did not say (one ET page date differs from the DS date) | Interpretation | Spec | Rebuild from the spec |
| 22 | 1-15 | COM.RFXENDTC said 2 subjects have no final dose date; there are 6 | Bug | Spec | Rebuild from the spec |
| 23 | 1-16 | Spec metadata differs from SDTMIG 3.4 (codelists, Mandatory, roles, 2 labels) | Bug | Spec | Spec vs IG metadata |
| 24 | 1-16 | Expected SDTM variables left out (ACTARMUD, AEACN, AE MedDRA codes, SVOCCUR) | Bug | Spec | Spec vs IG metadata |
| 25 | 1-16 | ADAE without AESTDTC/AEENDTC; P21-REVIEW called all 8 AD0047 MedDRA codes | Bug | Spec, docs | Spec vs IG metadata |
| 26 | 1-16 | ADSL keeps screen failures; SAP 6 says analysis datasets do not | Interpretation | Spec | Spec vs SAP |

| Found by | Findings |
|---|---|
| SAS vs R comparison | 8 (1, 2, 5, 6, 8, 10, 12, 13) |
| Check against the CSR | 1 (7) |
| Logs, warnings, code review | 5 (3, 4, 9, 11, 14) |
| P21 | 2 (15, 16) |
| Rebuild from the spec | 6 (17-22) |
| Spec review against IG, CT, SAP, CRF | 4 (23-26) |

Four SAS bugs (8, 10, 12, 13) gave no error or warning and were only visible in the comparison. Finding 7 was in the spec, so both programs agreed; only the CSR check found it.

---

## 1-5 SDTM: SAS vs R cross-language comparison

| | |
|---|---|
| Date | 2026-09-30 |
| Production | `sas/sdtm/dm.sas`, `ae.sas`, `ds.sas` -> `data/derived/sdtm/` |
| Independent | `r/sdtm/dm.R`, `ae.R`, `ds.R` ({sdtm.oak}) -> `data/derived/sdtm-r/` |
| Method | `r/sdtm/compare.R` - {diffdf} by key, report in `output/validation/sdtm-r-vs-sas.txt` |

### First run

| Domain | Result |
|---|---|
| DM | Match |
| AE | Match |
| DS | 1120 vs 1120 rows. Differences in DSSCAT (434), EPOCH (57), and 2 each in DSTERM, DSDECOD, DSCAT, VISITNUM, VISIT, DSSTDTC |
| SUPPDS | 2 records with a different IDVARVAL |
| RELREC | 65 DS-side records with a different IDVARVAL |

### Finding 1 - EPOCH: blank vs missing (Language / Bug in R)

- **What:** 55 DS records had EPOCH = FOLLOW-UP in R and SCREENING in SAS. All belonged to subjects with a blank RFXSTDTC or RFXENDTC.
- **Why:** `ds.R` reads DM back from the XPT file. `haven::read_xpt()` returns blank character values as `""`, not `NA`. The EPOCH rule tests `is.na(RFXSTDTC)`, so `""` fell through to the last branch. SAS treats a blank character value as missing, so the SAS program was not affected.
- **Fix:** Added `read_sdtm()` to `r/sdtm/setup.R`. It converts `""` to `NA` on read. `ae.R` and `ds.R` now use it.
- **Lesson:** When R reads SAS data, set blank strings to `NA` before any missing-value logic.

### Finding 2 - DSSEQ order (Interpretation)

All remaining DS differences, and every SUPPDS and RELREC difference, came from DSSEQ. The values were the same, but records were numbered in a different order. SUPPDS and RELREC point to DS through DSSEQ, so they changed as well.

The spec said: *"Sort by USUBJID, DSSTDTC, DSCAT (PROTOCOL MILESTONE first), DSSCAT."* The two programs read this in two different ways:

| Case | SAS | R |
|---|---|---|
| STUDY TREATMENT and STUDY PARTICIPATION on the same day (217 subjects) | Treatment first (`descending dsscat`) | Participation first (alphabetical DSSCAT, as literally written) |
| 01-705-1382: randomized and discontinued on the same day | Compared the date part only -> RANDOMIZED first | Compared the full DSSTDTC string: `2013-05-13` sorts before `2013-05-13T16:40:09` -> discontinuation first |

- **Root cause:** Sorting by date needs a tie-break rule for same-day records, and the spec did not fully define one. The final DS data has **245 same-day record pairs**, so this affects most subjects.
- **First attempt:** Kept the date sort and added explicit rank variables to the R program. This matched SAS, but it still depended on the date and on how partial dates or datetimes compare.
- **Resolution:** Redesigned MT.DSSEQ so it does not use dates. Each record type gets a fixed position that follows the protocol flow:

  | Order | DSCAT / DSSCAT | Record |
  |---|---|---|
  | 1 | PROTOCOL MILESTONE | INFORMED CONSENT OBTAINED |
  | 2 | PROTOCOL MILESTONE | RANDOMIZED |
  | 3 | DISPOSITION EVENT / STUDY TREATMENT | End of treatment |
  | 4 | DISPOSITION EVENT / STUDY PARTICIPATION | End of study (includes SCREEN FAILURE) |

  Each type occurs at most once per subject, so no tie-break is needed. The DS key variables became `STUDYID, USUBJID, DSSEQ`.
- **Changes:** Spec (Methods MT.DSSEQ, Datasets key variables), `sas/sdtm/ds.sas` (`_ord`), `r/sdtm/ds.R` (`ds_ord`). The SAS program was re-run.
- **Check:** In both outputs, DSSEQ order never runs backwards in date (0 records with an earlier date than the record before).
- **Lesson:** A --SEQ rule that depends on dates needs a complete tie-break. When the record types have a natural order, a fixed rank is simpler and can't be misread.

### Final result

| Domain | Rows | Result |
|---|---|---|
| DM | 306 | Match |
| AE | 1190 | Match |
| DS | 1120 | Match |
| SUPPDS | 3 | Match |
| RELREC | 190 | Match |

---

## 1-5b SDTM: SV, EX, MH, VS, QS, LB

| | |
|---|---|
| Date | 2026-09-30 |
| Production | `sas/sdtm/sv.sas`, `ex.sas`, `mh.sas`, `vs.sas`, `qs.sas`, `lb.sas` |
| Independent | `r/sdtm/sv.R`, `ex.R`, `mh.R`, `vs.R`, `qs.R`, `lb.R` |
| Method | `r/sdtm/compare.R` - {diffdf} by key, report in `output/validation/sdtm-r-vs-sas.txt` |

The R programs follow the spec and the raw data, and were written after the SAS programs had run on the server, so this comparison checks the implementation rather than the spec interpretation. Before comparing with SAS, row counts were checked against the SAS log (all equal), and EX, LB, MH, VS and QS were reconciled against the CDISC Pilot SDTM that the raw data were built from.

### Finding 1 - TELEPHONE CALL flag on early termination visits (Bug in SAS)

- **What:** Found while writing `sv.R`, before any comparison. `sv.sas` set `SVCNTMOD = 'TELEPHONE CALL'` when the folder name ends in `T`. The early termination folder is `ET`, so 143 ET visits would have been flagged as telephone visits.
- **Fix:** Match the telephone folders explicitly (`V8T` to `V11T`) with a regular expression. The same flag also drives the `.5` VISITNUM rule.
- **Lesson:** Test a pattern against every folder name in the data, not only the ones it is meant for.

### Finding 2 - Macro sort error in the SAS flag macro (Bug in SAS, found at run time)

- **What:** The first server run of `vs.sas` stopped with `BY variables not properly sorted on data set WORK._LOBX`, which also left `VSLOBXFL` undefined.
- **Why:** The `%lobxfl` macro merges the last pre-dose record back onto the data by row number, but the lookup was still sorted by test and date.
- **Fix:** Sort the lookup by row number before the merge. `qs.sas` and `lb.sas` use the same macro.

### First comparison

| Domain | Result |
|---|---|
| SV, EX, MH, QS, LB | Match |
| AE | 5 differences in EPOCH |
| VS | 24,624 differences in VSTPTREF |

### Finding 3 - VSTPTREF without a blank (Language)

- **What:** SAS gave `PATIENTSUPINE`, R gave `PATIENT SUPINE`. No other VS variable differed.
- **Why:** `cats()` removes leading and trailing blanks from every argument, so the blank in `'PATIENT '` was lost. R's `paste()` keeps it.
- **Fix:** `catx(' ', 'PATIENT', vspos)` in `vs.sas`.

### Finding 4 - AE compared against an old file (Process)

- **What:** AE EPOCH was FOLLOW-UP in SAS and TREATMENT in R for 5 records of two subjects (705-1031, 705-1303). Both subjects have no last dose date.
- **Why:** The SAS `ae.xpt` in the repository was from the previous day and had not been copied after the last run. Since then the last dose date was taken from the Date of Final Dose page instead of the previous dosing interval, so it is blank for these subjects and the EPOCH rule gives TREATMENT.
- **Fix:** No code change. Copied the new `ae.xpt` and compared again.
- **Lesson:** Check the file dates of the outputs before investigating a difference.

### Reconciliation with the Pilot SDTM

| Domain | Result |
|---|---|
| EX | 591 of 591 records equal in dose, end date and treatment |
| LB | No difference in result, standard result, reference range or flag for 57,744 matched results. The rest differ only in the test code: `BUN` and `HBA1C` were changed to `UREAN` and `HBA1CHGB` (current CT) |
| MH | Same record counts per category (706 historical, 254 primary, 858 pre-existing) |
| VS | Only the planted issues differ: one temperature without a unit (P7) and one swapped systolic/diastolic pair (P8). Units follow CT (`beats/min`, `in`) |
| QS | 592 records not in the Pilot: 562 CIBIC+ records renamed to ADCS-CGIC, 29 ADAS-Cog items left blank by the site (`NOT DONE`), 1 page not done (`QSALL`) |

### Final result

| Domain | Rows | Result |
|---|---|---|
| DM | 306 | Match |
| AE | 1190 | Match |
| DS | 1120 | Match |
| SUPPDS | 3 | Match |
| RELREC | 190 | Match |
| SV | 3559 | Match |
| EX | 591 | Match |
| MH | 1818 | Match |
| SC | 306 | Match (added 2026-10-01) |
| VS | 29648 | Match |
| QS | 13525 | Match |
| LB | 59580 | Match |

---

## 1-8 ADaM: results checked against the CSR

| | |
|---|---|
| Date | 2026-10-01 |
| Production | `sas/adam/*.sas` -> `data/derived/adam/` |
| Method | Record and flag counts checked against an independent Python calculation; key results checked against the CSR tables |

| CSR table | CSR | ADaM |
|---|---|---|
| 14-3.01 ADAS-Cog (11) Week 24 LOCF: n | 79 / 81 / 74 | 79 / 81 / 74 |
| 14-3.01 Baseline mean | 24.1 / 24.4 / 21.3 | 24.1 / 24.4 / 21.3 |
| 14-3.01 Change from baseline mean | 2.5 / 2.0 / 1.5 | 2.5 / 2.0 / 1.5 |
| 14-3.02 CIBIC+ Week 24 mean | 4.3 / 4.2 / 4.3 | 4.3 / 4.2 / 4.3 |
| 14-5.01 Subjects with TEAE [events] | 65 [281] / 77 [412] / 76 [433] | 65 [281] / 77 [411] / 76 [433] |

The one TEAE event less in the low dose group is the duplicate AE row planted in the raw data (P1, 01-701-1115), removed in SDTM.

### Finding 1 - ACTARM for subjects who stopped during titration (Interpretation)

- **What:** Safety population by actual treatment was 86 / 96 / 72. The CSR has 86 / 84 / 84.
- **Why:** The SDTM DM rule set ACTARM = Xanomeline Low Dose for 12 high-dose subjects who never received the 81 mg dose. The high-dose arm starts with 2 weeks of 54 mg (titration, see TA), and these subjects stopped within those 2 weeks. They followed the high-dose arm path, so their actual arm is High Dose.
- **Fix:** ACTARM = ARM for every treated subject (`dm.sas`, `dm.R`, spec `MT.ACTARM`, SDTM Open Issue). DM and all ADaM datasets rerun.
- **Lesson:** Actual arm follows the arm path in the trial design, not the dose received at one point. Checking derived counts against the CSR found an error that SAS vs R double programming could not, because both programs used the same rule.

---

## 1-9 ADaM: SAS vs R cross-language comparison

| | |
|---|---|
| Date | 2026-10-01 |
| Production | `sas/adam/*.sas` -> `data/derived/adam/` |
| Independent | `r/adam/*.R` ({admiral} 1.5.0) -> `data/derived/adam-r/` |
| Method | `r/adam/compare.R` - {diffdf} by key, report in `output/validation/adam-r-vs-sas.txt` |

### First run

| Dataset | Result |
|---|---|
| ADSL | Values match; date variables had format `DATE` in R and `DATE9.` in SAS |
| ADAE, ADMH, ADVS, ADLBC, ADLBH, ADLBHY, ADTTE, ADQSCIBC | Match |
| ADQSADAS | STUDYID blank in SAS for 726 of 980 ACTOT records |

### Finding 1 - STUDYID lost in a one-to-many merge (Bug in SAS)

- **What:** In the SAS ADQSADAS, STUDYID was blank on 726 total-score (ACTOT) records. Only the first ACTOT record of each subject had a value.
- **Why:** The total-score records are built without STUDYID; the item records still had it from QS. Stacked together, the ACTOT rows had a blank STUDYID. `%addadsl` then merged ADSL (which also has STUDYID) one-to-many by USUBJID. In a SAS merge, the ADSL value is read only once per subject; on the next records the blank value from the analysis data overwrites it. R joins by key and takes STUDYID from ADSL on every row, so R was right.
- **Fix:** `adqsadas.sas` drops STUDYID from the item records before the merge, so every record gets it from ADSL.
- **Lesson:** In a one-to-many SAS merge, a variable that exists in both datasets keeps the value of the "many" side after the first record. Drop overlapping variables before merging.

### Finding 2 - ties in the first dermatologic event (Language)

- **What:** No difference in the output, but {admiral} warned that ADAE has several records with the same USUBJID and ASTDT. 90 subjects have more than one dermatologic event on the date of their first one.
- **Why:** `derive_param_tte()` picks one record per subject by date only. With ties, which AESEQ goes into SRCSEQ is not guaranteed. SAS sorts by ASTDT and AESEQ, so it always takes the lowest AESEQ. The R result matched by chance.
- **Fix:** `adtte.R` keeps only the first event per subject (ASTDT, then AESEQ) before `derive_param_tte()`.
- **Lesson:** A match today is not proof; a warning about ties means the result can change. Make every "first record" rule fully ordered.

### Final result

| Dataset | Rows | Result |
|---|---|---|
| ADSL | 306 | Match |
| ADAE | 1190 | Match |
| ADMH | 1818 | Match |
| ADVS | 29634 | Match |
| ADLBC | 32734 | Match (ADLB is split into ADLBC/ADLBH as in the CDISC Pilot; a single ADLB is also valid per ADaM IG) |
| ADLBH | 21919 | Match |
| ADLBHY | 5294 | Match |
| ADTTE | 508 | Match |
| ADQSADAS | 9943 | Match (after Finding 1 fix) |
| ADQSCIBC | 726 | Match |

---

## 1-11 TLF: SAS vs R cell-by-cell comparison

| | |
|---|---|
| Date | 2026-10-02 |
| Production | `sas/tlf/*.sas` -> RTF + displayed cells as CSV in `output/tlf/sas/` |
| Independent | `r/tlf/*.R` ({rtables}, emmeans, survival) -> text, PNG + CSV in `output/tlf/r/` |
| Method | `r/tlf/compare.R` - {diffdf} on the displayed text of every cell, report in `output/validation/tlf-r-vs-sas.txt` |

The R results were first checked against the CSR: Table 14-3.01 (ANCOVA dose-response p = 0.245, LS mean differences, 95% CIs) and the Fisher p-values of Table 14-5.01 are the same as published.

### First run

| Display | Result |
|---|---|
| 14-1.01 Populations | Match |
| 14-2.01 Demographics | Match |
| 14-3.01 ADAS-Cog Week 24 | Match, including ANCOVA p-values and LS means |
| 14-5.01 TEAE | All counts and p-values match; 8 labels differ |
| Figure 14-1 statistics | SAS program stopped with an error |

### Finding 1 - truncated SOC and PT names (Bug in SAS)

- **What:** 8 SOC and PT names were cut at 40 characters in the SAS table, e.g. `INJURY, POISONING AND PROCEDURAL COMPLIC`.
- **Why:** The row label was declared `length label $40`. The longest SOC in ADAE has 67 characters. SAS truncates without a message; R strings have no fixed length.
- **Fix:** Row labels are `$200` in all TLF programs.
- **Lesson:** Check the longest value before choosing a length; a silent truncation only shows up when someone reads the text.

### Finding 2 - formatted strata as column names (Bug in SAS)

- **What:** `f_14_1.sas` stopped: `Variable c1 is not on file`.
- **Why:** The ODS output tables of PROC LIFETEST keep the format on the strata variable, so PROC TRANSPOSE named the columns from the formatted values (Placebo ...) instead of 1-3. The overall row of CensoredSummary has no stratum and gave the "missing ID values" warning.
- **Fix:** The column number is taken from `STRATUM`, and the overall row is removed.

### Finding 3 - Kaplan-Meier columns swapped (Bug in SAS)

- **What:** After Finding 2 was fixed, the Low Dose and High Dose columns of the Figure 14-1 statistics were swapped in SAS (events 61 / 62 instead of 62 / 61).
- **Why:** PROC LIFETEST numbers STRATUM in the sorted order of the formatted values: Placebo, Xanomeline High Dose, Xanomeline Low Dose. STRATUM 2 is High Dose, not Low Dose.
- **Fix:** The column is taken from the treatment name (`VVALUE(col)`), not from STRATUM.
- **Lesson:** A stratum or class number is an order, not an identity. Map columns by name.

### Log clean-up

- Table 14-3.01: `Multiple lengths were specified for the variable PARAMETER` - the dose-response and the contrast tables both have PARAMETER; it is renamed in one of them. The first attempt kept the old name in WHERE=, which SAS applies after RENAME=; the step failed and the inference rows disappeared. Caught by the comparison (12 rows in SAS vs 19 in R).
- Figure 14-1: `Missing values were generated` - `%f` computed ROUND on a missing confidence limit before IFC picked the blank; the value is now replaced by 0 before rounding.

### Result

| Display | Rows | Result |
|---|---|---|
| 14-1.01 Populations | 6 | Match |
| 14-2.01 Demographics | 68 | Match |
| 14-3.01 ADAS-Cog Week 24 | 19 | Match |
| 14-5.01 TEAE | 254 | Match (after Finding 1) |
| Figure 14-1 statistics | 10 | Match (after Finding 3) |

---

## 1-13 SDTM: P21 fixes

P21 found lab-only unscheduled visits missing from SV and non-CT standard units in LB. Both were fixed in `sv.sas`/`sv.R` and `lb.sas`/`lb.R`.

### Finding 14 - `_SAME_` in a value format (Bug in SAS)

`other = _same_` is valid only in an `invalue`. In `proc format; value $stresu` it is a syntax error, so the format was not created and the LB step produced 0 rows. SDTM.LB was not replaced, so the old data set was exported again without the new unit fix. Fixed with `other = [$20.]`. Found in the SAS log; the R version was unaffected.

### Finding 15 - Zero stored as 5.4E-79 (Bug in raw data)

The Pilot writes a lower limit of 0 as 5.39761E-79 for BASO and EOS. It was copied into `raw/lab_results.csv`, so ADLBH had R2A1LO = Inf for 3,566 records. SAS and R both carried it through, so the comparison could not see it; P21 did (AD0133C, 3,616). Fixed in `python/generate_raw.py`, CSV regenerated, SDTM LB and ADaM ADLBC/ADLBH rerun.

### Finding 16 - ADURU not a CT value (Bug in both programs)

`ADURU` was `DAY`; the Unit codelist submission value is `DAYS`. SAS and R agreed, so the comparison could not see it. P21 flagged it once define.xml was checked against the data (717 records). Fixed in `adae.sas` and `adae.R`, ADAE rerun.

The same run found only spec gaps (unit terms, trial design domains, data types, one codelist link), fixed in the specs. See `docs/P21-REVIEW.md`.

### Result

SDTM 12 domains and ADaM 10 datasets match again (SAS vs R). P21 SDTM warnings went from 69,554 to 55,033 (SD0065 gone); ADaM 5,152 to 1,536. define.xml built and checked against the data. See `docs/P21-REVIEW.md`.

---

## 1-14 ADaM: rebuild from the spec and check against the Pilot

Each ADaM dataset was rebuilt from SDTM a third time, from the spec text only, and compared to the production datasets. The production datasets were then compared to the original Pilot ADaM datasets.

### Rebuild from the spec

| Dataset | Rows | Result |
|---|---|---|
| ADSL | 306 | 50 of 50 variables match |
| ADAE | 1,190 | 50 of 50 match |
| ADTTE | 508 | 22 of 22 match |
| ADMH | 1,818 | 20 of 20 match |
| ADVS | 29,634 | 32 of 32 match |
| ADLBC, ADLBH | 32,734, 21,919 | 41 of 41 match |
| ADLBHY | 5,294 | 25 of 25 match |
| ADQSADAS, ADQSCIBC | 9,943, 726 | 34 of 34, 31 of 31 match |

Three differences in row counts came from the spec, not the programs. SAS and R agreed with each other in all three, and the Pilot does the same:

- 17: both programs drop HBA1CHGB (8 records) from ADLBC, but the method did not say so and the PARAMC codelist listed it.
- 18: ADQSCIBC has 164 LOCF records, but MT.ADQS.LOCF named ACTOT only.
- 19: ADQSADAS drops item records with no result (24, QSSTAT = NOT DONE); the method did not say so.

Fixed in the spec, define.xml rebuilt. P21 ADaM unchanged (1,536 warnings).

### Check against the Pilot ADaM

| Dataset | Result |
|---|---|
| ADSL (254 subjects) | Population, completer and treatment flags, dates and CUMDOSE equal. Differences below |
| ADAE (1,190 records, matched on subject, term and order) | Coding, severity, seriousness, relationship and end dates equal |
| ADQSADAS, Week 8/16/24 ACTOT (702 records) | AVAL, CHG and DTYPE equal. The Pilot has 60 more LOCF records (EFFFL = N subjects, see Open Issue 16) |
| ADQSCIBC, analysis records (701) | AVAL and DTYPE equal |

Expected differences: the Pilot stores BMIBL, HEIGHTBL, WEIGHTBL and DURDIS rounded to 1 decimal; RACE for one subject (COM.RACE); TRTEMFL N vs null; year-only AE start dates imputed here, missing in the Pilot; LOCF ADT; lab and vital sign structure (the Pilot adds End of Treatment records and uses N/H/L).

Differences where P1 follows the spec or the CSR and the Pilot does not:

- 01-701-1415 BMI 24.96 and 01-710-1183 disease duration 11.99 months. The Pilot groups on the rounded value (25-<30, >=12); P1 groups on the value (<25, <12).
- 01-702-1082 has no baseline weight. The Pilot sets BMIBLGR1 to `<25` (missing sorts lowest in SAS); P1 leaves it null.
- CQ01NAM: the Pilot ADAE also flags DERMATITIS ATOPIC, PHARYNGEAL ERYTHEMA and RASH PAPULAR (5 records), which are not in CSR Table 12-2. P1 uses the 32 CSR terms.
- TTDE censoring date for 13 subjects without a dermatologic event: the Pilot uses RFENDTC (here the date treatment stopped), P1 uses EOSDT as the spec says. 12 of them attended the retrieval visit after stopping treatment. For 01-710-1083 (died 2013-08-02) P1 uses the death date; the Pilot uses 2013-08-03. That subject's Week 2 visit is dated 2013-08-03 in the Pilot SDTM and carried into the raw data; kept as collected.

---

## 1-15 SDTM: rebuild from raw and check against the Pilot

Each SDTM domain was rebuilt a third time from `raw/`, from the spec text only, and compared to the production datasets.

| Domain | Rows | Result |
|---|---|---|
| DM | 306 | 26 of 26 variables match |
| SV | 3,566 | 11 of 11 match (incl. 7 lab-only unscheduled visits) |
| DS, SUPPDS, RELREC | 1,120, 3, 190 | 11, 8, 4 of the same match |
| EX | 591 | 16 of 16 match |
| AE | 1,190 | 27 of 27 match |
| MH | 1,818 | 17 of 17 match |
| VS | 29,648 | 23 of 23 match |
| QS | 13,525 | 19 of 19 match |
| SC | 306 | 15 of 15 match |
| LB | 59,580 | 23 of 23 match |

No program errors. Three spec text gaps (20-22) fixed in the spec and define.xml; data unchanged, P21 SDTM unchanged (55,002 warnings).

DM, AE, DS and SV were also compared to the Pilot SDTM (EX, LB, MH, VS and QS are in 1-5b):

| Domain | Result |
|---|---|
| DM | Dates, age, sex, ethnicity and death equal. Differences: screen-failure ARM null (SDTMIG 3.4), ACTARM (finding 7), RACE for 2 subjects (COM.RACE), RFICDTC (null in the Pilot), RFPENDTC (own rule; no SDTM date is after it), RFXENDTC null for 4 subjects whose final dose page is blank |
| AE | 1,190 records matched on subject, term and start date; coding, severity, seriousness flags and dates equal. The Pilot has one more record (the planted duplicate). 01-716-1063 HYPERHIDROSIS starts on the first dose day: AESTDY = 1 here, 366 in the Pilot |
| DS | Treatment disposition for 254 subjects: date and visit equal; PROTOCOL VIOLATION is PROTOCOL DEVIATION in current CT |
| SV | All 3,467 Pilot visit dates are present. 7 more here are lab-only unscheduled visits. Unscheduled and telephone visits are numbered differently (telephone visits are 8.5-11.5 here) |

01-710-1083 died on 2013-08-02; the Early Termination page is dated 2013-08-03 in the source. Kept as collected; a site query in practice.

---

## 1-16 Spec review against SDTMIG, ADaMIG, CT, SAP and CRF

The rebuilds in 1-14 and 1-15 test the programs against the spec. This step tests the spec itself.

| Check | Source | Result |
|---|---|---|
| Variables, labels, roles, codelists, core | SDTMIG 3.4 / ADaMIG 1.3 metadata (P21 FDA 2508.1) | Findings 23-25 |
| Codelist terms and NCI codes | CDISC CT 2026-03-27 (2025-09-26 for RACE, ETHNIC) | All terms and codes correct; terms outside CT only in extensible codelists, already in P21-REVIEW |
| Key variables | Datasets sheet | Unique in all 27 datasets |
| CRF code lists | Blank CRF p7, p106, p121-123, p139 | Origin, AE severity, serious codes, relationship and disposition reasons match the spec |
| Derivations | SAP sections 6-11 and Appendix 1 | Populations, site pooling, windows, LOCF, ADAS-Cog proration, lab categories, Hy's law, TEAE, baseline visits agree, with the notes below |

Fixed in the spec (no data change, P21 unchanged):

- 23: VSORRESU/VSSTRESU now use VSRESU (C66770), MHSEV uses SEVRS, TI IECAT and TS TSPARMCD/TSPARM/TSVCDREF have codelists; Mandatory = Yes for always populated Required variables (trial design, ADAE coding and start date); roles of EXDOSFRQ, SVPRESP, ETCD, TV ARMCD; labels of IETESTCD and TSVALNF (also in `python/trial_design.py`).
- SAP notes added to the spec: EFFFL does not test dosing separately (all ITT subjects dosed); windows use ADY as the Pilot does, a literal SAP 8.2 reading moves 3 ADAS-Cog records; TEAE "worsened after first dose" cannot occur in this CRF (no pre-existing condition re-recorded after dosing).

Open, need a SAS rerun (Open Issues in the specs):

- 24: Expected variables are included even when not collected. DM ACTARMUD, AE AEACN and MedDRA codes, SV SVOCCUR are missing (P21 SD0057).
- 25: ADAE should carry AESTDTC and AEENDTC. P21-REVIEW corrected.
- 26: ADSL has all 306 screened subjects; the SAP keeps screen failures out of analysis datasets. Either record it as a deviation or drop them from ADSL and rerun Table 14-1.01.
- SAP 8.1 washout flag for labs after the last dose: washout period not defined, not derived.

