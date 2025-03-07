/* App.css */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Inter', sans-serif;
}

body {
  background-color: #f8f9fa;
}

.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* Navbar Styles */
.navbar {
  background-color: #ffffff;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
  padding: 12px 0;
}

.nav-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 16px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.nav-logo {
  color: #1e40af;
  font-weight: 700;
  font-size: 18px;
  text-decoration: none;
}

.nav-right {
  display: flex;
  align-items: center;
  gap: 16px;
}

.nav-link {
  color: #1e293b;
  text-decoration: none;
}

.nav-button {
  background-color: #2563eb;
  color: white;
  padding: 8px 16px;
  border-radius: 4px;
  text-decoration: none;
  font-weight: 500;
}

/* Hero Section Styles */
.hero {
  background-color: #f0f5ff;
  padding: 60px 16px;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.hero h1 {
  color: #1e40af;
  font-size: 2.5rem;
  margin-bottom: 16px;
}

.subtitle {
  color: #1e293b;
  max-width: 800px;
  margin-bottom: 32px;
  line-height: 1.5;
}

/* Search Bar Styles */
.search-container {
  display: flex;
  width: 100%;
  max-width: 600px;
}

.search-input {
  padding: 12px 16px;
  border: 1px solid #e2e8f0;
  border-radius: 4px 0 0 4px;
  flex-grow: 1;
  font-size: 16px;
  outline: none;
}

.search-button {
  background-color: #2563eb;
  color: white;
  border: none;
  padding: 12px 24px;
  border-radius: 0 4px 4px 0;
  cursor: pointer;
  font-weight: 500;
}

/* Features Section Styles */
.features-section {
  padding: 60px 16px;
  background-color: #ffffff;
}

.features-container {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 24px;
}

@media (max-width: 768px) {
  .features-container {
    grid-template-columns: 1fr;
  }
}

.feature-card {
  background-color: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 24px;
  display: flex;
  flex-direction: column;
}

.icon {
  font-size: 24px;
  margin-bottom: 16px;
}

.feature-card h3 {
  color: #1e293b;
  margin-bottom: 12px;
  font-size: 18px;
}

.feature-card p {
  color: #64748b;
  line-height: 1.5;
}

/* Featured Spaces Section Styles */
.featured-spaces {
  padding: 60px 16px;
  max-width: 1200px;
  margin: 0 auto;
}

.featured-spaces h2 {
  color: #1e293b;
  font-size: 24px;
  margin-bottom: 24px;
}

.spaces-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 24px;
}

.space-card {
  background-color: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 24px;
  text-decoration: none;
  color: inherit;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.space-card h3 {
  color: #1e293b;
  font-size: 18px;
}

.space-card .location {
  display: flex;
  align-items: center;
  gap: 6px;
  color: #64748b;
  font-size: 14px;
}

.space-card .description {
  color: #1e293b;
  margin-top: 8px;
}

.space-card .rating {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-top: auto;
  font-weight: 500;
}
