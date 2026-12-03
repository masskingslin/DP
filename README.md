# Divine Providence Homoeopathy Care — Digital Prescription App

A self-contained, zero-backend digital medical prescription web app built for **Divine Providence Homoeopathy Care** (Dr. R. John Alex Ranjith, B.H.M.S, D.YOGA, Tirunelveli).

## Features
- **Patient & Clinical Details**: Name, age, gender, WhatsApp mobile (`+91` auto-formatting), Rx number, date, chief complaints, diagnosis, and vitals.
- **Homoeopathic & General Rx Builder**: Potency, form (globules, dilution, biochemic tabs, mother tincture, tablets, syrup, ointment, drops), dosage, frequency, timing, and duration, plus quick-add remedy and diet-precaution chips.
- **A4 / A5 Print Format**: Clean `@media print` stylesheet that prints only the formatted prescription letterhead and signature block.
- **WhatsApp Share**: One-click formatted WhatsApp message (`https://wa.me/...`) with live message preview and clipboard copy.
- **Local History & Clinic Settings**: Saves prescriptions and custom clinic details in browser `localStorage`.

## Deploy to GitHub Pages (Free Hosting)
1. Create a new repository on [GitHub](https://github.com/new) (e.g., `divine-providence-rx`).
2. Upload all files from this folder (`index.html`, `README.md`, `LICENSE`, `.gitignore`) or push via Git:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Digital prescription app"
   git branch -M main
   git remote add origin https://github.com/<your-username>/divine-providence-rx.git
   git push -u origin main
   ```
3. In your GitHub repository, go to **Settings → Pages → Build and deployment**, select **Deploy from a branch** (`main` / `/ (root)`), and click **Save**.
4. Your app will be live at `https://<your-username>.github.io/divine-providence-rx/`.
