 Subscription-Based Content Management System (Mini Project)

 Project Overview
- This is a simple Subscription-Based CMS developed using Node.js.
- The system allows users to access content based on their subscription type.
- It demonstrates core concepts like authentication, role-based access, and subscription logic.

---

Features

 User System
- User Registration and Login
- Session-based authentication
- Separate roles: Admin and User

 Role-Based Access Control (RBAC)
- Admin → Full access (create/delete posts)
- Free User → Access only free content
- Premium User → Access all content

 Subscription System
- Users can upgrade to Premium
- Mock payment system (no real payment required)
- Premium users unlock restricted content

 Content Management
- Admin can:
  - Create posts
  - Delete posts
- Posts are categorized as:
  - Free Content
  - Premium Content (locked for free users)

---

Technologies Used
- Backend: Node.js, Express.js
- Frontend: HTML, CSS, JavaScript
- Database: In-memory storage (for simplicity)

---

 ▶️ How to Run the Project

1. Open the project folder
2. Open terminal inside the folder
3. Run the following commands:


---

 Default Admin Login

- Email: admin@test.com  
- Password: 1234  

---

 Project Workflow (Demo Steps)

1. Login as Admin
2. Create posts (free & premium)
3. Logout
4. Register a new user
5. Login as user
6. Try accessing premium content (locked)
7. Click "Upgrade to Premium"
8. Access all content

---

 Key Concepts Implemented
- Role-Based Access Control (RBAC)
- Subscription-based content access
- Basic authentication system
- Client-server architecture

---

 Advantages
- Simple and easy to understand
- No external dependencies (DB/Payment)
- Suitable for academic mini project
- Demonstrates real-world SaaS concept

---

 Future Enhancements
- Integrate real database (MongoDB)
- Add real payment gateway (Stripe/Razorpay)
- Improve UI with modern frameworks
- Add user activity tracking

---

 Conclusion
This project successfully demonstrates how a subscription-based system works with role-based access control in a simple and practical way.
