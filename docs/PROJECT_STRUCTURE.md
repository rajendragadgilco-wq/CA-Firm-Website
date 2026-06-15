# CA Firm Website - Project Structure Documentation

## Directory Tree

```
CA-Firm-Website/
├── frontend/                          # Next.js Frontend Application
│   ├── app/
│   │   ├── layout.tsx                # Root layout
│   │   ├── page.tsx                  # Home page
│   │   ├── (auth)/                   # Auth pages group
│   │   │   ├── login/page.tsx
│   │   │   └── register/page.tsx
│   │   ├── (main)/
│   │   │   ├── about/page.tsx
│   │   │   ├── services/
│   │   │   │   ├── page.tsx
│   │   │   │   ├── audit/page.tsx
│   │   │   │   ├── taxation/page.tsx
│   │   │   │   ├── advisory/page.tsx
│   │   │   │   ├── valuation/page.tsx
│   │   │   │   └── compliance/page.tsx
│   │   │   ├── industries/page.tsx
│   │   │   ├── blog/
│   │   │   │   ├── page.tsx          # Blog listing
│   │   │   │   └── [slug]/page.tsx   # Blog detail
│   │   │   ├── resources/page.tsx
│   │   │   ├── appointments/page.tsx
│   │   │   └── contact/page.tsx
│   │   └── (admin)/
│   │       ├── dashboard/page.tsx
│   │       ├── leads/page.tsx
│   │       ├── blogs/page.tsx
│   │       ├── appointments/page.tsx
│   │       ├── team/page.tsx
│   │       ├── testimonials/page.tsx
│   │       ├── resources/page.tsx
│   │       └── settings/page.tsx
│   │
│   ├── components/
│   │   ├── shared/                   # Reusable components
│   │   │   ├── Header.tsx
│   │   │   ├── Footer.tsx
│   │   │   ├── Navbar.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   ├── Button.tsx
│   │   │   ├── Card.tsx
│   │   │   ├── Modal.tsx
│   │   │   ├── Loading.tsx
│   │   │   └── Alert.tsx
│   │   ├── home/
│   │   │   ├── HeroSection.tsx
│   │   │   ├── StatsSection.tsx
│   │   │   ├── ServicesOverview.tsx
│   │   │   ├── WhyChooseUs.tsx
│   │   │   ├── TestimonialsSection.tsx
│   │   │   ├── LatestBlogs.tsx
│   │   │   └── ContactCTA.tsx
│   │   ├── services/
│   │   │   ├── ServiceCard.tsx
│   │   │   ├── ServiceHero.tsx
│   │   │   └── ServiceDetails.tsx
│   │   ├── blog/
│   │   │   ├── BlogCard.tsx
│   │   │   ├── BlogFilter.tsx
│   │   │   ├── BlogSearch.tsx
│   │   │   └── RelatedPosts.tsx
│   │   ├── appointments/
│   │   │   ├── AppointmentForm.tsx
│   │   │   ├── CalendarPicker.tsx
│   │   │   └── ConfirmationModal.tsx
│   │   ├── forms/
│   │   │   ├── ContactForm.tsx
│   │   │   ├── LoginForm.tsx
│   │   │   ├── RegisterForm.tsx
│   │   │   └── FormInput.tsx
│   │   ├── admin/
│   │   │   ├── DashboardStats.tsx
│   │   │   ├── LeadTable.tsx
│   │   │   ├── BlogTable.tsx
│   │   │   ├── AppointmentTable.tsx
│   │   │   └── Charts.tsx
│   │   └── layout/
│   │       ├── AdminLayout.tsx
│   │       └── MainLayout.tsx
│   │
│   ├── lib/
│   │   ├── api.ts                    # API client
│   │   ├── auth.ts                   # Auth utilities
│   │   ├── utils.ts                  # Helper functions
│   │   ├── constants.ts              # Constants
│   │   ├── hooks/
│   │   │   ├── useAuth.ts
│   │   │   ├── useFetch.ts
│   │   │   └── useForm.ts
│   │   └── seo.ts                    # SEO utilities
│   │
│   ├── styles/
│   │   ├── globals.css
│   │   ├── variables.css
│   │   └── animations.css
│   │
│   ├── public/
│   │   ├── images/
│   │   │   ├── logo.png
│   │   │   ├── hero-bg.jpg
│   │   │   └── team/
│   │   ├── icons/
│   │   │   ├── audit.svg
│   │   │   ├── tax.svg
│   │   │   └── ...
│   │   ├── sitemap.xml
│   │   └── robots.txt
│   │
│   ├── package.json
│   ├── tsconfig.json
│   ├── next.config.js
│   ├── tailwind.config.ts
│   ├── postcss.config.js
│   └── .eslintrc.json
│
├── backend/                          # Node.js Express Backend
│   ├── src/
│   │   ├── controllers/              # Route handlers
│   │   │   ├── auth.controller.ts
│   │   │   ├── user.controller.ts
│   │   │   ├── lead.controller.ts
│   │   │   ├── appointment.controller.ts
│   │   │   ├── blog.controller.ts
│   │   │   ├── contact.controller.ts
│   │   │   ├── testimonial.controller.ts
│   │   │   ├── resource.controller.ts
│   │   │   ├── service.controller.ts
│   │   │   └── admin.controller.ts
│   │   │
│   │   ├── models/                   # MongoDB Schemas
│   │   │   ├── User.ts
│   │   │   ├── Lead.ts
│   │   │   ├── Appointment.ts
│   │   │   ├── Blog.ts
│   │   │   ├── ContactInquiry.ts
│   │   │   ├── Testimonial.ts
│   │   │   ├── Resource.ts
│   │   │   ├── Service.ts
│   │   │   ├── Team.ts
│   │   │   ├── Gallery.ts
│   │   │   └── Newsletter.ts
│   │   │
│   │   ├── routes/                   # API Routes
│   │   │   ├── auth.routes.ts
│   │   │   ├── users.routes.ts
│   │   │   ├── leads.routes.ts
│   │   │   ├── appointments.routes.ts
│   │   │   ├── blogs.routes.ts
│   │   │   ├── contacts.routes.ts
│   │   │   ├── testimonials.routes.ts
│   │   │   ├── resources.routes.ts
│   │   │   ├── services.routes.ts
│   │   │   ├── admin.routes.ts
│   │   │   └── index.ts
│   │   │
│   │   ├── middleware/               # Custom middleware
│   │   │   ├── auth.middleware.ts
│   │   │   ├── errorHandler.ts
│   │   │   ├── validation.ts
│   │   │   ├── rateLimiter.ts
│   │   │   └── logger.ts
│   │   │
│   │   ├── services/                 # Business logic
│   │   │   ├── auth.service.ts
│   │   │   ├── email.service.ts
│   │   │   ├── sms.service.ts
│   │   │   ├── whatsapp.service.ts
│   │   │   ├── crm.service.ts
│   │   │   ├── appointment.service.ts
│   │   │   ├── blog.service.ts
│   │   │   ├── upload.service.ts
│   │   │   └── analytics.service.ts
│   │   │
│   │   ├── config/                   # Configuration files
│   │   │   ├── database.ts
│   │   │   ├── email.ts
│   │   │   ├── jwt.ts
│   │   │   └── env.ts
│   │   │
│   │   ├── utils/                    # Utility functions
│   │   │   ├── validators.ts
│   │   │   ├── formatters.ts
│   │   │   ├── errors.ts
│   │   │   └── helpers.ts
│   │   │
│   │   ├── types/                    # TypeScript types
│   │   │   ├── index.ts
│   │   │   ├── api.types.ts
│   │   │   └── models.types.ts
│   │   │
│   │   └── server.ts                 # Express server entry point
│   │
│   ├── tests/                        # Test files
│   │   ├── unit/
│   │   └── integration/
│   │
│   ├── package.json
│   ├── tsconfig.json
│   ├── .eslintrc.json
│   ├── Dockerfile
│   └── .dockerignore
│
├── docs/                             # Documentation
│   ├── API.md                        # API documentation
│   ├── DEPLOYMENT.md                 # Deployment guide
│   ├── DATABASE.md                   # Database schema
│   ├── SETUP.md                      # Setup instructions
│   ├── ARCHITECTURE.md               # Architecture overview
│   └── PROJECT_STRUCTURE.md          # This file
│
├── .github/
│   └── workflows/
│       ├── ci.yml                    # CI/CD pipeline
│       └── deploy.yml                # Deployment workflow
│
├── package.json                      # Root package.json
├── docker-compose.yml                # Docker Compose config
├── .env.example                      # Environment variables template
├── .gitignore
├── LICENSE
└── README.md
```

