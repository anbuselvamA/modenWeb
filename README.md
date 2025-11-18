# ReadMe
# React SPA with Protected Routes

This project is a Single Page Application built using React Router v6.  
It includes:
- Home Page
- Login Page
- Dashboard (Protected)
  - Profile
  - Settings
  - Notifications

## Install & Run

```bash
npm install
npm start
```


## Install & Run

import React, { useState } from "react";
import { BrowserRouter as Router, Routes, Route } from "react-router-dom";
import Home from "./pages/Home";
import Login from "./pages/Login";
import Dashboard from "./pages/Dashboard";
import Profile from "./pages/Profile";
import Settings from "./pages/Settings";
import Notifications from "./pages/Notifications";
import ProtectedRoute from "./components/ProtectedRoute";

function App() {
  const [isAuth, setIsAuth] = useState(false);

  return (
    <Router>
      <Routes>
        <Route path="/" element={<Home />} />

        <Route path="/login" element={<Login setIsAuth={setIsAuth} />} />

        <Route
          path="/dashboard"
          element={
            <ProtectedRoute isAuth={isAuth}>
              <Dashboard />
            </ProtectedRoute>
          }
        >
          <Route path="profile" element={<Profile />} />
          <Route path="settings" element={<Settings />} />
          <Route path="notifications" element={<Notifications />} />
        </Route>
      </Routes>
    </Router>
  );
}

export default App;

## Protected.js
import { Navigate } from "react-router-dom";

export default function ProtectedRoute({ isAuth, children }) {
  if (!isAuth) {
    return <Navigate to="/login" replace />;
  }
  return children;
}





# home.js

import React from "react";
import { Link } from "react-router-dom";

export default function Home() {
  return (
    <div style={{ padding: 20 }}>
      <h1>Home Page</h1>
      <Link to="/login">Login</Link> |{" "}
      <Link to="/dashboard">Dashboard</Link>
    </div>
  );
}


# login.js
import React from "react";
import { useNavigate } from "react-router-dom";

export default function Login({ setIsAuth }) {
  const navigate = useNavigate();

  const handleLogin = () => {
    setIsAuth(true);
    navigate("/dashboard");
  };

  return (
    <div style={{ padding: 20 }}>
      <h1>Login</h1>
      <button onClick={handleLogin}>Login Now</button>
    </div>
  );
}

# dashboard.js
import React from "react";
import { Link, Outlet } from "react-router-dom";

export default function Dashboard() {
  return (
    <div style={{ padding: 20 }}>
      <h1>Dashboard</h1>

      <nav>
        <Link to="profile">Profile</Link> |{" "}
        <Link to="settings">Settings</Link> |{" "}
        <Link to="notifications">Notifications</Link>
      </nav>

      <hr />

      <Outlet />
    </div>
  );
}



# output:
<img width="1536" height="1024" alt="0deb8fc9-6cf8-49cb-b0ba-5cbab5388bec" src="https://github.com/user-attachments/assets/b2243270-7d33-4d29-9149-4079fdedde01" />



