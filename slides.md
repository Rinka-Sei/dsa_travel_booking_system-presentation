---
theme: seriph
title: Travel Booking System — Group 9
info: |
  DSA Travel Booking System (Java 21 + Swing + MySQL JDBC + Custom DSA)
  Group 9 Final Project Presentation
highlighter: shiki
transition: slide-left
mdc: true
colorSchema: dark
aspectRatio: 16/9
canvasWidth: 980
layout: full
---

<div class="flex flex-col items-center justify-center h-full text-center px-6">
  <div class="mb-4 flex flex-wrap justify-center gap-2">
    <span class="px-3 py-1 rounded-full text-xs font-semibold tracking-wider bg-blue-500/20 border border-blue-400/40 text-blue-300">GROUP 9</span>
    <span class="px-3 py-1 rounded-full text-xs font-semibold tracking-wider bg-indigo-500/20 border border-indigo-400/40 text-indigo-300">JAVA 21 · SWING (setLayout(null))</span>
    <span class="px-3 py-1 rounded-full text-xs font-semibold tracking-wider bg-emerald-500/20 border border-emerald-400/40 text-emerald-300">MYSQL JDBC</span>
    <span class="px-3 py-1 rounded-full text-xs font-semibold tracking-wider bg-amber-500/20 border border-amber-400/40 text-amber-300">CUSTOM DSA</span>
  </div>

  <h1 class="!text-5xl font-bold tracking-tight mb-2">
    Travel Booking System
  </h1>
  <p class="text-base opacity-80 mb-6 max-w-2xl">
    A desktop travel management application for flights, hotels, package deals, and bookings powered by custom Data Structures &amp; Algorithms and MySQL persistence.
  </p>

  <div class="w-full max-w-3xl bg-white/5 border border-white/12 rounded-xl p-4 text-left">
    <div class="text-xs font-bold uppercase tracking-wider text-blue-300 mb-2">Group 9 Members</div>
    <div class="grid grid-cols-2 gap-x-6 gap-y-1.5 text-sm opacity-90">
      <div>• ALMEDA, MARK JOSHUA G.</div>
      <div>• BORCELANGO, JOREL EMMANUEL E.</div>
      <div>• ENRIQUEZ, MARK JOSEPH C.</div>
      <div>• PECADIZO, JESLYN JERZEE A.</div>
    </div>
  </div>
</div>

---

# Project Overview
A centralized Java Swing desktop platform for managing travel listings, bundled packages, and customer reservations.

<div class="grid grid-cols-3 gap-4 mt-4">

<div class="bg-white/5 border border-blue-400/30 rounded-xl p-4">
  <div class="text-xs font-semibold uppercase tracking-wider text-blue-300 mb-1.5">Purpose</div>
  <p class="text-xs opacity-85 leading-relaxed">
    Streamline flight, hotel, and package booking workflows into a unified desktop interface while applying core Data Structures and Algorithms to real-world lookup and sorting tasks.
  </p>
</div>

<div class="bg-white/5 border border-emerald-400/30 rounded-xl p-4">
  <div class="text-xs font-semibold uppercase tracking-wider text-emerald-300 mb-1.5">Objectives</div>
  <ul class="text-xs opacity-85 leading-relaxed space-y-1.5 list-disc list-inside">
    <li>Provide full CRUD management for flights, hotels, and bookings</li>
    <li>Accelerate lookups &amp; sorting via custom BST, Hash Table, and QuickSort</li>
    <li>Enforce strict role-based access, salted password hashing, and JDBC persistence</li>
  </ul>
</div>

<div class="bg-white/5 border border-amber-400/30 rounded-xl p-4">
  <div class="text-xs font-semibold uppercase tracking-wider text-amber-300 mb-1.5">Intended Users</div>
  <div class="text-xs opacity-85 leading-relaxed space-y-2">
    <div>
      <strong class="text-amber-200">Administrators (<code>ADMIN</code>):</strong><br/>
      Manage flight &amp; hotel catalogs, oversee all bookings, and generate system reports.
    </div>
    <div>
      <strong class="text-amber-200">Customers (<code>CUSTOMER</code>):</strong><br/>
      Browse/sort flights, hotels &amp; packages, book trips, view history, and export itineraries/invoices.
    </div>
  </div>
</div>

</div>

<div class="mt-4 bg-white/4 border border-white/10 rounded-xl px-4 py-2.5 text-xs flex items-center justify-between">
  <span class="opacity-85"><strong>Live Demo Compliance:</strong> Built with <code>setLayout(null)</code>, JDBC-only dependencies (<code>mysql-connector-j:8.3.0</code>), and live GUI data creation.</span>
  <span class="font-mono text-blue-300">MainFrame · LoginFrame</span>
