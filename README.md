# Amazon Clone Backend

A secure backend API powering the Amazon Clone application. It manages payment processing with Stripe, user authentication, order storage, and communication with Firebase services.

---

## Features

### Authentication
- Firebase Authentication
- User Verification

### Stripe Integration
- Create Payment Intents
- Secure Payment Processing

### Orders
- Store Customer Orders
- Retrieve Order History

### Security
- Environment Variables
- Stripe Secret Key Protection

---

## Technologies Used

- Firebase
- Cloud Firestore
- Stripe API

---

## Project Structure

```
functions
│
├── index.js
├── package.json
└── firebase.json
```

---

## Installation

Clone repository

```bash
git clone https://github.com/ZMTewodros/amazon-clone-back-end.git
```

Install dependencies

```bash
npm install
```

Run locally

```bash
npm run dev
```

---


---

## API Endpoints

### Payment

| Method | Endpoint |
|---------|----------|
| POST | /payments/create |

---

## Deployment

Backend can be deployed using:

- Firebase Cloud Functions
- Google Cloud

---

## Security

- Stripe Secret Key
- Firebase Authentication
- HTTPS Requests

---

## Future Improvements

- Product Management
- Inventory System
- Admin Dashboard
- Analytics
- Email Notifications

---

## Author

**Tewodros Melkamu**

GitHub: https://github.com/ZMTewodros

LinkedIn: https://www.linkedin.com/in/tewodros-melkamu-32987436b

---

## License

MIT License
