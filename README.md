# Vyral Accountant Connect - Complete Project

Professional CPA Partner Portal and Admin Management System for Vyral PEO

## 📁 Project Structure

```
vyral-accountant-connect/
├── README.md                          # This file
├── index.html                         # Redirect to portal (optional)
├── portal/
│   ├── vyral-modern.html             # Main CPA Partner Portal ⭐
│   ├── vyral-registration.html       # CPA Firm Registration Form
│   └── vyral-admin-portal.html       # Vyral Admin Portal (WIP)
├── database/
│   └── schema-with-reports.sql       # PostgreSQL Database Schema
├── docs/
│   ├── ADMIN_PORTAL_GUIDE.md         # Admin Portal Documentation
│   ├── REPORTS_README.md             # Reports Library Guide
│   └── API_DOCUMENTATION.md          # Future API docs
├── assets/
│   ├── images/                       # Logo and images (embedded as base64)
│   └── fonts/                        # IBM Plex Sans (loaded from Google Fonts)
└── .gitignore                        # Git ignore file
```

## 🚀 Quick Start

### Option 1: Open Locally
1. Download all files to a folder
2. Double-click `vyral-modern.html` to open in browser
3. Portal works offline with localStorage

### Option 2: Host on GitHub Pages
1. Create GitHub repository
2. Upload all files
3. Enable GitHub Pages in Settings
4. Access at: `https://YOUR_USERNAME.github.io/vyral-accountant-connect/portal/vyral-modern.html`

### Option 3: Deploy to Vercel/Netlify
1. Connect GitHub repository
2. Set build directory to root
3. Deploy automatically

## 📋 Features

### CPA Partner Portal (vyral-modern.html)
✅ Dashboard with real-time metrics  
✅ Client management (23 clients with full data)  
✅ Referral submission workflow  
✅ Earnings tracking ($48,600 YTD)  
✅ **Reports Library** (10 categories, critical reports flagged)  
✅ **Team Management** (invite colleagues, approval workflow)  
✅ AI Assistant integration  
✅ Document Center (W-2/1099 by employee)  
✅ Dark/Light theme toggle  
✅ Fully responsive design  
✅ **ALL client names are clickable** with employee breakdowns  

### CPA Registration Form (vyral-registration.html)
✅ 4-step registration process  
✅ Firm logo upload  
✅ Contact information collection  
✅ Service interest selection  
✅ Agreement acceptance  

### Admin Portal (vyral-admin-portal.html)
✅ Firm selector (toggle between CPA firms)  
✅ Upload reports → auto-updates CPA portals  
✅ Bulk upload with CSV mapping  
✅ Manage all partnerships  
✅ Post compliance articles  
⏳ Complete integration (see ADMIN_PORTAL_GUIDE.md)  

## 🛠️ Tech Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Fonts**: IBM Plex Sans (Google Fonts)
- **Icons**: Emoji-based (no dependencies)
- **Storage**: localStorage (browser-based)
- **Theme**: Dark/Light mode with smooth transitions
- **Database**: PostgreSQL (schema provided)
- **Backend** (Future): Next.js + Supabase

## 📊 Reports Library

10 categorized report types:

1. **Payroll Registers** ⭐ CRITICAL - By pay period, gross-to-net
2. **Quarterly Tax Reports** ⭐ CRITICAL - Form 941s, state quarterly
3. **Year-End Reports** ⭐ CRITICAL - W-2s, W-3 summary
4. **GL Summaries** - By department/class/location
5. **Journal Entries** ⭐ CRITICAL - ADP format for GL import
6. **Benefits Reports** - Employer vs employee costs
7. **Workers' Comp** - Class codes, audit summaries
8. **SUTA Reports** - State unemployment detail
9. **Employee Census** - Active/terminated, hire dates

## 👥 Team Management

- Invite team members by email
- Domain validation (e.g., @smithcpa.com)
- Approval workflow for new members
- Role-based access: CPA, Staff Accountant, Admin
- View team activity status
- Instant revocation capability

## 🎨 Design Features

