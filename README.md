# Done Once

Hands-on files for the Done Once automation tutorials.

## Video 4 · Duplicate Customer Records → One Clean List

Priya appears in three customer files. Should she get three invitations? Follow the source rows, combine the confirmed matches and keep uncertain cases for a person to review.

**[Download the practice kit](https://github.com/DoneOonce/done-once-automation/raw/main/video-04-practice-kit.zip)** · **[Download the separate validation pack](https://github.com/DoneOonce/done-once-automation/raw/main/video-04-validation.zip)**

### Follow along on Windows

1. Extract the practice kit and read `README.txt`. The recorded setup uses the Windows Python launcher, Python 3.10 and openpyxl 3.1.5.
2. Review `clean_customers.py`. Open PowerShell in the folder containing that script, next to `customer-files`.
3. Run `py -3.10 clean_customers.py` and inspect the four files in `clean-output`.
4. Save a copy of the results outside the input folder. Each run replaces the outputs. Copy `extras/partner-leads.csv` into `customer-files` and repeat the command.
5. Extract the validation pack separately and follow its README to check the results. Keep the answer key outside the input folder.

### Check your counts

| Input files | Input rows | Clean records | Extra rows merged | Rows held for review |
|---|---:|---:|---:|---:|
| Original three | 45 | 11 | 10 | 24 |
| With partner leads | 53 | 16 | 13 | 24 |

Both runs have eight review groups. The extra rows merged include two exact repeats. Running the four-file example again produced four byte-identical outputs.

### Where the files came from

Claude Code generated the original three synthetic inputs. To try that step, send the full text of `prompt.txt` once in a separate empty practice folder. Your generated files may differ. Use the supplied files to reproduce the numbers above.

Python created the partner example and handled cleanup and independent validation. All data is fictional. The cleaner expects these specific headings and phone conventions. Use only the training files for this exercise.
