# Office Computer Setup Guide
## Employee Attendance System — Step by Step

---

## What You Need
- A Windows/Mac/Linux computer that stays **ON** during office hours
- Internet connection (for Google Sheets sync)
- A web browser (Chrome recommended)

---

## STEP 1 — Install Node.js

1. Open your browser and go to: **https://nodejs.org**
2. Download the **LTS** version (the button on the left)
3. Run the installer and click **Next** on every step
4. When done, open **Command Prompt** (Windows) or **Terminal** (Mac)
5. Type this and press Enter to confirm it installed:
   ```
   node --version
   ```
   You should see something like `v20.x.x`

---

## STEP 2 — Install pnpm (Package Manager)

In the same Command Prompt / Terminal, type:

```
npm install -g pnpm
```

Press Enter and wait for it to finish. Then verify:

```
pnpm --version
```

---

## STEP 3 — Download the Project

### Option A — Download as ZIP (easiest)
1. In Replit, click the three-dot menu (⋮) → **Download as ZIP**
2. Extract the ZIP to a folder, e.g. `C:\AttendanceApp\` (Windows) or `~/AttendanceApp/` (Mac)

### Option B — Use Git
```
git clone <your-replit-project-url> AttendanceApp
cd AttendanceApp
```

---

## STEP 4 — Set Up Environment Variables

Inside the project folder, create a file called **`.env`** in the `artifacts/api-server/` folder with this content:

```
GOOGLE_SERVICE_ACCOUNT_EMAIL=attendance-pst@attendance-492411.iam.gserviceaccount.com
GOOGLE_PRIVATE_KEY=<paste your full private key here>
GOOGLE_SHEET_ID=<paste your Google Sheet ID here>
PORT=3001
BASE_PATH=/
```

> **Important:** For the `GOOGLE_PRIVATE_KEY`, open your service account JSON file in Notepad, copy the value of `"private_key"` (everything from `-----BEGIN PRIVATE KEY-----` to `-----END PRIVATE KEY-----\n`), and paste it in one line. Keep `\n` as literal characters — the app handles the conversion.

Also create **`.env`** in `artifacts/attendance/` with:

```
PORT=3000
BASE_PATH=/
```

---

## STEP 5 — Install Dependencies

Open Command Prompt / Terminal inside the project folder and run:

```
pnpm install
```

This downloads all required packages. It may take 2–3 minutes the first time.

---

## STEP 6 — Start the App

You need to run **two commands** — open two separate Command Prompt / Terminal windows:

**Window 1 — API Server (backend):**
```
pnpm --filter @workspace/api-server run dev
```

**Window 2 — Web App (frontend):**
```
pnpm --filter @workspace/attendance run dev
```

Wait until both show **"ready"** or **"Server listening"**.

---

## STEP 7 — Open the App in Browser

Open **Google Chrome** and go to:

```
http://localhost:3000
```

The attendance app will appear with the splash screen.

---

## STEP 8 — Set Chrome as Kiosk (Full-Screen, No Address Bar)

To make it look like a dedicated attendance terminal:

### Windows:
1. Right-click the Desktop → **New → Shortcut**
2. Paste this as the location:
   ```
   "C:\Program Files\Google\Chrome\Application\chrome.exe" --kiosk http://localhost:3000
   ```
3. Name it "Attendance System"
4. Double-click it — Chrome opens in full kiosk mode
5. Press **F11** or **Alt+F4** to exit kiosk mode when needed

### Mac:
```
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --kiosk http://localhost:3000
```

---

## STEP 9 — Auto-Start on Boot (Windows)

So the app starts automatically when the office computer turns on:

1. Press **Win + R**, type `shell:startup`, press Enter
2. Copy your "Attendance System" shortcut into that folder
3. Also copy the two Command Prompt windows as batch files:

Create `start-attendance.bat` in the same startup folder:
```batch
@echo off
start "API Server" cmd /k "cd /d C:\AttendanceApp && pnpm --filter @workspace/api-server run dev"
timeout /t 5
start "Web App" cmd /k "cd /d C:\AttendanceApp && pnpm --filter @workspace/attendance run dev"
timeout /t 5
start chrome --kiosk http://localhost:3000
```

Replace `C:\AttendanceApp` with your actual folder path.

---

## STEP 10 — Share Google Sheet with Service Account

In your Google Sheet:
1. Click **Share** (top right)
2. Add this email: `attendance-pst@attendance-492411.iam.gserviceaccount.com`
3. Set permission to **Editor**
4. Click **Send**

Without this step, attendance records will NOT be saved to Google Sheets.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| "Port already in use" | Restart the computer and try again |
| App not loading | Make sure both Command Prompt windows are running |
| Google Sheets not updating | Check the service account email is shared with Editor access |
| PIN rejected | Double-check the employee ID is selected correctly |
| Clock shows wrong time | The server uses Saudi Arabia time (UTC+3) automatically |

---

## Employee PINs (Keep This Confidential)

| Name | ID | PIN | Role |
|---|---|---|---|
| Shaheen | EMP001 | 4758 | Purchase |
| Shihab | EMP002 | 7574 | Shop Handler |
| Willy | EMP003 | 6376 | Manager |
| Yaseen | EMP004 | 4848 | Sales |
| Jessa | EMP005 | 1774 | Shop Handler |
| Shaker | EMP006 | 5838 | Purchase |
| Shamseer | EMP007 | 8589 | Sales |

---

## Shift Schedule

| Role | Morning In | Afternoon Out | Afternoon In | Evening Out |
|---|---|---|---|---|
| Sales | 8:00 AM | 12:00 PM | 1:30 PM | 5:00 PM |
| Purchase | 8:00 AM | 1:30 PM | 4:00 PM | 8:00 PM |
| Shop Handler | 9:00 AM | 1:30 PM | 4:00 PM | 8:00 PM |
| Manager | Any time | Any time | Any time | Any time |
