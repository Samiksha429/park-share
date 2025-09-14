# ParkKaro Testing Guide & Acceptance Checklist

This document provides comprehensive testing procedures and acceptance criteria for the ParkKaro peer-to-peer parking marketplace application.

## 🧪 Testing Strategy

### Test Categories
1. **Unit Tests** - Individual component and function testing
2. **Integration Tests** - Component interaction and API integration
3. **End-to-End Tests** - Complete user workflows
4. **Security Tests** - Authentication, authorization, and data protection
5. **Performance Tests** - Load testing and optimization validation
6. **Manual Tests** - User experience and edge case validation

## 📋 Pre-Testing Setup

### Environment Preparation
```bash
# Install testing dependencies
npm install --save-dev @testing-library/react @testing-library/jest-dom @testing-library/user-event
npm install --save-dev vitest jsdom
npm install --save-dev @firebase/rules-unit-testing

# Set up test environment variables
cp .env .env.test
# Update .env.test with test Firebase project credentials
```

### Test Configuration
Create `vitest.config.js`:
```javascript
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.js'],
  },
})
```

## 🔧 Unit Tests

### Authentication Context Tests
```javascript
// src/context/__tests__/AuthContext.test.jsx
import { render, screen, waitFor } from '@testing-library/react'
import { AuthProvider, useAuth } from '../AuthContext'
import { vi } from 'vitest'

// Mock Firebase
vi.mock('../services/firebase', () => ({
  auth: {},
  db: {},
  storage: {}
}))

describe('AuthContext', () => {
  test('provides authentication state', async () => {
    // Test authentication state management
  })
  
  test('handles login/logout', async () => {
    // Test login/logout functionality
  })
})
```

### Component Tests
```javascript
// src/components/__tests__/ListingCard.test.jsx
import { render, screen } from '@testing-library/react'
import { BrowserRouter } from 'react-router-dom'
import ListingCard from '../ListingCard'

const mockListing = {
  id: 'test-listing',
  title: 'Test Parking Spot',
  location: { address: 'Test Address' },
  hourlyRate: 50,
  // ... other required fields
}

describe('ListingCard', () => {
  test('renders listing information correctly', () => {
    render(
      <BrowserRouter>
        <ListingCard listing={mockListing} />
      </BrowserRouter>
    )
    
    expect(screen.getByText('Test Parking Spot')).toBeInTheDocument()
    expect(screen.getByText('₹50/hour')).toBeInTheDocument()
  })
})
```

### Utility Function Tests
```javascript
// src/utils/__tests__/storageUtils.test.js
import { validateFile, formatFileSize, isBase64 } from '../storageUtils'

describe('Storage Utils', () => {
  test('validates file types correctly', () => {
    const validFile = new File(['test'], 'test.jpg', { type: 'image/jpeg' })
    const result = validateFile(validFile)
    expect(result.isValid).toBe(true)
  })
  
  test('formats file sizes correctly', () => {
    expect(formatFileSize(1024)).toBe('1 KB')
    expect(formatFileSize(1048576)).toBe('1 MB')
  })
  
  test('detects base64 strings', () => {
    expect(isBase64('data:image/jpeg;base64,/9j/4AAQ')).toBe(true)
    expect(isBase64('https://example.com/image.jpg')).toBe(false)
  })
})
```

## 🔗 Integration Tests

### Firebase Integration Tests
```javascript
// src/services/__tests__/firebase.test.js
import { initializeTestApp, clearFirestoreData } from '@firebase/rules-unit-testing'
import { doc, setDoc, getDoc } from 'firebase/firestore'

describe('Firebase Integration', () => {
  let testApp, testDb
  
  beforeEach(async () => {
    testApp = initializeTestApp({
      projectId: 'test-project',
      auth: { uid: 'test-user' }
    })
    testDb = testApp.firestore()
  })
  
  afterEach(async () => {
    await clearFirestoreData({ projectId: 'test-project' })
    await testApp.delete()
  })
  
  test('creates user document', async () => {
    const userRef = doc(testDb, 'users', 'test-user')
    await setDoc(userRef, { name: 'Test User' })
    
    const userDoc = await getDoc(userRef)
    expect(userDoc.exists()).toBe(true)
    expect(userDoc.data().name).toBe('Test User')
  })
})
```

