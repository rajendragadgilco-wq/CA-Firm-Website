# Database Schema Documentation

## MongoDB Collections

### 1. Users Collection

```javascript
{
  _id: ObjectId,
  firstName: String,
  lastName: String,
  email: String (unique),
  password: String (hashed),
  phone: String,
  role: String (enum: ['admin', 'user', 'staff']),
  profileImage: String,
  address: {
    street: String,
    city: String,
    state: String,
    postalCode: String,
    country: String
  },
  isActive: Boolean,
  emailVerified: Boolean,
  lastLogin: Date,
  createdAt: Date,
  updatedAt: Date
}
```

### 2. Leads Collection

```javascript
{
  _id: ObjectId,
  clientName: String,
  email: String,
  phone: String,
  company: String,
  service: String (enum: ['audit', 'taxation', 'advisory', 'valuation', 'compliance']),
  status: String (enum: ['new', 'contacted', 'qualified', 'proposal-sent', 'won', 'lost']),
  notes: String,
  budget: Number,
  probability: Number,
  assignedTo: ObjectId (ref: 'User'),
  followUpDate: Date,
  source: String (enum: ['website', 'referral', 'email', 'phone', 'social']),
  createdAt: Date,
  updatedAt: Date,
  closedAt: Date
}
```

### 3. Appointments Collection

```javascript
{
  _id: ObjectId,
  clientName: String,
  email: String,
  phone: String,
  company: String,
  consultationType: String (enum: ['tax', 'audit', 'valuation', 'rbi-advisory']),
  appointmentDate: Date,
  appointmentTime: String,
  duration: Number (in minutes),
  notes: String,
  status: String (enum: ['pending', 'approved', 'rejected', 'completed', 'cancelled']),
  meetingType: String (enum: ['online', 'offline']),
  meetingLink: String,
  location: String,
  assignedTo: ObjectId (ref: 'User'),
  reminderSent: Boolean,
  createdAt: Date,
  updatedAt: Date
}
```

### 4. Blogs Collection

```javascript
{
  _id: ObjectId,
  title: String,
  slug: String (unique),
  content: String,
  excerpt: String,
  author: ObjectId (ref: 'User'),
  category: String (enum: ['income-tax', 'gst', 'rbi', 'audit', 'corporate', 'trust', 'valuation']),
  tags: [String],
  featuredImage: String,
  status: String (enum: ['draft', 'published', 'archived']),
  views: Number,
  likes: Number,
  comments: [{
    _id: ObjectId,
    author: String,
    email: String,
    content: String,
    createdAt: Date
  }],
  seoTitle: String,
  seoDescription: String,
  seoKeywords: [String],
  publishedAt: Date,
  createdAt: Date,
  updatedAt: Date
}
```

### 5. Contact Inquiries Collection

```javascript
{
  _id: ObjectId,
  name: String,
  email: String,
  phone: String,
  subject: String,
  message: String,
  inquiryType: String (enum: ['general', 'service', 'appointment', 'partnership']),
  status: String (enum: ['new', 'read', 'replied', 'resolved']),
  attachments: [String],
  priority: String (enum: ['low', 'medium', 'high']),
  assignedTo: ObjectId (ref: 'User'),
  response: String,
  respondedAt: Date,
  createdAt: Date,
  updatedAt: Date
}
```

### 6. Testimonials Collection

```javascript
{
  _id: ObjectId,
  clientName: String,
  company: String,
  designation: String,
  email: String,
  rating: Number (1-5),
  message: String,
  image: String,
  service: String,
  isApproved: Boolean,
  isFeatured: Boolean,
  order: Number,
  createdAt: Date,
  updatedAt: Date
}
```

### 7. Resources Collection

```javascript
{
  _id: ObjectId,
  title: String,
  description: String,
  category: String (enum: ['income-tax', 'gst', 'checklist', 'calendar', 'circular']),
  fileUrl: String,
  fileName: String,
  fileSize: Number,
  fileType: String,
  downloadCount: Number,
  isPublished: Boolean,
  order: Number,
  createdAt: Date,
  updatedAt: Date
}
```

