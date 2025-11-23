# Task 6: Contact Form with JavaScript Validation

## Overview

Created a functional contact form with client-side validation using HTML, CSS, and JavaScript as part of the Elevate Labs Web Development Internship program.

## Features Implemented

### Form Fields

- **Name Input**: Text field for user's full name
- **Email Input**: Email field with proper format validation
- **Message Textarea**: Multi-line text area for user messages
- **Submit Button**: Triggers form validation and submission

### Validation Rules

#### Name Field

- Cannot be empty (required field)
- Must be at least 2 characters long
- Real-time validation on blur (when user leaves the field)

#### Email Field

- Cannot be empty (required field)
- Must match valid email format using regex pattern: `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`
- Validates proper email structure (user@domain.extension)

#### Message Field

- Cannot be empty (required field)
- Must contain at least 10 characters
- Ensures meaningful message content

### User Feedback

- **Error Messages**: Display specific error text below each invalid field
- **Visual Indicators**: Red border on invalid fields
- **Success Message**: Green notification box appears when form is successfully submitted
- **Form Reset**: All fields clear after successful submission

### Technical Implementation

- Pure JavaScript (no frameworks or libraries)
- Event listeners for form submission and field blur events
- Prevents default form submission to handle validation
- Client-side validation only (no backend integration)
- Responsive design that works on mobile and desktop

## Edge Cases Handled

- Empty input fields
- Invalid email formats
- Special characters in inputs
- Minimum length requirements
- Form submission prevention when validation fails

## Technologies Used

- **HTML5**: Structure and semantic markup
- **CSS3**: Styling and layout
- **JavaScript (ES5)**: Form validation logic and DOM manipulation

## How to Use

1. Open the HTML file in any modern web browser
2. Fill out all three required fields
3. Click "Send Message" button
4. Form will validate inputs and show errors if any
5. Success message appears when all validations pass

## Files

- `index.html` - Complete single-file implementation with embedded CSS and JavaScript

## Learning Outcomes

- Form handling and validation techniques
- Regular expressions for email validation
- DOM manipulation and event handling
- User experience considerations
- Client-side validation best practices
