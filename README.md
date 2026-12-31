# 🍽️ Recipe Finder

### Discover. Explore. Create. Share.

Recipe Finder is a full-stack web application designed to make discovering and managing recipes simple and enjoyable. Browse recipes, explore different cuisines, filter by dietary preferences, manage your profile, and contribute to a growing collection of recipes.

🔗 **Live Demo:** [https://recipe-finder14.netlify.app/](https://recipe-finder14.netlify.app/)

---

## ✨ Features

### 👨‍🍳 Recipe Discovery
- Browse a collection of recipes.
- Explore featured and trending recipes.
- Search recipes by title, description, and ingredients.
- Filter recipes by category and dietary preference.
- Navigate recipes with pagination.
- View detailed recipe information, ingredients, and instructions.

### 🔐 User Authentication
- User registration and login.
- Secure password handling.
- JWT-based authentication.
- Cookie-based session handling.
- Protected user profile operations.

### 👤 User Profile
- View and update profile information.
- Upload profile pictures.
- Manage account details.
- Delete user account.

### 🥗 Recipe Management
- Create new recipes.
- Upload multiple recipe images.
- Edit existing recipes.
- Delete recipes.
- Manage recipe details, ingredients, instructions, cuisine, and categories.

### 🛡️ Admin Management
- Dedicated admin authentication.
- Protected administrative routes.
- Admin profile management.
- Recipe administration.
- Dashboard with administrative details.

### 🎨 User Experience
- Responsive interface.
- Modern dark-themed design.
- Interactive recipe cards.
- Image previews and loading states.
- Smooth navigation and reusable components.

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, Vite |
| Styling | Tailwind CSS 4 |
| State Management | Redux Toolkit, React Redux |
| Routing | React Router |
| HTTP Client | Axios |
| Icons | React Icons |
| Animation | GSAP |
| 3D Graphics | Three.js, React Three Fiber, Drei |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs, Cookie Parser |
| Image Storage | Cloudinary |
| File Uploads | Multer, Multer Storage Cloudinary |
| Security | Helmet, CORS |
| Logging | Morgan |
| Deployment | Netlify |

---

## 📁 Project Structure

```text
Recipe-Finder/
│
├── backend/
│   ├── config/
│   │   ├── cloudinary.config.js
│   │   ├── db.config.js
│   │   ├── upload_profile_picture.config.js
│   │   └── upload_recipe_images.config.js
│   │
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── admin.controllers.js
│   │   │   ├── recipe.controllers.js
│   │   │   └── user.controllers.js
│   │   │
│   │   ├── middlewares/
│   │   │   ├── admin.middleware.js
│   │   │   ├── auth.middleware.js
│   │   │   ├── upload_profile_pic.middleware.js
│   │   │   └── upload_recipe_images.middleware.js
│   │   │
│   │   ├── models/
│   │   ├── routes/
│   │   ├── utils/
│   │   ├── data.recipes.json
│   │   ├── app.js
│   │   └── server.js
│   │
│   └── package.json
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   │   ├── common/
│   │   │   └── home/
│   │   ├── pages/
│   │   ├── store/
│   │   │   └── slices/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   │
│   ├── index.html
│   └── package.json
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- MongoDB database
- Cloudinary account

### 1. Clone the Repository

```bash
git clone https://github.com/zaidKamboo/Recipe-Finder.git

cd Recipe-Finder
```

### 2. Setup the Backend

```bash
cd backend

npm install
```

Create a `.env` file inside the `backend` directory.

```env
PORT=5000
NODE_ENV=development

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

Start the backend server using the development script configured in the project:

```bash
npm run d
```

### 3. Setup the Frontend

Open another terminal:

```bash
cd client

npm install
```

Create a `.env` file inside the `client` directory:

```env
VITE_API_URL=http://localhost:5000/api
```

Start the frontend development server:

```bash
npm run dev
```

The application will be available at:

```text
http://localhost:5173
```

---

## 🔌 API Overview

The backend exposes API routes for user authentication, recipe management, and administrative operations.

| Module | Operations |
|---|---|
| User | Register, Login, Profile, Update Profile, Delete Account, Logout |
| Recipes | List Recipes, Get Recipe, Create Recipe, Update Recipe, Delete Recipe |
| Admin | Register, Login, Profile, Update, Delete, Dashboard, Logout |
| Health | Server Health Check |

**Base API Path:**

```text
/api
```

**Health Check:**

```http
GET /health
```

---

## 🖼️ Screenshots

Explore the live application to experience the interface and recipe discovery workflow.

🔗 [Open Recipe Finder](https://recipe-finder14.netlify.app/)

---

## 🔒 Security

- JWT-based authentication.
- Protected API routes.
- Role-based administrative access.
- Password hashing.
- HTTP security headers using Helmet.
- Configurable cross-origin access.
- Environment-based configuration.

**Note:** Never commit `.env` files, database credentials, JWT secrets, or Cloudinary API secrets to version control.

---

## 🌱 Future Enhancements

Potential improvements for future versions:

- Recipe bookmarking and favorites.
- Advanced ingredient-based recommendations.
- Personalized recipe suggestions.
- Meal planning and shopping lists.
- Recipe ratings and reviews.
- Improved recipe discovery and filtering.

---

## 👨‍💻 Author

**Zaid Kamboo**

Full Stack Developer | MERN Stack

- GitHub: [@zaidKamboo](https://github.com/zaidKamboo)
- Project Repository: [Recipe Finder](https://github.com/zaidKamboo/Recipe-Finder)
- Live Application: [Recipe Finder](https://recipe-finder14.netlify.app/)

---

## 📄 License

This project currently does not specify a repository-level open-source license.

---

<p align="center">
  <strong>Made with ❤️ by Zaid Kamboo</strong>
</p>