Keeping track of assumptions being made, discussions being had.

# Vulnerabilities

## Assumptions to make the UI function correctly
* Any vulnerability must have 2 matching discovery occurrences in order to show correctly in the UI
  * Start scan - `analysisStatus: "SCANNING"`
  * End scan - `analysisStatus: "FINISHED_SUCCESS"`
* Only vulnerability scans will produce discovery occurrences.
* If there are multiple scans on an occurrence, the scans must be run one after the other.
  * Scan start and end times are being determined by picking a scan start and finding the closest scan end.
* Each vulnerability reported will only have one `packageIssue`.
* Severity shown in the UI is based off of `effectiveSeverity`; currently nothing is being done with `severity` because none of the test occurrences I have use the `severity` property.
* `effectiveSeverity` must be one of the following: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`, or `SEVERITY_UNSPECIFIED`.


## Problems to solve
* If discovery occurrences are used for anything other than vulnerability scans, we need a way to tie the discovery occurrences back to the resulting vulnerabilities.
  * Some discussion has been had around using notes that specify the tool doing the scan and an identifier for the scan itself
* Multiple scans running at the same time
  * If multiple scans are run at the same time, there is no way to tie the vulnerabilities to the scan start/end.
    * Current functionality: Scan A starts, Scan B starts. Whatever scan ends first, those vulnerabilities and scan end times will be tied back to _both_ Scan A and Scan B.
  * If two scans end at the same time, all vulnerabilities for the two scans will show under each scan because the vulnerabilities are being matched by their `createTime`.




