# From Plist to Timeline

M.S. Cyber Security capstone project, Pace University, presented December 17, 2026.

Team: Gold Pius-Kiate, Rutendo Kunje, and Amon Chikohora.

## What we built

A hash verified forensic parser that turns an Apple identity services cache file into a review ready timeline. The tool reads the file, checks the file hash so the evidence is not changed, and lays the entries out in time order for examiner review.

## Test case

On a test iPhone 16e running iOS 18.7.1, we found 28 entries with no missing LookupDate values, covering October 23, 2025 to May 14, 2026. Existing guidance suggests this cache is empty on newer iOS versions. In our test it was still populated, and examiners should not skip it. A lookup entry does not by itself prove a message was sent.

## My contribution

Gold Pius-Kiate: literature review and artifact specification, XLSX report output, and presentation of the test case, findings, and verification.

## Contents

- Capstone_Presentation.pptx, final presentation deck
- From_Plist_to_Timeline.docx, project document
- presentation photos and team photo

Final report and code updates to follow.
