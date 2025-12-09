# CMPE341 Linux Lab – Mini Series Problem Set

---

# 1) Interactive CLI Calculator (Local)

## Goal
Build a simple terminal calculator that repeatedly asks the user to choose an operation and enter two integers.

## Required Features
Your script must:
1. Show a menu:
   - 1: add  
   - 2: subtract  
   - 3: multiplication  
   - 4: division  
   - 5: exit
2. Read the user’s choice.
3. If the choice is 1–4:
   - Ask for two integers.
   - Perform the chosen operation.
4. Handle division by zero safely.
5. Keep running until the user chooses **5**.

## Output Format
Your outputs should follow this style:
- `Result: 10 + 5 = 15`
- `Result: 10 / 0 = error: division by zero!`


---

# 2) Currency Checker

## Goal
Build a small currency conversion tool in **two versions**:
- a fast prototype using Linux text tools
- a reliable version using `jq`

You will use the Frankfurter API.

## Required Features

### Version A (Pipes)
1. Ask the user:
   - From currency (e.g., USD)
   - To currency (e.g., TRY)
2. Convert inputs to uppercase.
3. Fetch data using:
   ```bash
   https://api.frankfurter.app/latest?from=USD&to=TRY
   ```
4. Extract the rate using **pipes** with tools such as:
   - `grep`
   - `cut`
5. Print:
   - `1 USD = XX.XX TRY`

**File Name:** `currency_simple.sh`

### Version B (jq)
1. Repeat the same functionality.
2. Save the JSON response into a variable.
3. Extract the rate using `jq`.
4. If `jq` is not installed, print a clear error message and exit.


---

# 3) Weather Checker

## Goal
Build a simple weather script in two steps:
- a very quick text output version
- a structured JSON version using `jq`

You will use the wttr.in service.

## Required Features

### Version A (Text Format)
1. Ask the user for a city name.
2. Support cities with spaces (e.g., “New York”).
3. Fetch a compact text line using:
   ```bash
   https://wttr.in/<city>?format=3
   ```
4. Print the returned line.

**File Name:** `weather_simple.sh`

### Version B (JSON + jq)
1. Ask for a city name again.
2. Fetch JSON using:
   ```bash
   https://wttr.in/<city>?format=j1
   ```
3. Use `jq` to extract:
   - temperature in Celsius
   - a short description
4. Print:
   - `Current weather in City: 12°C, Partly cloudy`


---

# 4) Batch File Organizer (Local Automation)

## Goal
Write a script that organizes files in a target directory into folders based on extension.

## Required Features
Your script must:
1. Accept an optional directory argument:
   - If not provided, use the current folder.
2. Create these folders if they don’t exist:
   - `images/`, `docs/`, `code/`, `others/`
3. Move files according to:
   - **images**: `.jpg .jpeg .png .gif .webp`
   - **docs**: `.pdf .doc .docx .txt .md`
   - **code**: `.c .cpp .py .java .js .sh`
   - everything else → `others`
4. Skip directories safely.

## Output Format
Print a short completion message such as:
- `Done! Files organized into images/, docs/, code/, others/`
