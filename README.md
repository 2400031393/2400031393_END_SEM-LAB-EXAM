import React, { useState, useContext, createContext } from 'react';
import { BrowserRouter as Router, Routes, Route, Link, useNavigate, Outlet, Navigate } from 'react-router-dom';

// 1. Create an Auth Context
const AuthContext = createContext(null);

const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null);

  const signin = (cb) => {
    setUser('user');
    cb();
  };

  const signout = (cb) => {
    setUser(null);
    cb();
  };

  const value = { user, signin, signout };

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
};

// 2. Protected Route Component
const ProtectedRoute = () => {
  const { user } = useContext(AuthContext);

  if (!user) {
    // Redirect unauthenticated users to the login page
    return <Navigate to="/login" replace />;
  }

  return <Outlet />;
};

// 3. Login Component
const Login = () => {
  const navigate = useNavigate();
  const { signin } = useContext(AuthContext);

  const handleLogin = () => {
    signin(() => {
      // Redirect to the dashboard after successful login
      navigate('/dashboard', { replace: true });
    });
  };

  return (
    <div>
      <h2>Login Page</h2>
      <p>You must log in to view the dashboard.</p>
      <button onClick={handleLogin}>Log In</button>
    </div>
  );
};

// 4. Dashboard Component
const Dashboard = () => {
  const { user, signout } = useContext(AuthContext);
  const navigate = useNavigate();

  const handleLogout = () => {
    signout(() => {
      navigate('/', { replace: true });
    });
  };

  return (
    <div>
      <h2>Dashboard Page</h2>
      <p>Welcome, {user}!</p>
      <button onClick={handleLogout}>Log Out</button>
    </div>
  );
};

// Main App Component
const App = () => {
  return (
    <Router>
      <AuthProvider>
        <nav>
          <ul>
            <li>
              <Link to="/">Home</Link>
            </li>
            <li>
              <Link to="/login">Login</Link>
            </li>
            <li>
              <Link to="/dashboard">Dashboard (Protected)</Link>
            </li>
          </ul>
        </nav>
        <Routes>
          <Route path="/" element={<h2>Home Page</h2>} />
          <Route path="/login" element={<Login />} />
          {/* Protected routes */}
          <Route element={<ProtectedRoute />}>
            <Route path="/dashboard" element={<Dashboard />} />
          </Route>
        </Routes>
      </AuthProvider>
    </Router>
  );
};

export default App;
