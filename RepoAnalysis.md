"# 📖 FRAMELY PROJECT - Complete Understanding Guide

> **For Java/Spring Boot Developers Learning Next.js & React**

---

## 🎯 **What is This Project?**

**Framely** is an **AI-powered event photo management platform** that allows photographers to:
- Upload event photos
- Use AI face recognition to match guests with their photos
- Share QR codes for guests to find their photos via selfie
- Manage events, analytics, and subscriptions

---

## 🏗️ **Tech Stack Overview**

### **Spring Boot (What You Know) vs Next.js (This Project)**

| Aspect | Spring Boot | Next.js (Framely) |
|--------|-------------|-------------------|
| **Language** | Java | JavaScript/TypeScript |
| **Framework Type** | Backend Framework | Full-Stack (React-based) Framework |
| **Server** | Tomcat/Jetty | Node.js |
| **Routing** | `@Controller`, `@RestController` | File-based routing in `/app` folder |
| **Views** | Thymeleaf/JSP | React Components (JSX) |
| **Build Tool** | Maven/Gradle | npm/yarn |
| **Config Files** | `application.properties` | `package.json`, `next.config.ts` |
| **Startup** | `mvn spring-boot:run` | `npm run dev` |

---

## 📁 **Project Structure Explained**

```
framely-main/
│
├── 📂 app/                          ← Similar to Spring's src/main/java/controllers
│   ├── page.js                      ← Homepage (like HomeController.java)
│   ├── layout.tsx                   ← Root layout (like base template)
│   ├── globals.css                  ← Global styles
│   │
│   ├── 📂 login/                    ← Login module
│   │   └── page.js                  ← Login page component
│   │
│   ├── 📂 register/                 ← Registration module
│   │   └── page.js                  ← Register page component
│   │
│   ├── 📂 dashboard/                ← Dashboard module (protected)
│   │   ├── layout.js                ← Dashboard layout wrapper
│   │   ├── page.js                  ← Dashboard home
│   │   ├── 📂 events/               ← Events section
│   │   │   ├── page.js              ← Events list
│   │   │   └── [id]/page.js         ← Event details (dynamic route)
│   │   ├── 📂 analytics/            ← Analytics section
│   │   ├── 📂 media/                ← Media/photos section
│   │   ├── 📂 settings/             ← Settings section
│   │   └── 📂 create-event/         ← Create event form
│   │
│   └── 📂 guest/                    ← Guest view module
│       └── [slug]/page.js           ← Guest page (dynamic route)
│
├── 📂 lib/                          ← Similar to Spring's service/util layer
│   └── api.js                       ← API calls to backend (like RestTemplate)
│
├── 📂 public/                       ← Static assets (images, icons)
│
├── package.json                     ← Dependencies (like pom.xml)
├── next.config.ts                   ← Next.js configuration
├── tailwind.config.js               ← CSS framework config
└── tsconfig.json                    ← TypeScript configuration
```

---

## 🔄 **How Next.js Routing Works (vs Spring Boot)**

### **Spring Boot Way:**
```java
@RestController
@RequestMapping(\"/dashboard\")
public class DashboardController {
    @GetMapping(\"/events/{id}\")
    public String getEvent(@PathVariable String id) {
        return \"event-detail\";
    }
}
```

### **Next.js Way (File-Based Routing):**
```
📂 app/
  └── 📂 dashboard/
      └── 📂 events/
          └── 📂 [id]/
              └── page.js
```

**URL Mapping:**
- `app/page.js` → `http://localhost:3000/`
- `app/login/page.js` → `http://localhost:3000/login`
- `app/dashboard/events/page.js` → `http://localhost:3000/dashboard/events`
- `app/dashboard/events/[id]/page.js` → `http://localhost:3000/dashboard/events/123`

---

## 🧩 **Key Concepts for Spring Boot Developers**

### **1. Components (React) = Java Classes**

**Java Controller:**
```java
@Controller
public class LoginController {
    @GetMapping(\"/login\")
    public String loginPage(Model model) {
        model.addAttribute(\"title\", \"Login\");
        return \"login\";
    }
}
```

