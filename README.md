# CA Firm Website - Full Stack Application

A comprehensive, enterprise-grade website for a Chartered Accountant Firm built with modern web technologies.

## 🌟 Features

### Frontend Features
- **Responsive Design**: Mobile-first approach using Tailwind CSS
- **Modern UI**: Built with React.js and Next.js
- **Animations**: Smooth animations with Framer Motion
- **SEO Optimized**: Meta tags, schema markup, sitemap
- **Multi-page**: Home, About, Services, Knowledge Centre, Resources, Appointments, Contact

### Backend Features
- **RESTful APIs**: Complete backend with Express.js
- **Database**: MongoDB for data persistence
- **Authentication**: JWT-based secure authentication
- **Admin Panel**: Complete management system
- **CRM**: Lead management and tracking
- **Email Integration**: Email notifications and confirmations
- **WhatsApp Integration**: Direct messaging capability

### Core Modules
1. **Lead Management CRM**: Track and manage client leads
2. **Appointment Booking**: Calendar-based appointment system
3. **Blog Management**: Knowledge centre with search and filters
4. **Admin Dashboard**: Comprehensive management interface
5. **Resource Management**: Download centre for forms and documents
6. **Email & Notifications**: Automated communication system

## 📁 Project Structure

```
CA-Firm-Website/
├── frontend/                 # Next.js React Application
│   ├── app/
│   ├── components/
│   ├── pages/
│   ├── styles/
│   ├── public/
│   ├── package.json
│   └── ...
├── backend/                  # Node.js Express Server
│   ├── src/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── middleware/
│   │   ├── services/
│   │   ├── config/
│   │   └── server.js
│   ├── package.json
│   └── ...
├── docker-compose.yml        # Docker Configuration
├── .env.example              # Environment variables template
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v18 or higher)
- MongoDB (local or Atlas)
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/rajendragadgilco-wq/CA-Firm-Website.git
   cd CA-Firm-Website
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Setup environment variables**
   ```bash
   cp .env.example .env.local
   ```
   Fill in your MongoDB URI and other credentials.

4. **Start development servers**
   ```bash
   npm run dev
   ```
   - Frontend: http://localhost:3000
   - Backend: http://localhost:5000

## 🛠️ Tech Stack

### Frontend
- **Next.js 14**: React framework with SSR
- **React 18**: UI library
- **Tailwind CSS**: Utility-first CSS framework
- **Framer Motion**: Animation library
- **Axios**: HTTP client
- **React Hook Form**: Form management

### Backend
- **Node.js**: JavaScript runtime
- **Express.js**: Web framework
- **MongoDB**: NoSQL database
- **Mongoose**: ODM for MongoDB
- **JWT**: Authentication
- **Nodemailer**: Email service
- **Twilio**: WhatsApp integration

## 📋 Services Offered

1. **Audit & Assurance**
   - Statutory Audit
   - Internal Audit
   - Tax Audit
   - Concurrent Audit
   - Stock Audit

2. **Taxation**
   - Income Tax
   - GST
   - TDS
   - Tax Planning
   - Tax Representation

3. **Business Advisory**
   - Company Formation
   - LLP Registration
   - Startup Advisory
   - Business Valuation
   - Due Diligence

4. **RBI & Banking Advisory**
   - Urban Cooperative Banks
   - NBFC Compliance
   - RBI Inspections
   - Risk Management

5. **Valuation Services**
   - Equity Valuation
   - Startup Valuation
   - Merger Valuation

6. **Compliance Services**
   - ROC Compliance
   - Secretarial Compliance
   - Labour Laws
   - MSME Compliance

## 🏢 Industries Served

- Banking
- Cooperative Sector
- Manufacturing
- Real Estate
- Healthcare
- Education
- Startups
- NGOs & Trusts

## 📊 Admin Dashboard

### Modules
- **Lead Management**: Add, edit, delete, track leads
- **Blog Management**: Create, publish, manage articles
- **Appointment Management**: Approve, reject, reschedule appointments
- **Team Management**: Manage team members and profiles
- **Testimonials**: Manage client testimonials
- **Resources**: Upload and manage downloadable resources

### Dashboard Metrics
- Total Leads
- Website Visitors
- Appointment Requests
- Blog Views

## 🔐 Security Features

- JWT Authentication
- Password Encryption (bcrypt)
- Role-based Access Control
- CSRF Protection
- Rate Limiting
- Input Validation
- Secure API endpoints

## 🌐 SEO Optimization

- Meta titles and descriptions
- Schema markup
- Open Graph tags
- XML sitemap
- Robots.txt
- Structured data
- Mobile optimization

## 📧 Communication

- Email Notifications
- WhatsApp Integration
- SMS Alerts (optional)
- Contact Form Management

## 🐳 Docker Deployment

```bash
docker-compose up -d
```

This will start:
- Frontend on port 3000
- Backend on port 5000
- MongoDB on port 27017

## 📦 Deployment Guide

### Frontend (Vercel)
```bash
npm run build
vercel deploy
```

### Backend (Heroku/Railway/Render)
```bash
npm run build
git push heroku main
```

## 🤝 Contributing

1. Create a feature branch (`git checkout -b feature/amazing-feature`)
2. Commit your changes (`git commit -m 'Add amazing feature'`)
3. Push to the branch (`git push origin feature/amazing-feature`)
4. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📞 Support

For support, email: info@abcassociates.com

## 🔗 Links

- [Documentation](./docs/)
- [API Reference](./backend/API.md)
- [Deployment Guide](./docs/DEPLOYMENT.md)

---

**ABC & Associates, Chartered Accountants**
Your Trusted Partner in Taxation, Audit & Business Advisory
Mumbai, Maharashtra, India
