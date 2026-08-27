# 🏡 Airbnb Clone

A full-stack **Airbnb-inspired property listing web application** built using the **MERN Stack**. Users can explore different properties, view listing details, create listings, and manage their stays through a simple and responsive interface.

The project is built to understand how a real-world full-stack application works, from frontend UI to backend APIs and MongoDB database integration.

## 🚀 Live Demo

🔗 **Live Demo:** https://airnest-airbnb.onrender.com/listings

🔗 **GitHub Repository:** https://github.com/faiz-dev19/Airnest-airbnb-

---

## 📌 About The Project

This project is an Airbnb-inspired accommodation platform where users can browse available properties from different locations.

Each property contains information such as:

• Property title
• Description
• Property image
• Price per night
• Location
• Country

The application follows a full-stack architecture where the frontend communicates with the backend through REST APIs, while MongoDB is used to store application data.

---

## ✨ Features

### 🏠 Property Listings

Users can browse multiple properties displayed in a clean card-based layout.

### 🔍 Property Details

Users can open an individual listing and view complete information about the property.

### ➕ Create Listing

Users can add a new property by providing details such as title, description, image, price, location, and country.

### ✏️ Edit Listing

Property information can be updated when required.

### 🗑️ Delete Listing

Users can remove listings from the application.

### 🔐 Authentication

User authentication can be implemented using secure login and registration functionality.

### 📱 Responsive Design

The interface is designed to work across desktop, tablet, and mobile screen sizes.

### 🗺️ Location-Based Listings

Listings contain location and country information to make properties easier to identify.

---

## 🛠️ Technologies Used

### Frontend

• HTML5
• CSS3
• JavaScript
• React.js
• Tailwind CSS / Bootstrap

### Backend

• Node.js
• Express.js

### Database

• MongoDB
• MongoDB Atlas

### Tools & Services

• Git
• GitHub
• VS Code
• Postman
• Unsplash

---

## 🏗️ Project Architecture

```text
                 ┌─────────────────┐
                 │     User        │
                 └────────┬────────┘
                          │
                          ▼
                 ┌─────────────────┐
                 │ React Frontend  │
                 └────────┬────────┘
                          │
                     REST API
                          │
                          ▼
                 ┌─────────────────┐
                 │ Express + Node  │
                 │     Backend     │
                 └────────┬────────┘
                          │
                          ▼
                 ┌─────────────────┐
                 │    MongoDB      │
                 │    Database     │
                 └─────────────────┘
```

The user interacts with the React frontend.

The frontend sends requests to the Express/Node.js backend.

The backend processes the request and communicates with MongoDB.

MongoDB stores and returns the application data.

---

## 📂 Project Structure

```text
airbnb-clone/
│
├── controllers/
│   └── listingController.js
│
├── models/
│   ├── listing.js
│   └── user.js
│
├── routes/
│   ├── listingRoutes.js
│   └── userRoutes.js
│
├── views/
│   ├── listings/
│   └── users/
│
├── public/
│   ├── css/
│   └── js/
│
├── middleware/
│
├── utils/
│
├── .env
├── .gitignore
├── app.js
├── package.json
└── README.md
```

> Adjust the folder structure according to your actual project structure.

---

## 📊 Listing Data

Each property follows a structure similar to:

```javascript
{
  title: "Cozy Mountain Cabin",
  description: "A peaceful retreat in the mountains with breathtaking views.",
  image: "https://images.unsplash.com/...",
  price: 120,
  location: "Manali",
  country: "India"
}
```

The project contains sample property data from different locations around the world.

Property images are provided using **Unsplash image URLs**.

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate Into The Project

```bash
cd airbnb-clone
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Create Environment Variables

Create a `.env` file in the root directory:

```env
ATLASDB_URL=your_mongodb_connection_string
SECRET=your_session_secret
```

If your project uses other environment variables, add them here as well.

### 5. Start the Application

For development:

```bash
npm start
```

or, if you use nodemon:

```bash
npm run dev
```

The application will normally be available at:

```text
http://localhost:8080
```

---

## 🗄️ MongoDB Setup

This project uses **MongoDB** to store property and user information.

You can use either:

• Local MongoDB
• MongoDB Atlas

For MongoDB Atlas, create a cluster and add your connection string to the `.env` file.

Example:

```env
ATLASDB_URL=mongodb+srv://username:password@cluster.mongodb.net/database
```

⚠️ Never upload your actual MongoDB username, password, or connection string to GitHub.

---

## 🔑 Environment Variables

| Variable      | Description                                 |
| ------------- | ------------------------------------------- |
| `ATLASDB_URL` | MongoDB Atlas connection string             |
| `SECRET`      | Secret key used for sessions/authentication |

Keep your `.env` file inside `.gitignore`.

Example:

```text
.env
node_modules/
```

---

## 🔄 Application Flow

```text
User
  │
  ▼
Homepage
  │
  ▼
Browse Listings
  │
  ▼
Select Property
  │
  ▼
View Listing Details
  │
  ├──────────────┐
  ▼              ▼
Edit Listing   Delete Listing
  │
  ▼
MongoDB
```

For creating a property:

```text
User
  │
  ▼
Create Listing Form
  │
  ▼
POST Request
  │
  ▼
Express Server
  │
  ▼
MongoDB
  │
  ▼
New Listing Created
```

---

## 🖼️ Screenshots

Add screenshots of your project here.

### Homepage

```text
Add homepage screenshot here
```

### Listing Details

```text
Add listing details screenshot here
```

### Create Listing

```text
Add create-listing screenshot here
```

### Responsive Design

```text
Add mobile/responsive screenshot here
```

---

## 📈 Future Improvements

Some features that can be added in the future:

• User authentication and authorization
• Reviews and ratings
• Search functionality
• Filters by location and price
• Property booking system
• Date availability
• Wishlist/favorites
• Online payments
• Interactive maps
• Image upload using Cloudinary
• Admin dashboard
• Email notifications

---

## 🧠 What I Learned

Through this project, I learned how to:

• Build a full-stack web application
• Create REST APIs using Express.js
• Connect Node.js with MongoDB
• Perform CRUD operations
• Design database schemas using Mongoose
• Build reusable frontend components
• Work with authentication and sessions
• Handle forms and user input
• Connect frontend and backend
• Deploy a full-stack application
• Use Git and GitHub for version control

---

## 🚀 Deployment

The application can be deployed using platforms such as:

**Frontend**

• Vercel
• Netlify

**Backend**

• Render
• Railway

**Database**

• MongoDB Atlas

Make sure all required environment variables are configured in the deployment platform.

---

## 🤝 Contributing

Contributions are welcome.

If you want to improve this project:

```bash
git fork
git clone
git checkout -b feature-name
```

Make your changes and create a pull request.

---

## 👨‍💻 Author

**Faiz Malik**

MCA Student | Full Stack Developer

GitHub: `https://github.com/faiz-dev19`

LinkedIn: `https://www.linkedin.com/in/faiz-malik-34477a248`

---

## ⭐ Support

If you found this project useful or interesting, consider giving the repository a ⭐ on GitHub.

Thanks for checking out the project! ❤️