**React Component (Next.js):**
```javascript
export default function Login() {
  const [email, setEmail] = useState('')
  
  return (
    <div>
      <h1>Login</h1>
      <input 
        type=\"email\" 
        value={email} 
        onChange={e => setEmail(e.target.value)} 
      />
    </div>
  )
}
```

---

### **2. State Management = Instance Variables**

**Java (Spring Boot):**
```java
private String email;
public void setEmail(String email) {
    this.email = email;
}
```

**React (Next.js):**
```javascript
const [email, setEmail] = useState('')  // useState hook
setEmail('new@email.com')               // Update state
```

---

### **3. API Calls = RestTemplate/WebClient**

**Java (Spring Boot):**
```java
@Autowired
private RestTemplate restTemplate;

public User login(String email, String password) {
    return restTemplate.postForObject(
        \"http://localhost:8000/auth/login\",
        new LoginRequest(email, password),
        User.class
    );
}
```

**JavaScript (Next.js - `lib/api.js`):**
```javascript
export async function login(email, password) {
  const res = await fetch(`${API_URL}/auth/login`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ email, password })
  })
  return res.json()
}
```

---

### **4. Environment Variables**

| Spring Boot | Next.js |
|-------------|---------|
| `application.properties` | `.env.local` or `.env` |
| `${spring.datasource.url}` | `process.env.NEXT_PUBLIC_API_URL` |

**Example `.env.local`:**
```bash
NEXT_PUBLIC_API_URL=http://localhost:8000
```

**Usage in code:**
```javascript
const API_URL = process.env.NEXT_PUBLIC_API_URL || 'http://localhost:8000'
```

---

## 🎨 **Styling (Tailwind CSS)**

Framely uses **Tailwind CSS** for styling (similar to Bootstrap but utility-first).

**Instead of this (HTML/CSS):**
```html
<div class=\"card\">
  <h2 class=\"card-title\">Hello</h2>
</div>

<style>
.card { padding: 20px; border-radius: 10px; }
.card-title { font-size: 24px; font-weight: bold; }
</style>
```

**You write this (Tailwind):**
```javascript
<div className=\"p-5 rounded-lg\">
  <h2 className=\"text-2xl font-bold\">Hello</h2>
</div>
```

**But in this project**, most styling is done with **inline styles**:
```javascript
<div style={{ 
  padding: '20px', 
  borderRadius: '10px', 
  background: 'linear-gradient(135deg,#9b7fe8,#c084fc)' 
}}>
  <h2 style={{ fontSize: '24px', fontWeight: 'bold' }}>Hello</h2>
</div>
```

---

## 🚀 **How to Run the Project**

### **Prerequisites:**
```bash
# Install Node.js (similar to installing Java JDK)
# Download from: https://nodejs.org/ (LTS version)

# Verify installation
node --version    # Should show v18+ or v20+
npm --version     # Should show v8+ or v10+
```

---

### **Step 1: Install Dependencies**

```bash
cd framely-main/framely-main

# Install all dependencies (like mvn install)
npm install
# or
yarn install
```

This will read `package.json` and install all required packages (like Maven reads `pom.xml`).

---

### **Step 2: Configure Backend API URL**

Create a `.env.local` file:
```bash
NEXT_PUBLIC_API_URL=http://localhost:8000
```

**Note:** The backend API (likely Python/FastAPI or Node.js) must be running on port 8000.

---

### **Step 3: Start Development Server**

```bash
npm run dev
# or
yarn dev
```

**Output:**
```
▲ Next.js 16.2.1
- Local:        http://localhost:3000
- Ready in 2.3s
```

**Spring Boot Equivalent:**
```bash
mvn spring-boot:run
# Server running on http://localhost:8080
```

---

### **Step 4: Build for Production**

```bash
npm run build    # Like mvn package
npm start        # Like java -jar app.jar
```

---

## 🛠️ **How to Modify Frontend Files**

### **1. Changing the Homepage (`app/page.js`)**

**Goal:** Change the headline text.

