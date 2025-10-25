# Doctor Appointment System

A comprehensive web application for managing doctor appointments, built with React, Express.js, and MongoDB. This system allows patients to book appointments with doctors, doctors to manage their schedules, and administrators to oversee the entire platform.

## 🚀 Features

### User Management
- **Multi-role Authentication**: Support for Admin, Doctor, and Patient roles
- **Secure Registration & Login**: JWT-based authentication with password hashing
- **Password Management**: Forgot password, reset password, and change password functionality
- **Profile Management**: Update user profiles with personal information

### Doctor Management
- **Doctor Applications**: Users can apply to become doctors with specialization details
- **Admin Approval System**: Administrators can approve or reject doctor applications
- **Doctor Listings**: Browse and view verified doctors with their specializations and experience
- **Doctor Profiles**: Detailed doctor information including fees and experience

### Appointment System
- **Appointment Booking**: Patients can book appointments with available doctors
- **Appointment Management**: View, track, and manage appointment status
- **Appointment Completion**: Mark appointments as completed
- **Pagination**: Efficient handling of large appointment lists

### Real-time Communication
- **Notifications**: Real-time notifications for appointment bookings, completions, and status updates
- **Socket.io Integration**: Live updates and messaging capabilities

### Administrative Dashboard
- **User Management**: View and manage all users
- **Doctor Oversight**: Manage doctor applications and verified doctors
- **Appointment Monitoring**: Track all appointments across the system
- **Analytics**: Visual charts and statistics using CanvasJS

### Additional Features
- **Video Calling**: Integrated Twilio video calls for virtual consultations
- **Image Upload**: Cloudinary integration for profile pictures and documents
- **Responsive Design**: Mobile-friendly interface
- **Email Notifications**: Automated email sending for password resets
- **Data Visualization**: Charts for displaying statistics and metrics

## 🛠 Tech Stack

### Frontend
- **React**: UI library for building the user interface
- **React Router**: Client-side routing
- **Redux Toolkit**: State management
- **Axios**: HTTP client for API calls
- **Material-UI**: UI component library
- **Socket.io Client**: Real-time communication
- **Twilio Video**: Video calling functionality
- **CanvasJS**: Data visualization and charts
- **React Hot Toast**: Notification system

### Backend
- **Node.js**: JavaScript runtime
- **Express.js**: Web application framework
- **MongoDB**: NoSQL database
- **Mongoose**: MongoDB object modeling
- **JWT**: JSON Web Tokens for authentication
- **bcrypt**: Password hashing
- **Socket.io**: Real-time bidirectional communication
- **Nodemailer**: Email sending
- **Multer**: File upload handling
- **CORS**: Cross-origin resource sharing

### DevOps & Tools
- **Vite**: Build tool for the frontend
- **Dotenv**: Environment variable management
- **Git**: Version control

## 📋 Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- MongoDB (local installation or cloud instance like MongoDB Atlas)
- Git

## 🔧 Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/piyush/doctor-appointment-system.git
cd doctor-appointment-system
```

### 2. Backend Setup
```bash
cd server
npm install
```

Create a `.env` file in the server directory with the following variables:
```env
PORT=5015
JWT_SECRET=your_jwt_secret_key
MONGODB_URI=mongodb://localhost:27017/doctorappointment
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password
REACT_FORMIK_SECRET=your_formspree_secret
```

Start the backend server:
```bash
npm start
```

### 3. Frontend Setup
```bash
cd ../client
npm install
```

Create a `.env` file in the client directory (if needed for additional configurations).

Start the frontend development server:
```bash
npm start
```

### 4. Database Setup
Ensure MongoDB is running on your system. The application will automatically create the necessary collections.

## 🚀 Usage

1. **Access the Application**: Open your browser and navigate to `http://localhost:3000`
2. **Register**: Create a new account as a Patient, Doctor, or Admin
3. **Login**: Use your credentials to log in
4. **Explore Features**:
   - Patients: Browse doctors, book appointments, view notifications
   - Doctors: Apply for doctor role, manage appointments
   - Admins: Access dashboard to manage users, doctors, and appointments

## 📡 API Endpoints

### User Routes
- `POST /api/user/register` - Register a new user
- `POST /api/user/login` - User login
- `GET /api/user/getallusers` - Get all users (Admin only)
- `PUT /api/user/updateprofile` - Update user profile
- `PUT /api/user/changepassword` - Change password
- `DELETE /api/user/deleteuser` - Delete user (Admin only)
- `POST /api/user/forgotpassword` - Forgot password
- `POST /api/user/resetpassword/:id/:token` - Reset password

### Doctor Routes
- `GET /api/doctor/getalldoctors` - Get all verified doctors
- `GET /api/doctor/getnotdoctors` - Get doctor applications (Admin only)
- `POST /api/doctor/applyfordoctor` - Apply to become a doctor
- `PUT /api/doctor/acceptdoctor` - Accept doctor application (Admin only)
- `PUT /api/doctor/rejectdoctor` - Reject doctor application (Admin only)
- `DELETE /api/doctor/deletedoctor` - Delete doctor (Admin only)

### Appointment Routes
- `GET /api/appointment/getallappointments` - Get all appointments
- `POST /api/appointment/bookappointment` - Book a new appointment
- `PUT /api/appointment/completed` - Mark appointment as completed

### Notification Routes
- `GET /api/notification/getallnotifs` - Get all notifications for a user

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the ISC License - see the [server/LICENSE](server/LICENSE) file for details.

## 👨‍💻 Author

- **Piyush Kumar**
- Email: piyushpriyankakumar5002@gmail.com

## 🙏 Acknowledgments

- Built with modern web technologies
- Inspired by real-world healthcare management systems
- Thanks to the open-source community for the amazing tools and libraries