### 8. Services Collection

```javascript
{
  _id: ObjectId,
  title: String,
  slug: String (unique),
  description: String,
  longDescription: String,
  icon: String,
  category: String,
  image: String,
  features: [String],
  pricing: [{
    plan: String,
    price: Number,
    description: String,
    features: [String]
  }],
  order: Number,
  isActive: Boolean,
  seoTitle: String,
  seoDescription: String,
  createdAt: Date,
  updatedAt: Date
}
```

### 9. Team Collection

```javascript
{
  _id: ObjectId,
  firstName: String,
  lastName: String,
  designation: String,
  email: String,
  phone: String,
  image: String,
  bio: String,
  qualifications: [String],
  experience: String,
  expertise: [String],
  socialLinks: {
    linkedin: String,
    twitter: String
  },
  order: Number,
  isActive: Boolean,
  createdAt: Date,
  updatedAt: Date
}
```

### 10. Gallery Collection

```javascript
{
  _id: ObjectId,
  title: String,
  description: String,
  images: [{
    url: String,
    caption: String,
    order: Number
  }],
  category: String,
  isPublished: Boolean,
  createdAt: Date,
  updatedAt: Date
}
```

### 11. Newsletter Collection

```javascript
{
  _id: ObjectId,
  email: String (unique),
  isSubscribed: Boolean,
  subscribedAt: Date,
  unsubscribedAt: Date
}
```

## Indexes

Recommended indexes for performance:

```javascript
// Users
db.users.createIndex({ email: 1 }, { unique: true })
db.users.createIndex({ role: 1 })

// Leads
db.leads.createIndex({ status: 1 })
db.leads.createIndex({ email: 1 })
db.leads.createIndex({ assignedTo: 1 })
db.leads.createIndex({ createdAt: -1 })

// Appointments
db.appointments.createIndex({ appointmentDate: 1 })
db.appointments.createIndex({ status: 1 })
db.appointments.createIndex({ email: 1 })
db.appointments.createIndex({ assignedTo: 1 })

// Blogs
db.blogs.createIndex({ slug: 1 }, { unique: true })
db.blogs.createIndex({ status: 1 })
db.blogs.createIndex({ category: 1 })
db.blogs.createIndex({ publishedAt: -1 })

// Services
db.services.createIndex({ slug: 1 }, { unique: true })
db.services.createIndex({ category: 1 })

// Contact Inquiries
db.contactinquiries.createIndex({ status: 1 })
db.contactinquiries.createIndex({ createdAt: -1 })
```

## Relationships

```
Users (1) ──→ (Many) Leads
Users (1) ──→ (Many) Appointments
Users (1) ──→ (Many) Blogs
Users (1) ──→ (Many) ContactInquiries
Services (1) ──→ (Many) Leads
Services (1) ──→ (Many) Appointments
```

## Data Validation

### Email Format
- Regex: `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`

### Phone Number (India)
- Regex: `/^[6-9]\d{9}$/` (10 digits)
- International: `/^\+?[1-9]\d{1,14}$/`

### URL Format
- Regex: `/^https?:\/\/.+/`

### Rating
- Range: 1-5
- Type: Number

## Backup & Recovery

### Backup MongoDB Atlas
```bash
mongodump --uri="mongodb+srv://username:password@cluster.mongodb.net/ca-firm"
```

### Restore MongoDB Atlas
```bash
mongorestore --uri="mongodb+srv://username:password@cluster.mongodb.net/ca-firm" dump/
```

## Migration Strategy

1. Test in development environment first
2. Backup production database
3. Run migration scripts
4. Verify data integrity
5. Test all features
6. Monitor in production

## Performance Tips

1. Use indexes for frequently queried fields
2. Limit fields in queries using projections
3. Use pagination for large result sets
4. Archive old data periodically
5. Monitor slow queries
6. Use connection pooling