**File:** `app/page.js`

**Find:**
```javascript
<h1 style={{ fontSize:'clamp(48px,7vw,80px)', ... }}>
  Event Photos,
  <br/>
  <span style={{ ... }}>
    Delivered Instantly
  </span>
</h1>
```

**Change to:**
```javascript
<h1 style={{ fontSize:'clamp(48px,7vw,80px)', ... }}>
  Wedding Photos Made Easy,
  <br/>
  <span style={{ ... }}>
    With AI Face Recognition
  </span>
</h1>
```

**Save the file.** The page will **automatically reload** (hot-reload feature).

---

### **2. Adding a New Page**

**Goal:** Create a new \"About Us\" page at `/about`.

**Step 1:** Create folder and file
```bash
mkdir -p app/about
touch app/about/page.js
```

**Step 2:** Write the component
```javascript
// app/about/page.js
export default function AboutPage() {
  return (
    <div style={{ padding: '40px', textAlign: 'center' }}>
      <h1>About Framely</h1>
      <p>We help photographers deliver event photos with AI.</p>
    </div>
  )
}
```

**Step 3:** Access it at `http://localhost:3000/about`

---

### **3. Modifying the Dashboard**

**Goal:** Change the \"Good morning\" text.

**File:** `app/dashboard/page.js`

**Find (line ~126):**
```javascript
<div style={{ fontSize:11, ... }}>Good morning</div>
```

**Change to:**
```javascript
<div style={{ fontSize:11, ... }}>Welcome back</div>
```

---

### **4. Changing API Endpoint**

**Goal:** Update the backend URL.

**File:** `lib/api.js`

**Find:**
```javascript
const API_URL = process.env.NEXT_PUBLIC_API_URL || 'http://localhost:8000'
```

**Change to:**
```javascript
const API_URL = process.env.NEXT_PUBLIC_API_URL || 'http://localhost:5000'
```

**Or better:** Update the `.env.local` file:
```bash
NEXT_PUBLIC_API_URL=http://localhost:5000
```

---

## 🐛 **Common Issues & Solutions**

### **Issue 1: \"Module not found\" Error**

**Error:**
```
Module not found: Can't resolve 'qrcode'
```

**Solution:**
```bash
npm install qrcode
```

---

### **Issue 2: Backend API Not Responding**

**Error in browser console:**
```
POST http://localhost:8000/auth/login net::ERR_CONNECTION_REFUSED
```

**Solution:**
1. Ensure backend server is running
2. Check `.env.local` has correct `NEXT_PUBLIC_API_URL`
3. Check CORS is enabled on backend

---

### **Issue 3: Page Not Hot-Reloading**

**Solution:**
```bash
# Stop the server (Ctrl+C)
# Delete .next folder
rm -rf .next

# Restart
npm run dev
```

---

## 📚 **Key Files Explained**

### **1. `package.json` (like `pom.xml`)**

Defines:
- Project name and version
- Dependencies (libraries)
- Scripts (commands)

```json
{
  \"scripts\": {
    \"dev\": \"next dev\",       // Start development server
    \"build\": \"next build\",   // Build for production
    \"start\": \"next start\"    // Run production build
  },
  \"dependencies\": {
    \"next\": \"16.2.1\",        // Next.js framework
    \"react\": \"19.2.4\",       // React library
    \"qrcode\": \"^1.5.4\"       // QR code generation
  }
}
```

---

### **2. `lib/api.js` (API Layer)**

