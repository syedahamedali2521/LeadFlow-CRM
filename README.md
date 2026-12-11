# LeadFlow – Personal BDA CRM

A local-first lead manager for importing Excel/CSV student lists, recording call outcomes, setting follow-ups, and exporting updated records.

## Run on Windows
1. Install Node.js LTS from https://nodejs.org/ if it is not already installed.
2. Extract this ZIP file.
3. Open PowerShell in the extracted `LeadFlow` folder.
4. Run:

```powershell
npm install
npm run dev
```

5. Open the local URL Vite prints (usually https://syedahamedali2521.github.io/LeadFlow-CRM/).

## Import your spreadsheet
- Click **Import Excel** or **Import Excel** on the leads screen.
- Supported files: `.xlsx`, `.xls`, `.csv`.
- The first worksheet is read. Put column headings in the first row.
- Recognized headings include Student Name/Name/Full Name, Phone/Mobile/Contact Number, Email, Course/Course Name, Status/Call Status, Notes/Remarks, Follow-up Date and Follow-up Time.
- Unknown columns are not currently stored. Keep your original Excel file as a backup.
- Existing phone numbers are skipped during import to reduce duplicates.

## Daily workflow
1. Import your leads.
2. Open **Call Queue** and select a student.
3. Update the call status, add notes and set a follow-up date/time.
4. Tick **Log this as a completed call** to add the conversation to call history.
5. Use **Follow-ups** to work through due callbacks.
6. Click **Export Excel** to download the updated lead list.

## Data and privacy
- LeadFlow stores records in this browser's local storage on this device. It does not upload student data to a server.
- Use this only on a device/account you control. Anyone with access to this browser profile may be able to access the records.
- Export backups regularly. Clearing browser site data or changing browsers/devices may remove access to locally stored records.
- This is a personal tracker, not a dialer: it does not place calls or send SMS/WhatsApp messages.

## Notes
- The dashboard starts empty; it does not insert fake student records.
- Export creates a fresh workbook with the tracked fields. It does not preserve original workbook formatting or unrecognized columns.
