# Google Sheets + Google Drive Setup (2 Minutes)

Your GitHub repo contains **only lightweight code** (`< 1 MB`), while **Google Drive** stores all your PDFs & images and **Google Sheets** stores your live site config!

## Step 1: Create Your Google Drive Folder
1. Open [drive.google.com](https://drive.google.com) and create a folder named **`Sem3 Study Hub`**.
2. Upload your 6 subject folders (`01-ic`, `02-df`, `03-ds`, `04-dbms`, `05-ps`, `06-pce`) from your Desktop into that Drive folder.
3. Copy the **Folder ID** from the Drive URL:
   `https://drive.google.com/drive/folders/`**`YOUR_FOLDER_ID_HERE`**

## Step 2: Deploy Google Apps Script (`Code.gs`)
1. Open [sheets.google.com](https://sheets.google.com) → **New Blank Spreadsheet**.
2. Click **Extensions → Apps Script**, paste `backend/Code.gs`, and Save (`Ctrl + S`).
3. Click **Deploy → New deployment → Web app**:
   - **Execute as:** `Me`
   - **Who has access:** `Anyone`
4. Copy the **Web App URL** (`https://script.google.com/macros/s/.../exec`).

## Step 3: Connect `/admin`
1. Open `/admin` on your site (default password: **`vedant2026`**).
2. Go to **☁️ Google Sheet & Drive**, paste your **Web App URL** and **Drive Folder ID**.
3. Click **🔄 Scan Drive Folder** — it automatically imports every PDF & image from your Drive folders (`guide.pdf`, `mindmap.pdf`, and all original PDFs), sets them to public view, and saves to your Google Sheet!
4. From `/admin` you can now **upload new PDFs/images straight to Drive, rename, delete, edit colors/titles/cards/quizzes** in real time!
