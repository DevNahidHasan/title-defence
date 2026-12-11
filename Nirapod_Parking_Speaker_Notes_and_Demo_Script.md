# Nirapod Parking — Title Defense Demo Script, Pre-Flight Checklist & Viva Q&A Guide

Use this sheet alongside [Nirapod_Parking_Title_Defense.pptx](file:///I:/00.%20DIU/Title%20Defense/Nirapod_Parking_Title_Defense.pptx) during your CSE499 Title Defense presentation.

---

## 1. Quick Checklist Before Entering the Room

1. **Edit Slide 1 Placeholders in PowerPoint / Google Slides:**
   - Replace `[Enter Your DIU Student ID]` with your official DIU Student ID.
   - Replace `[Supervisor Full Name]` and `[Designation, e.g., Assistant Professor / Lecturer]` with your supervisor's exact details.
2. **Pre-Open the Live Frontend Demo Tab:**
   - Keep `https://nirapodparking.com` (or `http://localhost:8765` if offline) open in Chrome on the **Public Homepage**.
   - If you practiced earlier and want clean initial numbers (`12` verified spots, `2` pending Admin KYC applications), click the **Reset Demo** icon in the top-right corner of the navbar before starting.
3. **Demo Login Credentials Ready (Copy/Paste If Needed):**
   - **Pre-seeded Dual-Role User (Vehicle Owner + Verified Parking Spot Owner):**
     - Email: `tanvir@nirapodparking.com`
     - Password: `User@123`
   - **System Admin (KYC Review & Verification):**
     - Email: `admin@nirapodparking.com`
     - Password: `Admin@123`

---

## 2. 2.5-Minute Live Frontend Walkthrough (Right After Slide 13)

> **Presenter Tip:** Narrate *why* each screen exists for Bangladesh rather than just clicking buttons.

### Part A — Guest Browse & Clustered Map (30 sec)
1. Start on the **Public Homepage** (`nirapodparking.com`). Point out the value proposition: anyone can view spots without signing up first.
2. Click **Explore Parking** in the top navbar.
3. Show the **Area filter**, **Car / Motorcycle** toggle, and **Find Near Me** button.
4. Click a green cluster badge on the Dhanmondi map (e.g., `5 spots`) to show how **Leaflet Marker Clustering** separates multiple flat owners inside the exact same building without overlapping pins.
5. Click **Locate** on a listing card (or tap a pin) to show two-way list-to-map synchronization.

### Part B — Reservation & 3-Second Digital Gate Pass (40 sec)
1. Click **Book Now** as a guest — point out that **Nirapod Parking** prompts you to sign in cleanly while remembering the spot you wanted.
2. Sign in using `tanvir@nirapodparking.com` / `User@123`.
3. Select a booking plan (**Hourly**, **Daily**, **Overnight**, or **Monthly**), confirm the booking, and show how the system redirects directly to **My Bookings** (with **Active Bookings** and **Total Bookings** summary cards).
4. Click **View Gate Pass** to show the **Digital Gate Pass**:
   - Point to the bold yellow license plate (`DHAKA METRO-GA 12-3456`): explain that building **Security Guards** verify entry visually in 3 seconds—no smartphone app or QR scanner required.
   - Mention the **Download Pass** (saves PNG image) and **Print Pass** buttons for basement garages with weak signal.

### Part C — Unified Account & 3-Point Host KYC (35 sec)
1. Either open **My Account** in the top right (as `Tanvir Ahmed`) to show that one account supports both **Vehicle Owner** and **Parking Spot Owner**, **OR** sign out and quickly click **Sign Up** to create a fresh account so the panel sees how new **Parking Spot Owner** tools stay locked at first.
2. Open **List Your Parking Spot** (on an unverified account) to show:
   - The **3-Step Verification Progress Tracker** (`Submit 3-Point KYC` -> `Admin Verification` -> `List & Earn`).
   - All listing, availability, and earnings cards remain visibly **Locked Until Verified**.
3. Click **Use Sample Documents** and **Submit KYC for Verification** to move the tracker to **Step 2: Admin Verification**.

### Part D — Admin KYC Portal (25 sec)
1. Sign out and sign in as **Admin** (`admin@nirapodparking.com` / `Admin@123`).
2. Open the **Pending Verification** queue and click a document thumbnail (National ID, Holding Tax / Allotment Slip, Garage Pillar Photo) to show side-by-side inspection.
3. Click **Approve Host** and explain that once approved, that flat owner can publish spots immediately on the live map.

---

## 3. Top 8 Probable Panel Questions & Short Answers

1. **Q: Why do you expect elderly building Security Guards (Darwans) to use this without mistakes?**
   - **Answer:** Unlike Western apps or smart gates, our **Security Guard** does not need a smartphone, internet connection, or QR scanner. The **Vehicle Owner** simply shows their **Digital Gate Pass** screen with the license plate in bold yellow text. The guard checks the physical plate on the car or bike in 3 seconds—just like checking a paper pass, but digitally backed by booking records.

2. **Q: Why use a Microservices architecture instead of a simple single backend (Monolith)?**
   - **Answer:** Our platform has three very different workloads: search traffic (high read volume on **parking-service**), identity/KYC security (**user-service** + **Keycloak**), and transactional reservation locking (**booking-service**). Separating them with Database-per-Service isolation ensures heavy map searches never slow down critical booking transactions, and it serves as a strong FYDP engineering architecture under **CSE499**.

3. **Q: How do you prevent two Vehicle Owners from booking the same spot at the exact same time?**
   - **Answer:** Before saving any reservation, **booking-service** runs an atomic overlap check against confirmed bookings inside a database transaction with row-level locking (`booking_db`). In Stage 3, we will stress-test this with Apache JMeter under concurrent requests to verify a **0% double-booking rate**.

4. **Q: Why didn't you include ultrasonic sensors or IoT cameras to detect empty spots automatically?**
   - **Answer:** Installing and maintaining IoT hardware in an ordinary Dhaka apartment garage costs ৳50,000–৳100,000+ and breaks down from dust, moisture, and power cuts. Flat owners will not spend that upfront. Instead, **Parking Spot Owners** control availability in one tap inside the web app, making **Nirapod Parking** zero-cost to adopt for any building.

5. **Q: How do apartment societies trust letting an outsider inside a shared family building?**
   - **Answer:** That is why we enforce a **3-Point Admin KYC** before any spot goes live: (1) National ID, (2) Flat Allotment or Holding Tax Slip proving the **Parking Spot Owner** lives there or owns the flat, and (3) a photo of the exact garage pillar/bay. Every **Vehicle Owner** also registers their mobile number and vehicle plate, so there is full accountability for both sides.

6. **Q: Why is motorcycle support highlighted separately in your Gap Analysis?**
   - **Answer:** Western apps like JustPark focus almost entirely on cars, but in Dhaka over half of daily commuters ride motorcycles. One regular car bay can safely hold 4 to 5 motorbikes, so letting **Parking Spot Owners** mark motorcycle-friendly slots unlocks huge extra supply and lowers parking cost for bikers.

7. **Q: How is the live website on `nirapodparking.com` different from your final backend system?**
   - **Answer:** For today's Title Defense, we built an interactive static frontend prototype hosted on Cloudflare Pages (`nirapodparking.com`) so the panel can test every user journey visually—Clustered Map, Overlap Check, PNG Gate Pass, 3-Step KYC Tracker, and Admin Approval. After title approval, Stage 1–3 connects this Angular 19 UI directly to our Spring Boot microservices, MySQL databases, and Keycloak OAuth2 server.

8. **Q: How can Nirapod Parking make revenue in real deployment?**
   - **Answer:** The platform can take a small service fee (e.g., 10%–15% commission per confirmed booking or monthly subscription) while still letting **Parking Spot Owners** take home most of their ৳3,000–৳8,000/month earnings and offering **Vehicle Owners** much safer parking than roadside fees and towing fines.
