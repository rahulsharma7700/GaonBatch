# GaonBatch

Pack village orders into bike trips by promised time, weight and stop count without splitting orders.

**गाँव के हिसाब से डिलीवरी के चक्कर बनाएँ।**

[Download ZIP](https://github.com/rahulsharma7700/GaonBatch/archive/refs/heads/main.zip) · [Example input](example.csv) · [MIT license](LICENSE)

## Run offline

1. Extract the ZIP and open **index.html** in a recent browser. The built-in example runs immediately.
2. Keep the column names and order. Paste a table from a spreadsheet or open a UTF-8 CSV or TSV file.
3. Select **Analyze rows**. Review the highlighted results and export CSV or JSON.

हिन्दी में उपयोग करने के लिए ZIP निकालें और index.html खोलें। उदाहरण के अनुसार अपना डेटा डालें। Analyze rows दबाएँ और रिपोर्ट डाउनलोड करें।

## Input and assumptions

Use one day, local 24-hour HH:MM deadlines and integer grams. Repeat the same vehicle capacity and stop limit in every row. One order is one stop. First-fit packing prioritizes early deadlines per village. It does not predict travel times or guarantee the fewest trips.

```csv
order,village,due,grams,capacity,maxStops
O3,Purab,10:30,3500,5000,2
O1,Purab,09:30,3000,5000,2
O2,Purab,10:00,1500,5000,2
O4,West,11:00,6500,5000,2
```

The example produces 3 results, with 1 marked for review. Expected statuses in order are **OK**, **OK**, **larger vehicle**.

## Limits and privacy

- Runs locally without packages, analytics, remote APIs or sign-up. Reloading resets the example. Use synthetic identifiers for sensitive data.
- Up to 5,000 records and 1 MB per file. No blank fields. Leading and trailing whitespace is trimmed. Use decimal points without thousands separators. The preview shows up to 300 results. Exports include all results.
- CSV export prefixes text beginning with common spreadsheet formula characters with an apostrophe. Use JSON for exact string values. Review externally supplied files before opening them in spreadsheet software.
- Results depend on the supplied records and rules above. Investigate flags before taking action. This tool never modifies your source file.

## Test or contribute

Run `node --test test.mjs` with Node.js 22 or newer. Tests exercise the engine inside index.html and simulate the page controls with a minimal DOM. For changes, add a synthetic edge case and explain the expected result. Keep private business data out of issues and pull requests.

MIT licensed for personal and commercial use. Keep the copyright and license notice when redistributing.
