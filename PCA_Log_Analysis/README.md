# PCA Log Analysis: HTB Sherlock "Assistant"
 
Timeline analysis of Windows Program Compatibility Assistant (PCA) logs.
Full details are in the log analysis report in this folder.
 
## Skills practised
- Windows PCA artifact analysis
- Timeline building across multiple sources
- Telling observed facts apart from inferences
- Documenting findings and mistakes
 
## Findings (2026-04-08, UTC)
- **Data collection start:** 11:37:07 (7-Zip File Manager)
- **Collection duration (estimate):** 175.443 seconds
- **Likely transfer tool:** rclone (exfiltration not confirmed)
- **Likely anti-forensics tool:** Eraser (deletion not confirmed)
 
## Key learnings
- `PcaAppLaunchDic.txt` shows the last recorded launch for each path.
- `PcaGeneralDb0.txt` adds program details and compatibility events.
- Installing a tool is different from using it.
- Search every source for the same program before calculating durations.
- PCA logs alone cannot prove data was stolen or deleted.
 