### API Integration Tests
```javascript
// src/services/__tests__/api.test.js
import axios from 'axios'
import { vi } from 'vitest'

vi.mock('axios')

describe('External API Integration', () => {
  test('Nominatim geocoding works', async () => {
    const mockResponse = {
      data: [{
        lat: '28.6139',
        lon: '77.2090',
        display_name: 'New Delhi, India'
      }]
    }
    
    axios.get.mockResolvedValue(mockResponse)
    
    // Test geocoding functionality
  })
})
```

## 🎭 End-to-End Tests

### User Registration Flow
```javascript
// e2e/auth.spec.js
import { test, expect } from '@playwright/test'

test.describe('Authentication Flow', () => {
  test('user can register and complete KYC', async ({ page }) => {
    await page.goto('/')
    
    // Click login button
    await page.click('[data-testid="login-button"]')
    
    // Mock Google OAuth (in test environment)
    await page.click('[data-testid="google-signin"]')
    
    // Should redirect to profile for KYC
    await expect(page).toHaveURL('/profile')
    
    // Fill KYC form
    await page.fill('[data-testid="full-name"]', 'Test User')
    await page.fill('[data-testid="aadhaar-number"]', '123456789012')
    
    // Upload documents (mock file upload)
    await page.setInputFiles('[data-testid="aadhaar-front"]', 'test-files/aadhaar.jpg')
    
    // Submit KYC
    await page.click('[data-testid="submit-kyc"]')
    
    // Verify success message
    await expect(page.locator('[data-testid="kyc-success"]')).toBeVisible()
  })
})
```

### Booking Flow Test
```javascript
// e2e/booking.spec.js
test('complete booking flow', async ({ page }) => {
  // Login as verified user
  await loginAsUser(page, 'verified-user')
  
  // Search for parking spot
  await page.goto('/')
  await page.fill('[data-testid="search-input"]', 'Connaught Place')
  await page.press('[data-testid="search-input"]', 'Enter')
  
  // Select a listing
  await page.click('[data-testid="listing-card"]:first-child')
  
  // Fill booking form
  await page.fill('[data-testid="start-date"]', '2024-01-15')
  await page.fill('[data-testid="start-time"]', '10:00')
  await page.fill('[data-testid="end-time"]', '12:00')
  await page.fill('[data-testid="vehicle-number"]', 'DL01AB1234')
  
  // Submit booking
  await page.click('[data-testid="book-now"]')
  
  // Verify booking confirmation
  await expect(page.locator('[data-testid="booking-success"]')).toBeVisible()
  await expect(page.locator('[data-testid="qr-code"]')).toBeVisible()
})
```

## 🔒 Security Tests

### Authentication Security
```javascript
// security/auth.test.js
describe('Authentication Security', () => {
  test('prevents unauthorized access to admin routes', async () => {
    // Test that non-admin users cannot access /admin
  })
  
  test('validates JWT tokens properly', async () => {
    // Test token validation and expiration
  })
  
  test('prevents CSRF attacks', async () => {
    // Test CSRF protection
  })
})
```

### Data Security Tests
```javascript
describe('Data Security', () => {
  test('Aadhaar numbers are properly hashed', () => {
    // Test Aadhaar hashing implementation
  })
  
  test('sensitive data is not exposed in API responses', () => {
    // Test data sanitization
  })
})
```

## ⚡ Performance Tests

### Load Testing
```javascript
// performance/load.test.js
import { check } from 'k6'
import http from 'k6/http'

export let options = {
  stages: [
    { duration: '2m', target: 100 }, // Ramp up
    { duration: '5m', target: 100 }, // Stay at 100 users
    { duration: '2m', target: 0 },   // Ramp down
  ],
}

export default function () {
  let response = http.get('https://your-app.firebaseapp.com/')
  check(response, {
    'status is 200': (r) => r.status === 200,
    'response time < 2s': (r) => r.timings.duration < 2000,
  })
}
```

## 📝 Manual Testing Checklist

### ✅ Authentication & Authorization

#### User Registration
- [ ] Google Sign-in works correctly
- [ ] User profile is created in Firestore
- [ ] Redirect to KYC form for new users
- [ ] Error handling for failed authentication

