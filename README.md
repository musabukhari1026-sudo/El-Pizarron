# El Pizarrón — Matchday Tactical & Lineup Portal

**Group:** Blaugrana-Blanco Bridge  
**Members:** Syed Muhammad Musa Bukhari & Aaqib Shehzad  
**Course:** Computer Networks  

El Pizarrón ("The Tactics Board") is a full-stack matchday tactical and lineup portal where football coaching staff draft, manage, and lock pre-match formations and game plans. Assistant coaches can create and update tactical blueprints while head managers enforce matchday squad locks through role-based access control, with confidential starting lineups encrypted at rest in PostgreSQL. Built with Python sockets, FastAPI, PostgreSQL, and Vue 3, the platform also detects local versus remote network connections and secures traffic using JWT authentication, reverse proxying, and containerized deployment.