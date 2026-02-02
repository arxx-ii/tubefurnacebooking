# Tube Furnace Booking System

A minimal, clean, and open-access lab equipment booking system.

## 🚀 Deployment Instructions

### 1. Backend Setup (Google Sheets)
1. Create a new [Google Sheet](https://sheets.new).
2. Name the first tab `bookings`.
3. Add these headers in Row 1: 
   `id`, `startDateTime`, `endDateTime`, `name`, `sample`, `gas`, `notes`, `editCodeHash`, `createdAt`
4. Go to **Extensions > Apps Script**.
5. Paste the content of `backend/Code.gs` into the editor.
6. Click **Deploy > New Deployment**.
7. Set **Type** to `Web App`.
8. Set **Execute as** to `Me`.
9. Set **Who has access** to `Anyone`.
10. Click **Deploy** and copy the **Web App URL**.

### 2. Frontend Configuration
1. Open `services/api.ts`.
2. Replace the `API_URL` placeholder with your copied **Web App URL**.

### 3. Publishing to GitHub Pages
1. Create a new repository on GitHub.
2. Push your code to the repository:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   git push -u origin main
   ```
3. On GitHub, go to **Settings > Pages**.
4. Under **Branch**, select `main` and `/ (root)`.
5. Click **Save**. Your site will be live at `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`.

## 🛠 Features
- **Overnight Support**: Bookings can span multiple days.
- **Conflict Detection**: Prevents double-booking automatically.
- **No Login Required**: Open access for quick lab use.
- **Responsive UI**: Works on desktops, tablets, and phones.