#### KYC Verification
- [ ] Aadhaar validation (Verhoeff checksum)
- [ ] Document upload (both Firebase Storage and base64 fallback)
- [ ] Form validation prevents invalid submissions
- [ ] Admin can approve/reject KYC applications
- [ ] Status updates reflect in user profile
- [ ] Resubmission works after rejection

#### Admin Access
- [ ] Only admin users can access `/admin` route
- [ ] Admin dashboard loads with correct data
- [ ] Non-admin users are redirected from admin routes

### ✅ Parking Spot Management

#### Adding Spots
- [ ] Location picker works with map integration
- [ ] Photo upload with compression and validation
- [ ] All form fields validate correctly
- [ ] Spot appears in owner's dashboard
- [ ] Spot becomes searchable immediately

#### Editing Spots
- [ ] Existing data loads correctly in edit form
- [ ] Changes save and update in real-time
- [ ] Photo replacement works
- [ ] Deactivation removes from search results

### ✅ Search & Discovery

#### Map Search
- [ ] Map loads with current location
- [ ] Listings appear as markers on map
- [ ] Marker colors reflect pricing tiers
- [ ] Clicking marker shows listing popup
- [ ] Map updates in real-time as listings change

#### Location Search
- [ ] Nominatim API integration works
- [ ] Search suggestions appear as user types
- [ ] Selecting suggestion centers map correctly
- [ ] Search works without API key

#### Filters
- [ ] Vehicle type filter works
- [ ] Price range filter updates results
- [ ] Feature filters (covered, security, etc.)
- [ ] Rating filter shows appropriate results
- [ ] Multiple filters work together

### ✅ Booking System

#### Availability Check
- [ ] Conflict detection prevents double booking
- [ ] Real-time availability updates
- [ ] Calendar shows blocked dates
- [ ] Time slot validation works

#### Booking Creation
- [ ] Form validation prevents invalid bookings
- [ ] Duration calculation is accurate
- [ ] Total amount calculation is correct
- [ ] Vehicle information is captured
- [ ] Contact details are pre-filled

#### Booking Confirmation
- [ ] QR code generates correctly
- [ ] Verification code is unique
- [ ] Booking details are accurate
- [ ] Email/SMS notifications (if implemented)
- [ ] Booking appears in user's bookings list

#### Booking Management
- [ ] Users can view their bookings
- [ ] Owners can see incoming bookings
- [ ] Cancellation works within allowed timeframe
- [ ] Status updates (confirmed → active → completed)
- [ ] Verification at parking spot works

### ✅ Admin Dashboard

#### KYC Management
- [ ] All pending applications are visible
- [ ] Search and filter functionality works
- [ ] Document viewer opens correctly
- [ ] Approval/rejection updates user status
- [ ] Remarks are saved with decisions

#### Platform Analytics
- [ ] User statistics are accurate
- [ ] Booking metrics update in real-time
- [ ] Revenue calculations are correct
- [ ] Charts and graphs display properly

### ✅ Real-time Features

#### Live Updates
- [ ] New listings appear without refresh
- [ ] Booking status changes update immediately
- [ ] KYC status updates reflect instantly
- [ ] Map markers update in real-time

#### Notifications
- [ ] In-app notifications work
- [ ] Toast messages appear for actions
- [ ] Error messages are clear and helpful
- [ ] Success confirmations are visible

### ✅ Mobile Responsiveness

#### Layout
- [ ] All pages work on mobile devices
- [ ] Navigation is touch-friendly
- [ ] Forms are easy to fill on mobile
- [ ] Maps are interactive on touch devices

#### Performance
- [ ] App loads quickly on mobile networks
- [ ] Images are optimized for mobile
- [ ] Scrolling is smooth
- [ ] Touch gestures work correctly

### ✅ Error Handling

#### Network Issues
- [ ] Offline state is handled gracefully
- [ ] Connection errors show appropriate messages
- [ ] Retry mechanisms work
- [ ] Cached data is used when available

#### Validation Errors
- [ ] Form validation messages are clear
- [ ] File upload errors are descriptive
- [ ] Booking conflicts are explained
- [ ] Invalid data is rejected with helpful messages

#### System Errors
- [ ] 404 pages show helpful content
- [ ] 500 errors are logged and reported
- [ ] Fallback UI appears for broken components
- [ ] Error boundaries prevent app crashes

### ✅ Security & Privacy