**Purpose:** Centralized API calls (like Spring's `@Service` layer)

**Example:**
```javascript
// Login API call
export async function login(email, password) {
  const res = await fetch(`${API_URL}/auth/login`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ email, password })
  })
  return res.json()
}
```

**Usage in component:**
```javascript
import { login } from '../../lib/api'

async function handleLogin() {
  const data = await login(email, password)
  if (data.token) {
    localStorage.setItem('token', data.token)
    router.push('/dashboard')
  }
}
```

---

### **3. `app/layout.tsx` (Root Layout)**

**Purpose:** Wraps all pages (like a base template)

**Spring Boot equivalent:**
```html
<!-- base-layout.html (Thymeleaf) -->
<!DOCTYPE html>
<html>
<head>...</head>
<body>
  <div th:replace=\"~{fragments :: header}\"></div>
  <div th:replace=\"${content}\"></div>
  <div th:replace=\"~{fragments :: footer}\"></div>
</body>
</html>
```

**Next.js equivalent:**
```javascript
export default function RootLayout({ children }) {
  return (
    <html lang=\"en\">
      <body>{children}</body>
    </html>
  )
}
```

---

### **4. `app/dashboard/layout.js` (Dashboard Layout)**

**Purpose:** Wraps only dashboard pages with sidebar and header.

**Structure:**
```javascript
export default function DashboardLayout({ children }) {
  return (
    <div>
      <Header />
      <Sidebar />
      <main>{children}</main>  {/* Dashboard pages render here */}
    </div>
  )
}
```

---

## 🎓 **Learning Path for Java Developers**

### **Week 1: JavaScript Basics**
- Variables: `let`, `const`
- Functions: Arrow functions `() => {}`
- Arrays: `.map()`, `.filter()`, `.reduce()`
- Promises & `async/await`

### **Week 2: React Fundamentals**
- Components and JSX
- `useState` and `useEffect` hooks
- Props and state management
- Event handling

### **Week 3: Next.js Specifics**
- File-based routing
- `'use client'` vs server components
- API routes
- Environment variables

### **Week 4: Practice**
- Modify existing Framely pages
- Add new features
- Style components
- Connect to backend APIs

---

## 📖 **Useful Resources**

### **Official Documentation:**
- [Next.js Docs](https://nextjs.org/docs)
- [React Docs](https://react.dev)
- [JavaScript MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

### **Tutorials:**
- [Next.js Tutorial](https://nextjs.org/learn)
- [React for Java Developers](https://react.dev/learn/thinking-in-react)

### **Video Courses:**
- [Next.js for Beginners (YouTube)](https://www.youtube.com/results?search_query=nextjs+tutorial)
- [React Crash Course](https://www.youtube.com/results?search_query=react+crash+course)

---

## 🔑 **Key Takeaways**

### **Spring Boot → Next.js Mapping:**

| Spring Boot Concept | Next.js Equivalent |
|---------------------|-------------------|
| `@Controller` | Component in `app/` folder |
| `@GetMapping(\"/path\")` | `app/path/page.js` |
| `@RequestBody` | `const data = await request.json()` |
| `Model model` | `const [data, setData] = useState()` |
| `application.properties` | `.env.local` |
| `mvn clean install` | `npm install` |
| `mvn spring-boot:run` | `npm run dev` |
| `src/main/resources/static` | `public/` folder |
| Thymeleaf template | React component (JSX) |

---

## 📝 **Quick Reference Commands**

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Install a new package
npm install package-name

# Remove a package
npm uninstall package-name

# Check for outdated packages
npm outdated

# Update packages
npm update
```

---

## 🎯 **Next Steps**

1. ✅ Read this guide thoroughly
2. ✅ Install Node.js and npm
3. ✅ Clone and run the project
4. ✅ Explore `app/page.js` (homepage)
5. ✅ Make a small change and see it reflect
6. ✅ Study `lib/api.js` (API calls)
7. ✅ Understand `app/dashboard/page.js` (dashboard)
8. ✅ Create a new simple page
9. ✅ Learn React hooks (`useState`, `useEffect`)
10. ✅ Practice, practice, practice!

---

## 💡 **Final Tips**

- **Think in Components:** Everything is a reusable component
- **State is King:** Use `useState` for dynamic data
- **Props Flow Down:** Parent passes data to child via props
- **Console is Your Friend:** Use `console.log()` extensively
- **Read Errors Carefully:** Error messages are very helpful in JavaScript
- **Use Browser DevTools:** Chrome/Firefox have excellent React DevTools

---

**Good luck on your Next.js journey! 🚀**

---

**Questions?**  
Feel free to ask about specific files or concepts you'd like explained in more detail!
"
