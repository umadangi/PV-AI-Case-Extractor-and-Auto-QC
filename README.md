# Pharmacovigilance AI Case Extractor & Auto-QC Pipeline

An automated Python workflow built using **Google Gemini API** and **Pandas** to streamline Pharmacovigilance (PV) case processing and quality control.

## Key Features
- **Automated Entity Extraction:** Extracts structured fields (Patient Age/Sex, Drug Name, Dose, Route, Adverse Event) from unstructured medical narratives.
- **Auto-QC Comparison:** Compares source text against auto-filled database entries to flag correct fields, required edits (wrong dose/event/seriousness), and missing details.
- **Batch Processing & Reporting:** Processes multiple cases into a clean Pandas DataFrame and exports directly to a structured CSV/Excel report.

## Tech Stack
- Python (Google Colab)
- Google Gemini API (`google-genai`)
- Pandas & JSON