#### Data Protection
- [ ] Aadhaar numbers are never stored in plaintext
- [ ] Personal documents are access-controlled
- [ ] User data is not exposed to other users
- [ ] Admin access is properly restricted

#### Input Validation
- [ ] All forms validate input server-side
- [ ] SQL injection is prevented
- [ ] XSS attacks are mitigated
- [ ] File uploads are validated and sanitized

## 🚀 Performance Benchmarks

### Load Time Targets
- [ ] Initial page load < 3 seconds
- [ ] Map rendering < 2 seconds
- [ ] Search results < 1 second
- [ ] Form submissions < 2 seconds

### Scalability Tests
- [ ] 100 concurrent users supported
- [ ] 1000+ listings load efficiently
- [ ] Real-time updates work with multiple users
- [ ] Database queries are optimized

## 🔧 Browser Compatibility

### Desktop Browsers
- [ ] Chrome (latest 2 versions)
- [ ] Firefox (latest 2 versions)
- [ ] Safari (latest 2 versions)
- [ ] Edge (latest 2 versions)

### Mobile Browsers
- [ ] Chrome Mobile (Android)
- [ ] Safari Mobile (iOS)
- [ ] Samsung Internet
- [ ] Firefox Mobile

## 📊 Acceptance Criteria

### Minimum Viable Product (MVP)
- [ ] User registration and KYC verification
- [ ] Parking spot listing and management
- [ ] Search and discovery with map integration
- [ ] Booking system with conflict detection
- [ ] Admin dashboard for KYC approval
- [ ] Real-time updates and notifications
- [ ] Mobile-responsive design
- [ ] Security and data protection

### Production Readiness
- [ ] All security tests pass
- [ ] Performance benchmarks are met
- [ ] Error handling is comprehensive
- [ ] Documentation is complete
- [ ] Deployment process is documented
- [ ] Monitoring and logging are set up
- [ ] Backup and recovery procedures exist

### User Experience
- [ ] Intuitive navigation and user flow
- [ ] Clear error messages and feedback
- [ ] Fast and responsive interactions
- [ ] Accessible design (WCAG guidelines)
- [ ] Consistent visual design
- [ ] Help documentation available

## 🎯 Test Execution

### Automated Testing
```bash
# Run unit tests
npm test

# Run integration tests
npm run test:integration

# Run E2E tests
npm run test:e2e

# Run performance tests
npm run test:performance

# Generate coverage report
npm run test:coverage
```

### Manual Testing Checklist
1. **Pre-Testing Setup**
   - [ ] Test environment is configured
   - [ ] Test data is prepared
   - [ ] All dependencies are installed

2. **Execute Test Cases**
   - [ ] Follow each checklist item systematically
   - [ ] Document any issues found
   - [ ] Verify fixes before marking complete

3. **Post-Testing**
   - [ ] All critical issues are resolved
   - [ ] Performance meets benchmarks
   - [ ] Security requirements are satisfied
   - [ ] User acceptance criteria are met

## 📋 Test Reports

### Daily Testing Report Template
```
Date: [Date]
Tester: [Name]
Environment: [Dev/Staging/Production]

Tests Executed:
- [ ] Authentication Flow
- [ ] Booking System
- [ ] Admin Dashboard
- [ ] Map Integration
- [ ] Mobile Responsiveness

Issues Found:
1. [Issue Description] - Priority: [High/Medium/Low]
2. [Issue Description] - Priority: [High/Medium/Low]

Overall Status: [Pass/Fail/Blocked]
Notes: [Additional observations]
```

### Bug Report Template
```
Title: [Brief description]
Priority: [Critical/High/Medium/Low]
Environment: [Browser/Device/OS]
Steps to Reproduce:
1. [Step 1]
2. [Step 2]
3. [Step 3]

Expected Result: [What should happen]
Actual Result: [What actually happened]
Screenshots: [Attach if applicable]
Additional Notes: [Any other relevant information]
```

## 🎉 Sign-off Criteria

The ParkKaro application is ready for production when:

1. **All automated tests pass** (Unit, Integration, E2E)
2. **Manual testing checklist is 100% complete**
3. **Security audit passes** with no critical vulnerabilities
4. **Performance benchmarks are met** consistently
5. **User acceptance testing** is completed successfully
6. **Documentation is complete** and up-to-date
7. **Deployment process** has been tested and validated
8. **Monitoring and alerting** systems are in place

---

