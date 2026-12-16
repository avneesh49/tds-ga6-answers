This report extracts daily revenue data from a confidential revenue observatory chart.

The chart displays revenue values for 12 date codes (D01 to D12).

Extraction was done by analyzing the inline JavaScript on the chart page to find the exact revenue values encoded as a bucket number multiplied by 1000.

The assignment ID and revenue values were saved in report.json, with date codes mapped to whole-dollar integers.

The extraction steps are documented in extract.txt.