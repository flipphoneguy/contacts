# Contact Tool

A robust Python script to extract, merge, and clean up contact lists. It handles the messy conversion between Android database files and VCF formats while safely removing duplicates.

### Features

* **Android DB Extraction:** Extracts contacts directly from `contacts2.db` (including middle names, photos, and addresses).
* **Safe Deduplication:** Removes **exact** duplicates only. It will not merge contacts that look similar but have different data, ensuring no data loss.
* **Fixes Encodings:** Automatically repairs broken characters (quoted-printable) and encoding issues common in older exports.
* **Standardization:** Converts all inputs into a clean, modern VCF 3.0 (UTF-8) format.
* **US Number Fix:** Optional flag to automatically add `+1` to 10-digit US phone numbers.

### Usage

Requires Python 3. No external libraries needed.

**1. Extract from an Android Database**
Extracts contacts and saves them to `contacts2_clean.vcf`.
```bash
python script.py contacts2.db
```

**2. Merge multiple files**
Combines a database and an old VCF file into one new file.
```bash
python script.py contacts2.db old_backup.vcf -o combined.vcf
```

**3. Fix US numbers and show deleted duplicates**
Adds `+1` to local US numbers and prints a list of every contact that was removed as a duplicate.
```bash
python script.py contacts.vcf -c -v
```

### Options

* `-o filename.vcf`: Specify a custom output filename.
* `-c` / `--add-us-code`: Adds `+1` to 10-digit numbers that don't have a country code.
* `-v` / `--verbose`: Prints the names of all duplicate contacts removed during processing.