</div>

---

# System Features
Modular Swing interface organized into role-aware tabs and utility workflows:

<div class="grid grid-cols-2 gap-3.5 mt-3 text-xs">

<div class="bg-white/5 border border-white/12 rounded-xl p-3.5">
  <div class="font-bold text-blue-300 mb-1">1. Authentication &amp; Security (<code>LoginFrame</code>)</div>
  <ul class="opacity-85 space-y-1 list-disc list-inside leading-snug">
    <li>Customer registration &amp; login with role-based routing (<code>ADMIN</code> / <code>CUSTOMER</code>)</li>
    <li>Salted SHA-256 hashing (<code>PasswordUtil</code>) &amp; password strength validation</li>
    <li>30-second brute-force lockout after 3 consecutive failed login attempts</li>
  </ul>
</div>

<div class="bg-white/5 border border-white/12 rounded-xl p-3.5">
  <div class="font-bold text-emerald-300 mb-1">2. Flight &amp; Hotel Management (<code>FlightPanel</code>, <code>HotelPanel</code>)</div>
  <ul class="opacity-85 space-y-1 list-disc list-inside leading-snug">
    <li>Create, update, delete, and live-search flights and hotel listings</li>
    <li>Table-row selection auto-fills input fields for quick editing</li>
    <li>Chronological flight sorting via <code>FlightBST</code> &amp; input validation popups</li>
  </ul>
</div>

<div class="bg-white/5 border border-white/12 rounded-xl p-3.5">
  <div class="font-bold text-amber-300 mb-1">3. Package Deals (<code>PackagePanel</code>)</div>
  <ul class="opacity-85 space-y-1 list-disc list-inside leading-snug">
    <li>Dynamically pairs flights and hotels matching the same destination</li>
    <li>Toggleable <code>Sort Price (↑/↓)</code> &amp; <code>Sort Rating (↑/↓)</code> via <code>PackageQuickSort</code></li>
    <li>One-click booking directly from a matched package deal</li>
  </ul>
</div>

<div class="bg-white/5 border border-white/12 rounded-xl p-3.5">
  <div class="font-bold text-indigo-300 mb-1">4. Bookings, History &amp; Themes</div>
  <ul class="opacity-85 space-y-1 list-disc list-inside leading-snug">
    <li><code>BookingPanel</code> &amp; <code>CustomerHistoryPanel</code>: create/cancel bookings, view unified Itinerary + Invoice, export <code>.md</code> / <code>.csv</code></li>
    <li><code>ADMIN</code>-only executive System Report &amp; 8 persistent UI themes (<code>SettingsPanel</code>)</li>
  </ul>
</div>

</div>

---

# Class Structure
<p class="!mt-0 !mb-2 text-sm opacity-85">Strict 3-tier separation: <strong>GUI</strong> delegates to <strong>Services</strong>, which coordinate <strong>Models</strong>, <strong>Custom DSA</strong>, and <strong>MySQL</strong>.</p>

<div class="flex justify-center items-center my-1">

```mermaid {scale: 0.48}
flowchart LR
    subgraph GUI["gui/ & gui/theme/ (Swing · setLayout(null))"]
        direction TB
        LF["LoginFrame & MainFrame"]
        PANELS["FlightPanel · HotelPanel · PackagePanel"]
        BP["BookingPanel · CustomerHistoryPanel · SettingsPanel"]
    end

    subgraph SVC["service/ (Business Logic & SQL)"]
        direction TB
        CRUD["&lt;&lt;interface&gt;&gt; CrudService&lt;T, ID&gt;"]
        FCS["FlightCatalogService"]
        CRS["CustomerRegistryService + PasswordUtil"]
        BMS["BookingManagementService + ExportUtil"]
    end

    subgraph CORE["model/, ds/ & database/"]
        direction TB
        MOD["Flight · Hotel · Booking · User · PackageDeal"]
        DSA["FlightBST · CustomerHashTable · PackageQuickSort"]
        DB["DBConnection (MySQL JDBC)"]
    end

    LF & PANELS & BP --> FCS & CRS & BMS
    FCS & CRS -.-> CRUD
    FCS & CRS & BMS --> MOD
    FCS -.-> DSA
    CRS -.-> DSA
    PANELS -.-> DSA
    FCS & CRS & BMS --> DB
```

</div>

