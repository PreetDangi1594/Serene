# Serene - Women's Safety Platform

A comprehensive web application designed to enhance women's safety through real-time location sharing, emergency contacts, and 24/7 support features.

## Features

- **GPS Tracking**: Share your location with trusted contacts in real-time
- **Emergency Contacts**: Manage and quickly access emergency contacts
- **24/7 Support Chat**: Connect with support team anytime
- **User Authentication**: Secure sign-up and sign-in with Firebase
- **Location Services**: Get current location and address information
- **Responsive Design**: Works on desktop and mobile devices

## Tech Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Backend**: Firebase (Authentication, Firestore, Hosting)
- **Location Services**: Google Maps API, Geolocation API
- **Styling**: Custom CSS with AOS (Animate On Scroll)
- **Icons**: FontAwesome

## Prerequisites

- Node.js (v14 or higher)
- Firebase CLI
- Google Maps API Key (optional, for enhanced location features)

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd serene-women-safety
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Install Firebase CLI globally** (if not already installed)
   ```bash
   npm install -g firebase-tools
   ```

4. **Login to Firebase**
   ```bash
   firebase login
   ```

## Configuration

### Firebase Setup

1. **Create a Firebase project** at [Firebase Console](https://console.firebase.google.com/)

2. **Enable Authentication**:
   - Go to Authentication > Sign-in method
   - Enable Email/Password authentication
   - Optionally enable Google Sign-in

3. **Enable Firestore Database**:
   - Go to Firestore Database
   - Create database in test mode (for development)

4. **Update Firebase Configuration**:
   - Replace the Firebase config in all HTML files with your project's config
   - The current config is for demonstration purposes

### Google Maps API (Optional)

For enhanced location features, get a Google Maps API key:

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing one
3. Enable Maps JavaScript API and Geocoding API
4. Create credentials (API key)
5. Replace `YOUR_GOOGLE_MAPS_API_KEY` in `public/index.js`

## Development

### Local Development

1. **Start local development server**
   ```bash
   npm start
   # or
   firebase serve --only hosting
   ```

2. **Open your browser** and navigate to `http://localhost:5000`

### Build and Deploy

1. **Build the project** (for static sites, this just validates the structure)
   ```bash
   npm run build
   ```

2. **Deploy to Firebase Hosting**
   ```bash
   npm run deploy
   # or
   firebase deploy --only hosting
   ```

3. **Deploy everything** (hosting + functions)
   ```bash
   npm run deploy:all
   # or
   firebase deploy
   ```

## Project Structure

```
serene-women-safety/
├── public/                 # Static files for hosting
│   ├── index.html         # Home page
│   ├── signup.html        # Sign up page
│   ├── signin.html        # Sign in page
│   ├── contact.html       # Emergency contacts page
│   ├── location.html      # Location services page
│   ├── style.css          # Main stylesheet
│   ├── index.js           # Main JavaScript file
│   ├── signup.js          # Sign up functionality
│   ├── signin.js          # Sign in functionality
│   ├── contact.js         # Contact management
│   ├── location.js        # Location services
│   └── Images/            # Image assets
├── functions/             # Firebase Cloud Functions
├── firebase.json          # Firebase configuration
├── .firebaserc           # Firebase project settings
├── package.json           # Project dependencies
└── README.md             # This file
```

## Features in Detail

### Authentication
- Email/password sign-up and sign-in
- User data stored in Firestore
- Session management with localStorage

### Location Services
- Real-time GPS location tracking
- Address reverse geocoding
- Location sharing with contacts
- Google Maps integration

### Emergency Contacts
- Add, edit, and manage emergency contacts
- Quick access to important numbers
- Contact information stored in Firestore

### Support Chat
- 24/7 chat interface
- Real-time messaging simulation
- Support team responses

## Security Considerations

- Firebase Authentication for user management
- Firestore security rules (configure in Firebase Console)
- HTTPS enforced in production
- Input validation on all forms

## Environment Variables

Create a `.env` file in the root directory for local development:

```env
FIREBASE_API_KEY=your_api_key
FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
FIREBASE_PROJECT_ID=your_project_id
FIREBASE_STORAGE_BUCKET=your_project.appspot.com
FIREBASE_MESSAGING_SENDER_ID=your_sender_id
FIREBASE_APP_ID=your_app_id
GOOGLE_MAPS_API_KEY=your_google_maps_api_key
```

## Troubleshooting

### Common Issues

1. **Blank screen after deployment**
   - Check Firebase hosting configuration in `firebase.json`
   - Verify all file paths are relative (not absolute)
   - Check browser console for JavaScript errors

2. **Authentication not working**
   - Verify Firebase configuration in HTML files
   - Check if Authentication is enabled in Firebase Console
   - Ensure Firestore rules allow read/write access

3. **Location services not working**
   - Check if HTTPS is enabled (required for geolocation)
   - Verify Google Maps API key is valid
   - Check browser permissions for location access

### Debug Mode

Enable debug logging by adding this to your browser console:
```javascript
localStorage.setItem('debug', 'true');
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support and questions:
- Create an issue in the GitHub repository
- Contact the development team
- Check the Firebase documentation for technical issues

## Roadmap

- [ ] Push notifications for emergency alerts
- [ ] Integration with emergency services APIs
- [ ] Offline functionality
- [ ] Multi-language support
- [ ] Advanced location tracking features
- [ ] Integration with wearable devices

---

**Note**: This is a demonstration project. For production use, ensure all security measures are properly implemented and tested.





"# Serene" 
