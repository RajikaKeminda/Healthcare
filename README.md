# Smart Healthcare System

A comprehensive healthcare management system for urban hospitals that integrates patient management, appointment scheduling, payment processing, medical records, and analytics reporting.

## Features

### Core Functionality
- **User Management**: Multi-role authentication (Patients, Healthcare Professionals, Hospital Staff, Healthcare Managers)
- **Appointment Scheduling**: Real-time availability, booking, cancellation, and rescheduling
- **Payment Processing**: Secure payment gateway integration with multiple payment methods
- **Medical Records**: Comprehensive patient records with file attachments and access control
- **Analytics Dashboard**: Real-time reporting and data visualization
- **Email Notifications**: Automated notifications for appointments and payments

### User Roles
- **Patients**: Book appointments, view medical records, make payments
- **Healthcare Professionals**: Manage appointments, create medical records, view patient history
- **Hospital Staff**: Process payments, manage appointments, patient registration
- **Healthcare Managers**: Analytics dashboard, report generation, system management

## Technology Stack

### Backend
- **Node.js** with Express.js
- **MongoDB** with Mongoose ODM
- **JWT** for authentication
- **Nodemailer** for email notifications
- **Multer** for file uploads
- **Node-cron** for scheduled tasks

### Frontend
- **Next.js** with React
- **Tailwind CSS** for styling
- **Recharts** for data visualization
- **React Hook Form** for form management
- **Axios** for API calls

## Installation & Setup

### Prerequisites
- Node.js (v16 or higher)
- MongoDB Atlas account or local MongoDB installation
- Gmail account for email notifications (optional)

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the backend directory:
```env
# Database
MONGODB_URI=mongodb+srv://Rajika:rQ3kCc7Dsn3qM8GT@cluster0.lugassm.mongodb.net/Healthcare?retryWrites=true&w=majority&appName=Cluster0

# JWT
JWT_SECRET=your-secret-key-here
JWT_EXPIRES_IN=7d

# Email Configuration (Optional)
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-password

# Environment
NODE_ENV=development
FRONTEND_URL=http://localhost:3000
```

4. Start the backend server:
```bash
npm run dev
```

The backend server will run on `http://localhost:3001`

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env.local` file in the frontend directory:
```env
NEXT_PUBLIC_API_URL=http://localhost:3001/api
```

4. Start the frontend development server:
```bash
npm run dev
```

The frontend will run on `http://localhost:3000`

## API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `GET /api/auth/profile` - Get user profile
- `PUT /api/auth/profile` - Update user profile

### Appointments
- `GET /api/appointments` - Get appointments with filtering
- `POST /api/appointments` - Create new appointment
- `GET /api/appointments/:id` - Get appointment by ID
- `PUT /api/appointments/:id` - Update appointment
- `PUT /api/appointments/:id/cancel` - Cancel appointment
- `GET /api/appointments/availability/:doctorID` - Get doctor availability

### Payments
- `GET /api/payments` - Get payments with filtering
- `POST /api/payments` - Process payment
- `GET /api/payments/:id` - Get payment by ID
- `POST /api/payments/:id/receipt` - Generate receipt
- `POST /api/payments/:id/refund` - Process refund

### Medical Records
- `GET /api/medical-records` - Get medical records
- `POST /api/medical-records` - Create medical record
- `GET /api/medical-records/:id` - Get medical record by ID
- `PUT /api/medical-records/:id` - Update medical record
- `POST /api/medical-records/:id/attachments` - Upload file attachment

### Hospitals
- `GET /api/hospitals` - Get hospitals with filtering
- `GET /api/hospitals/:id` - Get hospital by ID
- `GET /api/hospitals/:id/doctors` - Get hospital doctors
- `GET /api/hospitals/specializations/list` - Get available specializations

### Analytics
- `GET /api/analytics/dashboard` - Get dashboard overview
- `GET /api/analytics/appointments` - Get appointment analytics
- `GET /api/analytics/financial` - Get financial analytics
- `GET /api/analytics/patients` - Get patient analytics
- `GET /api/analytics/export` - Export analytics data

## Database Schema

### Core Entities
- **User** (Base model with discriminator pattern)
- **Patient** (extends User)
- **HealthcareProfessional** (extends User)
- **HospitalStaff** (extends User)
- **Hospital**
- **Appointment**
- **MedicalRecord**
- **Payment**

## Security Features

- JWT-based authentication
- Role-based access control
- Input validation and sanitization
- Rate limiting
- CORS configuration
- Helmet.js for security headers
- Password hashing with bcrypt

## Notification System

- Email notifications for appointment confirmations
- Appointment reminders (daily cron job)
- Payment confirmations
- Appointment cancellations
- Automated scheduling with node-cron

## Development

### Running in Development Mode

1. Start the backend:
```bash
cd backend && npm run dev
```

2. Start the frontend:
```bash
cd frontend && npm run dev
```

### Building for Production

1. Build the frontend:
```bash
cd frontend && npm run build
```

2. Start the backend in production:
```bash
cd backend && npm start
```

## Testing

The system includes comprehensive error handling and validation. Test the following scenarios:

1. **User Registration/Login**: Test different user roles
2. **Appointment Booking**: Test availability checking and booking
3. **Payment Processing**: Test different payment methods
4. **Medical Records**: Test CRUD operations and file uploads
5. **Analytics**: Test report generation and data visualization

## Deployment

### Backend Deployment
- Deploy to services like Heroku, AWS, or DigitalOcean
- Set environment variables in production
- Configure MongoDB Atlas connection
- Set up email service credentials

### Frontend Deployment
- Deploy to Vercel, Netlify, or similar services
- Configure API URL for production
- Set up domain and SSL certificate

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support and questions, please contact the development team or create an issue in the repository.

## Future Enhancements

- SMS notifications
- Mobile app development
- Advanced analytics and AI insights
- Integration with external healthcare systems
- Telemedicine features
- Inventory management
- Staff scheduling system