<div class="grid grid-cols-3 gap-3 mt-2 text-[11px] leading-snug">
  <div class="bg-white/5 border border-white/10 rounded-lg p-2">
    <strong class="text-blue-300"><code>model/</code> (Entities):</strong><br/>
    <code>Flight</code>, <code>Hotel</code>, <code>Booking</code>, <code>User</code>, and <code>PackageDeal</code> encapsulate domain state with getters/setters.
  </div>
  <div class="bg-white/5 border border-white/10 rounded-lg p-2">
    <strong class="text-emerald-300"><code>service/</code> (Logic &amp; JDBC):</strong><br/>
    <code>FlightCatalogService</code>, <code>CustomerRegistryService</code>, and <code>BookingManagementService</code> handle validation &amp; SQL.
  </div>
  <div class="bg-white/5 border border-white/10 rounded-lg p-2">
    <strong class="text-amber-300"><code>gui/</code> &amp; <code>database/</code>:</strong><br/>
    <code>MainFrame</code> hosts 6 panels styled by <code>ThemeApplier</code>; <code>DBConnection</code> supplies MySQL connections.
  </div>
</div>

---

# Data Structures and Algorithms
Three custom-built structures in `ds/` integrated directly into application workflows:

<div class="grid grid-cols-3 gap-3.5 mt-3 text-xs">

<div class="bg-white/5 border border-blue-400/30 rounded-xl p-3.5 flex flex-col justify-between">
  <div>
    <div class="font-bold text-sm text-blue-300 mb-1">1. <code>FlightBST</code></div>
    <div class="text-[11px] font-mono text-blue-200/80 mb-2">Binary Search Tree</div>
    <p class="opacity-85 leading-relaxed mb-2">
      Orders <code>Flight</code> nodes chronologically by 24-hour <code>"HH:mm"</code> departure time.
    </p>
    <p class="opacity-85 leading-relaxed">
      <strong>System Application:</strong> Maintained as a write-through tree in <code>FlightCatalogService</code> to power chronological listing in <code>FlightPanel</code>.
    </p>
  </div>
  <div class="mt-3 pt-2 border-t border-white/10 text-[11px] font-mono opacity-80">
    Insert: O(log n) avg · In-order: O(n)<br/>
    Search / Delete by ID: O(n)
  </div>
</div>

<div class="bg-white/5 border border-emerald-400/30 rounded-xl p-3.5 flex flex-col justify-between">
  <div>
    <div class="font-bold text-sm text-emerald-300 mb-1">2. <code>CustomerHashTable</code></div>
    <div class="text-[11px] font-mono text-emerald-200/80 mb-2">Separate-Chaining Hash Table</div>
    <p class="opacity-85 leading-relaxed mb-2">
      Maps <code>username</code> keys to <code>User</code> objects using linked-list collision chains.
    </p>
    <p class="opacity-85 leading-relaxed">
      <strong>System Application:</strong> Pre-loaded on startup by <code>CustomerRegistryService</code> (capacity 50) for fast <code>LoginFrame</code> authentication with MySQL fallback.
    </p>
  </div>
  <div class="mt-3 pt-2 border-t border-white/10 text-[11px] font-mono opacity-80">
    Put / Get / Remove: O(1) avg<br/>
    Worst-case (collision): O(n)
  </div>
</div>

<div class="bg-white/5 border border-amber-400/30 rounded-xl p-3.5 flex flex-col justify-between">
  <div>
    <div class="font-bold text-sm text-amber-300 mb-1">3. <code>PackageQuickSort</code></div>
    <div class="text-[11px] font-mono text-amber-200/80 mb-2">In-Place QuickSort</div>
    <p class="opacity-85 leading-relaxed mb-2">
      Hand-written divide-and-conquer sort supporting ascending and descending order.
    </p>
    <p class="opacity-85 leading-relaxed">
      <strong>System Application:</strong> Drives <code>PackagePanel</code>'s toggleable <code>Sort Price (↑/↓)</code> and <code>Sort Rating (↑/↓)</code> buttons for matched deals.
    </p>
  </div>
  <div class="mt-3 pt-2 border-t border-white/10 text-[11px] font-mono opacity-80">
    Average: O(n log n) · Space: O(log n)<br/>
    Worst-case: O(n²)
  </div>
</div>

</div>

---

# Database Design & Connectivity
<p class="!mt-0 !mb-2 text-sm opacity-85">Normalized MySQL schema (<code>travel_booking_db</code>) connected via JDBC (<code>DBConnection</code>):</p>

<div class="grid grid-cols-12 gap-4 mt-1 items-center">

<div class="col-span-7 flex justify-center items-center">