## Key Directories

### Frontend (/frontend)
- **app/**: Next.js App Router pages and layouts
- **components/**: Reusable React components
- **lib/**: Utility functions, hooks, and API client
- **styles/**: Global CSS and Tailwind configuration
- **public/**: Static assets

### Backend (/backend)
- **controllers/**: Request handlers for routes
- **models/**: Mongoose schemas for MongoDB
- **routes/**: API endpoint definitions
- **middleware/**: Custom middleware (auth, validation, etc.)
- **services/**: Business logic and external integrations
- **config/**: Configuration files
- **utils/**: Helper functions
- **types/**: TypeScript type definitions

### Documentation (/docs)
- API reference
- Database schema
- Setup instructions
- Deployment guide
- Architecture overview

## File Naming Conventions

- **Components**: PascalCase (e.g., `HeroSection.tsx`)
- **Pages**: lowercase with hyphens (e.g., `about-us.tsx`)
- **Utilities**: camelCase (e.g., `formatDate.ts`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `API_ENDPOINTS.ts`)
- **Types**: PascalCase with `.types.ts` suffix (e.g., `User.types.ts`)

## Module Dependencies

```
Frontend
  ├── next
  ├── react
  ├── tailwindcss
  ├── framer-motion
  ├── axios
  └── react-hook-form

Backend
  ├── express
  ├── mongoose
  ├── jsonwebtoken
  ├── bcryptjs
  ├── nodemailer
  ├── multer
  └── express-rate-limit
```

## Common Workflows

### Adding a New Feature
1. Create API route in `backend/src/routes/`
2. Create controller in `backend/src/controllers/`
3. Create model if needed in `backend/src/models/`
4. Create frontend page in `frontend/app/(main)/`
5. Create components in `frontend/components/`
6. Update API client in `frontend/lib/api.ts`

### Adding a New Service
1. Create service file in `backend/src/services/`
2. Create routes in `backend/src/routes/`
3. Create controller in `backend/src/controllers/`
4. Create frontend components
5. Update navigation and menus

## Database Collections

- **users**: User accounts and profiles
- **leads**: CRM leads
- **appointments**: Booking appointments
- **blogs**: Blog posts
- **contactInquiries**: Contact form submissions
- **testimonials**: Client testimonials
- **resources**: Downloadable files
- **services**: Service offerings
- **teams**: Team member profiles
- **galleries**: Image galleries
- **newsletters**: Newsletter subscriptions

## Environment Setup

See `.env.example` for all required environment variables.

## Next Steps

1. Install dependencies: `npm install`
2. Setup environment variables: `cp .env.example .env.local`
3. Start development: `npm run dev`
4. View documentation in `/docs` folder