**Testing is crucial for delivering a reliable, secure, and user-friendly parking marketplace. This comprehensive testing strategy ensures all aspects of the application work correctly before going live.**

# ParkShare Testing Guide

This document provides comprehensive testing procedures for the ParkShare application, including sample data, debugging steps, and common troubleshooting scenarios.

## Table of Contents
1. [Setup and Prerequisites](#setup-and-prerequisites)
2. [Sample Test Data](#sample-test-data)
3. [Feature Testing Procedures](#feature-testing-procedures)
4. [Debugging Guide](#debugging-guide)
5. [Common Issues and Solutions](#common-issues-and-solutions)
6. [Performance Testing](#performance-testing)

## Setup and Prerequisites

### Environment Setup
1. **Firebase Project**: Ensure `park-karo-294` project is active
2. **Authentication**: Google Sign-in enabled in Firebase Console
3. **Firestore Database**: Created with updated security rules
4. **Environment Variables**: Check `.env` file has correct Firebase config

### Development Tools
- Browser Developer Tools (Console, Network, Application tabs)
- Firebase Console for monitoring
- React Developer Tools extension

### Test Accounts
Create test accounts with different KYC statuses:
- **Test User 1**: KYC approved (for full functionality testing)
- **Test User 2**: KYC pending (for workflow testing)
- **Test User 3**: KYC not submitted (for onboarding testing)

## Sample Test Data

### Valid Aadhaar Numbers (for testing)
Use these test Aadhaar numbers that pass Verhoeff checksum validation:
- `123456789012` (12-digit test number)
- `234567890123` (12-digit test number)
- `345678901234` (12-digit test number)

### Sample Parking Spot Data
```javascript
{
  address: "Connaught Place, New Delhi, Delhi 110001",
  fromTime: "09:00",
  toTime: "18:00",
  pricePerHour: 50,
  cctv: true,
  gated: false,
  authorizedPremises: true,
  location: {
    coordinates: {
      lat: 28.6315,
      lng: 77.2167
    }
  }
}
```

### Sample Location Searches
Test these location queries in the search box:
- "Connaught Place, Delhi"
- "India Gate, New Delhi"
- "Cyber City, Gurgaon"
- "Sector 18, Noida"

## Feature Testing Procedures

### 1. Authentication Testing

#### Google Sign-in
1. Navigate to `/login`
2. Click "Sign in with Google"
3. **Expected**: Redirect to Google OAuth, then back to dashboard
4. **Debug**: Check console for Firebase auth errors

#### User Profile Creation
1. After first login, check if user document is created in Firestore
2. **Expected**: Document in `users/{uid}` collection
3. **Debug**: Check Firestore console and browser network tab

### 2. KYC Verification Testing

#### KYC Form Submission
1. Navigate to `/profile`
2. Fill KYC form with test data:
   - Full Name: "Test User"
   - Phone: "9876543210"
   - Aadhaar: Use valid test number from above
   - Upload sample images (any JPG/PNG files)
3. **Expected**: Form submits successfully, status shows "Pending"
4. **Debug**: Check console logs for validation errors

#### Aadhaar Validation
1. Test with invalid Aadhaar: `123456789000`
2. **Expected**: Validation error message
3. Test with valid Aadhaar: `123456789012`
4. **Expected**: Validation passes
5. **Debug**: Check console for Verhoeff checksum logs

### 3. Parking Spot Management

#### Creating Parking Spots
1. Navigate to `/add-spot`
2. Fill form with sample data above
3. **Expected**: Spot created successfully, redirects to dashboard
4. **Debug**: Check Firestore console for new document in `parkingSpots`

#### Dashboard Visibility
1. Navigate to `/dashboard`
2. **Expected**: Dashboard loads without blackout, shows created spots
3. **Debug**: Check z-index styling and console for loading errors

### 4. Location Search Testing

#### Home Page Search
1. Navigate to `/` (home page)
2. Type "Connaught Place" in search box
3. **Expected**: Dropdown appears with location suggestions
4. Click on a suggestion
5. **Expected**: Search query updates, map center changes
6. **Debug**: Check network tab for Nominatim API calls

#### MapSearch Component
1. Navigate to `/bookings` (if MapSearch is used there)
2. Test search functionality
3. **Expected**: Real-time location search with map updates
4. **Debug**: Check console for API errors and map rendering

### 5. Booking Flow Testing

#### KYC Check in Booking
1. Ensure test user has KYC status other than "approved"
2. Try to book a parking spot
3. **Expected**: KYC verification step appears first
4. **Debug**: Check console for KYC status retrieval

#### Complete Booking Flow
1. Use KYC-approved test account
2. Select a parking spot and click "Book"
3. Fill booking details:
   - Date: Tomorrow's date
   - Time: Current time + 2 hours
   - Duration: 2 hours
4. **Expected**: Booking completes, QR code generated
5. **Debug**: Check Firestore for new booking document

## Debugging Guide

### Console Logging
The application includes comprehensive debug logging. Look for these patterns:
- `🔍` - Debug information
- `✅` - Success operations
- `❌` - Error conditions

### Common Debug Scenarios

#### Firebase Connection Issues
```javascript
// Check in browser console
console.log('Firebase config:', firebase.apps[0].options);
console.log('Auth state:', firebase.auth().currentUser);
```

#### Firestore Permission Errors
1. Check Firestore rules in Firebase Console
2. Verify user authentication state
3. Check document structure matches rules

#### Location Search Not Working
1. Check network tab for Nominatim API calls
2. Verify CORS is not blocking requests
3. Check console for axios errors

### Browser Developer Tools Setup
1. **Console Tab**: Monitor debug logs and errors
2. **Network Tab**: Check API calls and Firebase requests
3. **Application Tab**: 
   - Local Storage: Check for cached data
   - Session Storage: Verify auth tokens
   - IndexedDB: Firebase offline data

## Common Issues and Solutions

### Issue: "Missing or insufficient permissions"
**Solution**: 
1. Check Firestore rules are deployed
2. Verify user is authenticated
3. Ensure document structure matches rule requirements

### Issue: Aadhaar validation always fails
**Solution**:
1. Use test Aadhaar numbers provided above
2. Check console for Verhoeff checksum logs
3. Verify `VITE_RELAX_AADHAAR_VALIDATION=true` in `.env` for development

### Issue: Dashboard shows blank/black screen
**Solution**:
1. Check z-index CSS properties
2. Verify Firestore data is loading
3. Check for JavaScript errors in console

### Issue: Location search returns no results
**Solution**:
1. Check internet connection
2. Verify Nominatim API is accessible
3. Try different search terms (Indian locations work best)

### Issue: Booking flow gets stuck
**Solution**:
1. Check KYC status in Firestore
2. Verify all required fields are filled
3. Check console for validation errors

## Performance Testing

### Load Testing Scenarios
1. **Multiple Users**: Test with 5+ concurrent users
2. **Large Data Sets**: Create 50+ parking spots
3. **Search Performance**: Test search with various queries
4. **Real-time Updates**: Test multiple users updating data simultaneously

### Monitoring Points
- Firebase quota usage
- API call frequency (Nominatim)
- Bundle size and load times
- Memory usage in browser

## Test Checklist

### Pre-Deployment Checklist
- [ ] All authentication flows work
- [ ] KYC form validation passes
- [ ] Parking spot creation succeeds
- [ ] Dashboard loads correctly
- [ ] Location search functions
- [ ] Booking flow completes
- [ ] Firestore rules are secure
- [ ] Console shows no critical errors

### Post-Deployment Verification
- [ ] Production Firebase config is correct
- [ ] All API endpoints are accessible
- [ ] User registration works
- [ ] Data persistence is working
- [ ] Real-time updates function
- [ ] Mobile responsiveness verified

## Automated Testing Commands

### Run Development Server
```bash
npm run dev
```

### Build for Production
```bash
npm run build
```

### Preview Production Build
```bash
npm run preview
```

## Support and Troubleshooting

### Debug Mode Activation
Set environment variable for enhanced debugging:
```bash
VITE_DEBUG_MODE=true
VITE_RELAX_AADHAAR_VALIDATION=true
```

### Firebase Emulator (Optional)
For local testing without affecting production:
```bash
firebase emulators:start --only firestore,auth
```

### Contact Information
For technical issues:
1. Check browser console first
2. Verify Firebase Console for backend issues
3. Review this testing guide for common solutions

---

**Last Updated**: September 2024  
**Version**: 1.0.0  
**Tested With**: React 18, Firebase 10.3.1, Chrome 118+