```mermaid {scale: 0.45}
erDiagram
    users {
        VARCHAR_50 username PK
        VARCHAR_255 password
        VARCHAR_20 role
    }
    flights {
        VARCHAR_20 flight_id PK
        VARCHAR_100 departure
        VARCHAR_5 departure_time
        VARCHAR_100 arrival
        VARCHAR_5 arrival_time
        DOUBLE price
    }
    hotels {
        VARCHAR_20 hotel_id PK
        VARCHAR_100 name
        VARCHAR_100 location
        DOUBLE rating
        DOUBLE price_per_night
    }
    bookings {
        INT booking_id PK "AUTO_INCREMENT"
        VARCHAR_50 username FK
        VARCHAR_20 flight_id FK "NULLABLE"
        VARCHAR_20 hotel_id FK "NULLABLE"
        DOUBLE total_price
    }
    users ||--o{ bookings : "ON DELETE CASCADE"
    flights |o--o{ bookings : "ON DELETE SET NULL"
    hotels |o--o{ bookings : "ON DELETE SET NULL"
```

</div>

<div class="col-span-5 space-y-2 text-[11px] leading-snug">
  <div class="bg-white/5 border border-blue-400/25 rounded-xl p-2.5">
    <div class="font-bold text-xs text-blue-300 mb-0.5">JDBC Connectivity</div>
    <div class="opacity-85">
      <code>DBConnection.getConnection()</code> loads <code>com.mysql.cj.jdbc.Driver</code> (<code>mysql-connector-j:8.3.0</code>). All service queries use parameterized <code>PreparedStatement</code>s.
    </div>
  </div>
  <div class="bg-white/5 border border-emerald-400/25 rounded-xl p-2.5">
    <div class="font-bold text-xs text-emerald-300 mb-0.5">Referential Integrity</div>
    <div class="opacity-85">
      Deleting a user cascades to their bookings; deleting a flight or hotel sets its booking FK to <code>NULL</code> so historical records stay intact.
    </div>
  </div>
  <div class="bg-white/5 border border-amber-400/25 rounded-xl p-2.5">
    <div class="font-bold text-xs text-amber-300 mb-0.5">Live-Seeding Compliance</div>
    <div class="opacity-85">
      <code>database/01_admin.sql</code> seeds <strong>only</strong> <code>admin</code> / <code>admin123</code>. All operational records are created live via the GUI.
    </div>
  </div>
</div>

</div>

---

# Challenges and Limitations
<p class="!mt-0 !mb-2 text-sm opacity-85">Key engineering obstacles resolved during development and current system boundaries:</p>

<div class="grid grid-cols-2 gap-4 mt-1 text-[11px] leading-snug">

<div class="bg-white/5 border border-emerald-400/30 rounded-xl p-3">
  <h3 class="font-bold text-xs text-emerald-300 mb-1.5">Challenges &amp; Solutions</h3>
  <ul class="space-y-1.5 opacity-90 list-disc list-inside">
    <li><strong>Absolute Layout + Theming (No External UI Libs):</strong> Built a custom recursive <code>ThemeApplier</code> &amp; <code>ThemeManager</code> that restyles Swing components in-place without altering <code>setBounds()</code> or using FlatLaf.</li>
    <li><strong>Security Without Third-Party Libs:</strong> Implemented 16-byte <code>SecureRandom</code> salted SHA-256 in <code>PasswordUtil</code> using only JDK APIs, plus an EDT-safe 30s <code>Timer</code> lockout.</li>
    <li><strong>Keeping DSA Synced with MySQL:</strong> Used write-through updates on <code>FlightBST</code> and reflection-decoupled <code>ds.*</code> calls with automatic JDBC fallback.</li>
    <li><strong>User-Friendly Error Handling:</strong> Replaced raw exceptions with specific <code>NumberFormatException</code> and <code>IllegalArgumentException</code> validation dialogs.</li>
  </ul>
</div>

<div class="bg-white/5 border border-amber-400/30 rounded-xl p-3">
  <h3 class="font-bold text-xs text-amber-300 mb-1.5">Current Limitations</h3>
  <ul class="space-y-1.5 opacity-90 list-disc list-inside">
    <li><strong>Unbalanced BST:</strong> <code>FlightBST</code> is not self-balancing (AVL/Red-Black), so inserting already-sorted departure times degrades operations to <code>O(n)</code>.</li>
    <li><strong>Fixed Hash Table Capacity:</strong> <code>CustomerHashTable</code> initializes with 50 buckets and does not dynamically rehash as user count grows.</li>
    <li><strong>Local Single-Node Deployment:</strong> Configured for a local MySQL instance (<code>localhost:3306</code>) rather than a cloud-hosted or multi-user concurrent pool.</li>
    <li><strong>Exact-Location Package Matching:</strong> <code>PackagePanel</code> pairs flights and hotels strictly by matching arrival city and hotel location strings.</li>
  </ul>
</div>

</div>

<div class="mt-2.5 text-center">
  <span class="px-5 py-1.5 rounded-full bg-blue-500/15 border border-blue-400/30 text-blue-300 font-semibold text-xs">
    Ready for Live GUI System Demonstration &amp; Q&amp;A
  </span>
</div>