- **Color Scheme**: 
  - Light: #f8fafc background, #1e293b text
  - Dark: #0f172a background, #f1f5f9 text
- **Typography**: IBM Plex Sans (300, 400, 500, 600 weights)
- **Gradient Accents**: Blue to purple for primary actions
- **Smooth Animations**: 0.3s transitions throughout
- **Glass Morphism**: Card backgrounds with subtle blur

## 📱 Responsive Breakpoints

- Desktop: 1024px+
- Tablet: 768px - 1023px
- Mobile: < 768px

## 🔐 Security Notes

**Current Implementation** (Demo/Development):
- localStorage for data persistence
- No authentication (demo mode)
- Client-side only

**Production Requirements**:
- Implement authentication (e.g., Clerk, Auth0)
- Replace localStorage with database
- Add row-level security (RLS)
- HTTPS/SSL required
- Session management
- Password policies

## 💾 Database Setup

```bash
# Install PostgreSQL
brew install postgresql  # macOS
# or download from postgresql.org

# Create database
createdb vyral_connect

# Import schema
psql vyral_connect < database/schema-with-reports.sql

# Verify tables
psql vyral_connect -c "\dt"
```

## 📦 Installation Steps

### 1. Download Project Files

Click download links above or use:
```bash
# Create project folder
mkdir vyral-accountant-connect
cd vyral-accountant-connect

# Create subdirectories
mkdir portal database docs assets

# Move downloaded files to appropriate folders
```

### 2. Set Up Git Repository

```bash
# Initialize Git
git init

# Create .gitignore
echo "node_modules/
.env
.DS_Store" > .gitignore

# Add files
git add .
git commit -m "Initial commit - Vyral Accountant Connect"

# Connect to GitHub
git remote add origin https://github.com/YOUR_USERNAME/vyral-accountant-connect.git
git push -u origin main
```

### 3. Optional: Set Up Backend

```bash
# Install dependencies
npm init -y
npm install next react react-dom @supabase/supabase-js

# Create Next.js structure
# See full guide in docs/
```

## 🌐 Deployment Options

### GitHub Pages (Free)
1. Push to GitHub
2. Settings → Pages → Source: main branch
3. Access at GitHub URL

### Vercel (Free)
1. Import GitHub repository
2. Deploy automatically
3. Custom domain available

### Netlify (Free)
1. Drag & drop folder
2. Or connect GitHub
3. Deploy in seconds

## 📝 Usage

### For CPAs:
1. Open `portal/vyral-modern.html`
2. Browse dashboard
3. Click client names to view employee documents
4. Submit new referrals
5. Download reports from Reports Library
6. Invite team members

### For Vyral Admins:
1. Open `portal/vyral-admin-portal.html`
2. Select CPA firm from dropdown
3. Upload reports → CPAs notified instantly
4. Manage all partnerships
5. Post compliance updates

## 🔄 Real-Time Sync (Future)

When admin uploads a report:
1. Admin selects firm + client + report type
2. Uploads PDF/CSV/XLSX
3. **CPA portal auto-updates** (no refresh needed)
4. Email notification sent
5. In-app notification badge
6. Report appears in correct category

## 📞 Support

For questions or issues:
- GitHub Issues: [Your Repo URL]
- Email: support@vyralpeo.com
- Documentation: See `/docs` folder

## 🤝 Contributing

1. Fork repository
2. Create feature branch
3. Commit changes
4. Push to branch
5. Open pull request

## 📄 License

MIT License - feel free to use for your projects

## 🎯 Roadmap

- [x] CPA Portal UI/UX
- [x] Reports Library System
- [x] Team Management
- [x] Dark/Light Theme
- [x] Employee Document Modals
- [x] Benefits Columns
- [ ] Complete Admin Portal
- [ ] Backend API Integration
- [ ] Real-time Notifications
- [ ] Email System
- [ ] PDF Generation
- [ ] Analytics Dashboard
- [ ] Mobile App

## 👨‍💻 Author

Created for Vyral PEO Partner Program

---

**Last Updated**: January 2026  
**Version**: 2.0  
**Status**: Production-Ready Frontend
# vyral-accountant-portal
