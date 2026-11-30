---
theme: seriph
title: Travel Booking System (Group 9) — Engineering & DSA Showcase
info: |
  DSA Travel Booking System (Java 21 + Swing + MySQL JDBC + Custom DSA)
  Engineering Decisions, Professor Rule Compliance, Patch Changelogs, ADRs & Live Demo Guide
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
    <span class="px-3 py-1 rounded-full text-xs font-semibold tracking-wider bg-blue-500/20 border border-blue-400/40 text-blue-300">JAVA 21</span>
    <span class="px-3 py-1 rounded-full text-xs font-semibold tracking-wider bg-indigo-500/20 border border-indigo-400/40 text-indigo-300">SWING · setLayout(null)</span>
    <span class="px-3 py-1 rounded-full text-xs font-semibold tracking-wider bg-emerald-500/20 border border-emerald-400/40 text-emerald-300">MYSQL JDBC ONLY</span>
    <span class="px-3 py-1 rounded-full text-xs font-semibold tracking-wider bg-amber-500/20 border border-amber-400/40 text-amber-300">CUSTOM DSA</span>
  </div>

  <h1 class="!text-5xl font-bold tracking-tight mb-2">
    Travel Booking System
  </h1>
  <p class="text-lg opacity-80 mb-7 max-w-2xl">
    Group 9 — Engineering Evolution, Architecture Decisions &amp; DSA Showcase
  </p>

  <div class="grid grid-cols-3 gap-4 w-full max-w-4xl text-left">
    <div class="bg-white/5 border border-white/12 rounded-xl p-4">
      <div class="text-sm font-bold text-blue-300 mb-1">100% Rule Compliant</div>
      <div class="text-xs opacity-75 leading-relaxed">Absolute <code>setLayout(null)</code> positioning, JDBC-only <code>pom.xml</code>, and live GUI seeding.</div>
    </div>
    <div class="bg-white/5 border border-white/12 rounded-xl p-4">
      <div class="text-sm font-bold text-emerald-300 mb-1">3-Tier + Reflection</div>
      <div class="text-xs opacity-75 leading-relaxed"><code>gui</code> → <code>service</code> (<code>CrudService&lt;T, ID&gt;</code>) → reflected <code>ds.*</code> &amp; MySQL.</div>
    </div>
    <div class="bg-white/5 border border-white/12 rounded-xl p-4">
      <div class="text-sm font-bold text-amber-300 mb-1">Hardened &amp; Themed</div>
      <div class="text-xs opacity-75 leading-relaxed">Salted SHA-256, 30s brute-force lockout, &amp; 8 persistent live themes.</div>
    </div>
  </div>
</div>

---

# Strict Professor Rule Compliance
Every engineering decision was shaped around **three non-negotiable course constraints**:

<div class="grid grid-cols-3 gap-4 mt-3">

<div v-click class="bg-white/5 border border-blue-400/30 rounded-xl p-4 flex flex-col justify-between">
  <div>
    <span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-blue-500/20 border border-blue-400/40 text-blue-300 mb-2">RULE 01</span>
    <h3 class="text-lg font-bold mb-1.5">Absolute Positioning</h3>
    <p class="text-xs opacity-85 leading-relaxed">
      Every <code>JFrame</code>, <code>JPanel</code>, and custom <code>JDialog</code> uses <code>setLayout(null)</code> and manual <code>setBounds(x, y, w, h)</code>. Zero visual GUI builders.
    </p>
  </div>
  <div class="mt-3 pt-2.5 border-t border-white/10 text-[11px] font-mono text-blue-200/80">
    LoginFrame · MainFrame (1060×750)<br/>6 Tab Panels · Nested JDialogs
  </div>
</div>

<div v-click class="bg-white/5 border border-emerald-400/30 rounded-xl p-4 flex flex-col justify-between">
  <div>
    <span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-emerald-500/20 border border-emerald-400/40 text-emerald-300 mb-2">RULE 02</span>
    <h3 class="text-lg font-bold mb-1.5">Zero External Libraries</h3>
    <p class="text-xs opacity-85 leading-relaxed">
      <code>pom.xml</code> declares <strong>only</strong> <code>mysql-connector-j:8.3.0</code>. No FlatLaf, BCrypt, or Apache Commons.
    </p>
  </div>
  <div class="mt-3 pt-2.5 border-t border-white/10 text-[11px] font-mono text-emerald-200/80">
    JDK 21 MessageDigest · SecureRandom<br/>Preferences · java.lang.reflect
  </div>
</div>

<div v-click class="bg-white/5 border border-amber-400/30 rounded-xl p-4 flex flex-col justify-between">
  <div>
    <span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-amber-500/20 border border-amber-400/40 text-amber-300 mb-2">RULE 03</span>
    <h3 class="text-lg font-bold mb-1.5">GUI Live-Seeding</h3>
    <p class="text-xs opacity-85 leading-relaxed">
      <code>database/01_admin.sql</code> seeds <strong>only</strong> <code>admin</code> / <code>admin123</code> (<code>ADMIN</code>). Zero <code>02_*.sql</code> sample data scripts.
    </p>
  </div>
  <div class="mt-3 pt-2.5 border-t border-white/10 text-[11px] font-mono text-amber-200/80">
    Flights, Hotels, Customers &amp; Bookings<br/>created live through the GUI
  </div>
</div>

</div>

<div class="mt-3 bg-white/4 border border-white/10 rounded-xl px-4 py-2 text-xs flex items-center justify-between">
  <span class="opacity-80"><strong>Design Impact:</strong> Constraints directly motivated custom <code>ThemeApplier</code>, JDK <code>PasswordUtil</code>, and reflection-decoupled <code>ds.*</code>.</span>
  <span class="font-mono text-blue-300">pom.xml · 01_admin.sql</span>
</div>

---

# System Architecture (ADR-001 & ADR-004)
Strict 3-tier separation: **GUI** never touches SQL directly; **Services** coordinate **MySQL** and **Reflected DSA**.

<div class="flex justify-center items-center -my-2">

```mermaid {scale: 0.58}
flowchart LR
    subgraph GUI["gui/ (setLayout(null) + ThemeApplier)"]
        direction TB
        LF["LoginFrame + MainFrame (1060x750)"]
        FP["FlightPanel + HotelPanel"]
        PP["Package + Booking + History + Settings"]
    end

    subgraph SVC["service/ (CrudService&lt;T, ID&gt;)"]
        direction TB
        CRS["CustomerRegistryService + PasswordUtil"]
        FCS["FlightCatalogService"]
        BMS["BookingManagementService + ExportUtil"]
    end

    subgraph DS["ds/ (Reflection) &amp; DB"]
        direction TB
        CHT["CustomerHashTable — O(1)"]
        FBST["FlightBST — O(log n) / O(n)"]
        PQS["PackageQuickSort — O(n log n)"]
        DB[("MySQL: travel_booking_db")]
    end

    LF --> CRS
    FP --> FCS
    PP --> BMS
    CRS -.-> CHT
    FCS -.-> FBST
    PP -.-> PQS
    CRS & FCS & BMS --> DB
```

</div>

<div class="grid grid-cols-3 gap-3 mt-1 text-[11px] leading-snug">
  <div class="bg-white/5 border border-white/10 rounded-lg px-3 py-1.5">
    <strong class="text-blue-300">GUI Layer:</strong> Pure Swing views; <code>ThemeManager</code> updates colors without altering bounds.
  </div>
  <div class="bg-white/5 border border-white/10 rounded-lg px-3 py-1.5">
    <strong class="text-emerald-300">Service Layer:</strong> Owns validation, <code>PreparedStatement</code> SQL, and <code>CrudService</code>.
  </div>
  <div class="bg-white/5 border border-white/10 rounded-lg px-3 py-1.5">
    <strong class="text-amber-300">DSA + DB Layer:</strong> Reflected <code>ds.*</code> structures accelerate sorting/caching with JDBC fallback.
  </div>
</div>

---

# Development Evolution: Changelogs & ADRs
Chronological progression across 7 milestones from baseline compliance to a polished, themed app:

<div class="grid grid-cols-2 gap-2 text-[11px] leading-tight mt-1.5">

<div class="bg-white/5 border border-white/12 rounded-lg px-2.5 py-1.5">
  <div class="flex justify-between items-center">
    <span class="font-bold text-blue-300">Patch 0 · Blueprint Alignment</span>
    <code class="text-[10px] opacity-70">0f0d630</code>
  </div>
  <div class="opacity-85 my-0.5">Removed <code>BookingPriorityQueue</code> &amp; <code>02_customers.sql</code>; added <code>CustomerHashTable</code> &amp; <code>PackageQuickSort</code>.</div>
  <div class="text-blue-200/80"><strong>ADR-001:</strong> Reflection-decoupled DSA with JDBC fallback.</div>
</div>

<div class="bg-white/5 border border-white/12 rounded-lg px-2.5 py-1.5">
  <div class="flex justify-between items-center">
    <span class="font-bold text-emerald-300">Patch 1 · Cryptographic Security</span>
    <code class="text-[10px] opacity-70">ddd2758, 39ecbf7</code>
  </div>
  <div class="opacity-85 my-0.5">Added <code>PasswordUtil</code> (16B salt + SHA-256), constant-time verify, &amp; <code>VARCHAR(255)</code> schema.</div>
  <div class="text-emerald-200/80"><strong>ADR-002:</strong> Salted SHA-256 + legacy <code>admin123</code> seed compatibility.</div>
</div>

<div class="bg-white/5 border border-white/12 rounded-lg px-2.5 py-1.5">
  <div class="flex justify-between items-center">
    <span class="font-bold text-indigo-300">Patch 2 · UX, Throttling &amp; Guards</span>
    <code class="text-[10px] opacity-70">4a835b1, 5abd5a3</code>
  </div>
  <div class="opacity-85 my-0.5"><code>1060×750</code> frame, <code>CustomerHistoryPanel</code>, 30s lockout, &amp; <code>ADMIN</code>-only Report.</div>
  <div class="text-indigo-200/80"><strong>ADR-003:</strong> EDT-safe Swing <code>Timer</code> throttling &amp; role-gated UI.</div>
</div>

<div class="bg-white/5 border border-white/12 rounded-lg px-2.5 py-1.5">
  <div class="flex justify-between items-center">
    <span class="font-bold text-amber-300">Patch 3 (P1–P3) · Layering &amp; BST</span>
    <code class="text-[10px] opacity-70">813eb56 – 05c4390</code>
  </div>
  <div class="opacity-85 my-0.5">Routed GUI JDBC through services; added <code>FlightBST.search/delete</code> &amp; persistent sync.</div>
  <div class="text-amber-200/80"><strong>ADR-004:</strong> Strict GUI → Service → DB/DSA with write-through BST.</div>
</div>

<div class="bg-white/5 border border-white/12 rounded-lg px-2.5 py-1.5">
  <div class="flex justify-between items-center">
    <span class="font-bold text-pink-300">Patch 4 (P4–P7) · DRY &amp; Contracts</span>
    <code class="text-[10px] opacity-70">1acd3b5, 5e3aa9a</code>
  </div>
  <div class="opacity-85 my-0.5">Friendly <code>NumberFormatException</code>/<code>IllegalArgumentException</code> popups, <code>ExportUtil</code>, <code>CrudService</code>.</div>
  <div class="text-pink-200/80"><strong>ADR-005:</strong> Unified generic CRUD contract &amp; shared export pathing.</div>
</div>

<div class="bg-white/5 border border-white/12 rounded-lg px-2.5 py-1.5">
  <div class="flex justify-between items-center">
    <span class="font-bold text-cyan-300">Patch 5–6 · Theming &amp; Beta Merge</span>
    <code class="text-[10px] opacity-70">0732cd2 – 62b854e</code>
  </div>
  <div class="opacity-85 my-0.5">8-theme <code>gui.theme</code> engine, <code>SettingsPanel</code>, <code>app_icon.png</code>, filtered <code>nightly</code> → <code>beta</code> merge.</div>
  <div class="text-cyan-200/80"><strong>ADR-006/007:</strong> Zero-dependency theming &amp; clean deliverable repo.</div>
</div>

</div>

---

# Magic Move #1: Service Routing & Persistent `FlightBST` (P1–P3)
From ephemeral per-call BST sorting to a **persistent, write-through reflected BST** implementing `CrudService<Flight, String>`:

````md magic-move {lines: true}
```java {1-6}
// Before (P1): Ephemeral BST created on every load;
// updates/deletes did not update an in-memory tree.
public List<Flight> getSortedFlightsBST() throws SQLException {
    List<Flight> dbFlights = loadFlightsFromDatabase();
    return sortFlightsWithBST(dbFlights);
}
```

```java {1-12}
// After (P2–P3): Persistent reflected FlightBST + CrudService<Flight, String>
public class FlightCatalogService implements CrudService<Flight, String> {
    private final Object flightBst;
    private final Method insertMethod, getSortedFlightsMethod, searchMethod, deleteMethod;

    public void updateFlight(Flight flight) throws SQLException {
        executeUpdateSql(flight);            // 1. Persist to MySQL
        deleteFromFlightBst(flight.getFlightId()); // 2. Keep persistent BST in sync
        insertIntoFlightBst(flight);
    }
}
```
````

<div class="mt-3 bg-white/5 border border-white/10 rounded-xl px-4 py-2 text-xs opacity-85">
  <strong>Why this matters:</strong> <code>FlightPanel</code> reads sorted departures without re-allocating a new tree on every CRUD operation, while MySQL remains the durable source of truth.
</div>

---

# DSA Deep Dive: `ds.FlightBST` (Patch P2)
Chronological `"HH:mm"` ordering with **ID-based `search()`** and **in-order successor `delete()`**:

<div class="grid grid-cols-4 gap-2 my-1.5 text-[11px]">
  <div class="bg-white/5 border border-white/10 rounded-lg px-2.5 py-1"><code>insert</code>: <strong>O(log n)</strong> avg</div>
  <div class="bg-white/5 border border-white/10 rounded-lg px-2.5 py-1"><code>search(id)</code>: <strong>O(n)</strong></div>
  <div class="bg-white/5 border border-white/10 rounded-lg px-2.5 py-1"><code>delete(id)</code>: <strong>O(n)</strong> + BST</div>
  <div class="bg-white/5 border border-white/10 rounded-lg px-2.5 py-1"><code>inOrder</code>: <strong>O(n)</strong></div>
</div>

```java {1-5|7-13|14-21|all}
public boolean delete(String flightId) {
    Flight target = search(flightId);
    if (target == null) return false;
    root = deleteRec(root, target);
    return true;
}

private Node deleteRec(Node node, Flight target) {
    if (node == null) return null;
    int cmp = target.getDepartureTime().compareTo(node.flight.getDepartureTime());
    if (cmp < 0) node.left = deleteRec(node.left, target);
    else if (cmp > 0) node.right = deleteRec(node.right, target);
    else if (!target.getFlightId().equalsIgnoreCase(node.flight.getFlightId())) {
        node.right = deleteRec(node.right, target); // equal times go right
    } else {
        if (node.left == null) return node.right;
        if (node.right == null) return node.left;
        Node successor = minNode(node.right);
        node.flight = successor.flight;
        node.right = deleteRec(node.right, successor.flight);
    }
    return node;
}
```

---
layout: two-cols
---

<div class="pr-3">

# `CustomerHashTable`
Separate-chaining hash table (**O(1)** avg `put`, `get`, `remove`):

```java {1-3|5-14|all}
private int bucketIndex(String key) {
    return (key.hashCode() & 0x7fffffff) % buckets.length;
}

public User get(String key) {
    if (key == null) return null;
    HashNode curr = buckets[bucketIndex(key)];
    while (curr != null) {
        if (curr.key.equals(key)) return curr.value;
        curr = curr.next;
    }
    return null;
}
```

<div class="bg-white/5 border border-white/10 rounded-xl p-2.5 text-[11px] opacity-85 mt-2">
  <strong>Integration:</strong> Pre-loaded on <code>LoginFrame</code> startup via <code>CustomerRegistryService</code> (capacity 50) with MySQL fallback.
</div>
</div>

::right::

<div class="pl-3">

# `PackageQuickSort`
Hand-written QuickSort (**O(n log n)** avg) for destination-matched packages:

```java {1-8|10-14|all}
public static void sortByPrice(
        List<PackageDeal> packages,
        int low, int high, boolean ascending) {
    if (validRange(packages, low, high)) {
        int pivot = partitionByPrice(packages, low, high, ascending);
        sortByPrice(packages, low, pivot - 1, ascending);
        sortByPrice(packages, pivot + 1, high, ascending);
    }
}

private static boolean comesBefore(
        double value, double pivot, boolean ascending) {
    return ascending ? value <= pivot : value >= pivot;
}
```

<div class="bg-white/5 border border-white/10 rounded-xl p-2.5 text-[11px] opacity-85 mt-2">
  <strong>Integration:</strong> Powers <code>PackagePanel</code>'s toggleable <code>Sort Price (↑/↓)</code> &amp; <code>Sort Rating (↑/↓)</code> buttons.
</div>
</div>

---

# Magic Move #2: Cryptographic Security (`PasswordUtil`, Patch 1)
Upgrading from plaintext comparison to **16-byte `SecureRandom` salt + SHA-256 + constant-time `MessageDigest.isEqual()`**:

````md magic-move {lines: true}
```java {1-4}
// Before: Vulnerable plaintext comparison
if (u != null && u.getPassword().equals(password)) {
    return u;
}
```

```java {1-14}
// After (ADR-002): Zero-dependency Salted SHA-256 + Legacy Seed Fallback
public static String hashPassword(String plainPassword) {
    byte[] salt = new byte[16];
    SECURE_RANDOM.nextBytes(salt);
    String saltHex = HexFormat.of().formatHex(salt);
    return saltHex + "$" + computeSha256(saltHex + plainPassword);
}
public static boolean verifyPassword(String candidate, String stored) {
    if (stored.contains("$")) {
        String[] tokens = stored.split("\\$", 2);
        String computed = computeSha256(tokens[0] + candidate);
        return MessageDigest.isEqual(computed.getBytes(UTF_8), tokens[1].getBytes(UTF_8));
    }
    return MessageDigest.isEqual(candidate.getBytes(UTF_8), stored.getBytes(UTF_8)); // admin123 seed
}
```
````

---
layout: two-cols
---

<div class="pr-3">

# Brute-Force Throttling
`LoginFrame` locks `btnLogin` for **30s** after **3** failed attempts via `javax.swing.Timer`:

```java {1-11}
failedAttempts++;
if (failedAttempts >= 3) {
    triggerThrottleLockout(); // 30s Timer
} else {
    int remaining = 3 - failedAttempts;
    ThemeApplier.showMessageDialog(this,
        "Invalid credentials! (" + remaining
        + " attempt" + (remaining > 1 ? "s" : "")
        + " remaining before lockout)",
        "Login Failed", JOptionPane.ERROR_MESSAGE);
}
```

<div class="bg-white/5 border border-white/10 rounded-xl p-2.5 text-[11px] opacity-80 mt-2">
  Live EDT countdown: <code>Login (30s)</code> → <code>Login (1s)</code> → <code>Login</code>.
</div>
</div>

::right::

<div class="pl-3">

# Defense-in-Depth Layers

<div class="space-y-2.5 mt-2">
  <div class="bg-white/5 border border-blue-400/25 rounded-xl p-3">
    <div class="font-bold text-xs text-blue-300 mb-0.5">Password Complexity Policy</div>
    <div class="text-[11px] opacity-80 leading-snug"><code>validatePasswordStrength()</code> enforces &ge; 6 chars, &ge; 1 digit (0–9), and rejects username substrings (exempting <code>admin123</code>).</div>
  </div>
  <div class="bg-white/5 border border-emerald-400/25 rounded-xl p-3">
    <div class="font-bold text-xs text-emerald-300 mb-0.5">ADMIN-Only System Report</div>
    <div class="text-[11px] opacity-80 leading-snug"><code>BookingPanel</code> only instantiates <code>btnReport</code> when <code>"ADMIN".equals(parent.getCurrentRole())</code>.</div>
  </div>
  <div class="bg-white/5 border border-amber-400/25 rounded-xl p-3">
    <div class="font-bold text-xs text-amber-300 mb-0.5">SQL Injection Prevention</div>
    <div class="text-[11px] opacity-80 leading-snug">100% of dynamic queries across all 3 service classes use parameterized <code>PreparedStatement</code>s.</div>
  </div>
</div>

</div>

---

# Magic Move #3: DRY Contracts & Friendly Validation (P4–P7)
Eliminating duplicated export paths and replacing generic exception catches with clear user feedback:

````md magic-move {lines: true}
```java {1-8}
// Before (P4): Duplicated Desktop path resolution & raw Exception catch
File dir = new File(System.getProperty("user.home"), "Desktop");
if (!dir.exists()) dir = new File(System.getProperty("user.home"));
try {
    flightService.addFlight(new Flight(id, dep, depT, arr, arrT, Double.parseDouble(price)));
} catch (Exception ex) {
    JOptionPane.showMessageDialog(this, "Error: " + ex.getMessage());
}
```

```java {1-10}
// After (P4–P7): Shared ExportUtil + CrudService<T, ID> + specific validation
File dir = ExportUtil.getExportDirectory();
try {
    flightService.create(new Flight(id, dep, depT, arr, arrT, Double.parseDouble(price)));
} catch (NumberFormatException ex) {
    ThemeApplier.showMessageDialog(this, "Please enter a valid numeric price.",
        "Invalid Input", JOptionPane.WARNING_MESSAGE);
} catch (IllegalArgumentException ex) {
    ThemeApplier.showMessageDialog(this, ex.getMessage(),
        "Validation Error", JOptionPane.WARNING_MESSAGE);
}
```
````

---

# Magic Move #4: Zero-Dependency Theming Engine (Patch 5)
Styling **frames, panels, dialogs, and `JOptionPane`s** across 8 themes without FlatLaf and without breaking `setLayout(null)`:

````md magic-move {lines: true}
```java {1-7}
// ThemeManager: Singleton + Observer + java.util.prefs.Preferences
public void applyTheme(Theme theme) {
    this.currentTheme = (theme != null) ? theme : ThemeCatalog.DEFAULT;
    for (Consumer<Theme> listener : new ArrayList<>(listeners)) {
        listener.accept(this.currentTheme);
    }
}
```

```java {1-11}
// ThemeApplier: Recursive in-place styling (null resets restore JDK defaults)
public static void apply(JFrame frame, Theme theme) {
    if (frame == null) return;
    Theme t = (theme != null) ? theme : ThemeCatalog.DEFAULT;
    boolean isDefault = (t.getBackground() == null);
    frame.getContentPane().setBackground(isDefault ? null : t.getBackground());
    applyToChildren(frame.getContentPane(), t, isDefault);
    frame.repaint();
}
```
````

<div class="mt-3 bg-white/5 border border-white/10 rounded-xl px-4 py-2 text-xs opacity-85">
  <strong>Preserving Layout &amp; Borders:</strong> <code>ThemeApplier</code> never touches <code>LayoutManager</code> or <code>setBounds()</code>, and restores default JDK borders on <code>Default (No Style)</code>.
</div>

---

# UI/UX: `ThemeCatalog` (8 Palettes) & `SettingsPanel`
Live preview (`ThemePreviewUtil`), instant switching, and cross-session persistence via `Preferences`:

<div class="grid grid-cols-4 gap-2.5 mt-2.5 text-[11px]">
  <div class="bg-white/5 border border-white/15 rounded-lg p-2.5">
    <div class="font-bold mb-0.5">Default (No Style)</div>
    <div class="opacity-70">Unmodified JDK Swing look</div>
  </div>
  <div class="bg-white/5 border border-white/15 rounded-lg p-2.5">
    <div class="font-bold mb-0.5 flex items-center gap-1.5"><span class="inline-block w-2.5 h-2.5 rounded-sm border border-white/30" style="background:#F8FAFC"></span>Light</div>
    <div class="opacity-70 flex items-center gap-1"><code>#F8FAFC</code> · <span class="inline-block w-2.5 h-2.5 rounded-full" style="background:#2563EB"></span></div>
  </div>
  <div class="bg-white/5 border border-white/15 rounded-lg p-2.5">
    <div class="font-bold mb-0.5 flex items-center gap-1.5"><span class="inline-block w-2.5 h-2.5 rounded-sm border border-white/30" style="background:#1E2026"></span>Dark</div>
    <div class="opacity-70 flex items-center gap-1"><code>#1E2026</code> · <span class="inline-block w-2.5 h-2.5 rounded-full" style="background:#60A5FA"></span></div>
  </div>
  <div class="bg-white/5 border border-white/15 rounded-lg p-2.5">
    <div class="font-bold mb-0.5 flex items-center gap-1.5"><span class="inline-block w-2.5 h-2.5 rounded-sm border border-white/30" style="background:#282A36"></span>Dracula</div>
    <div class="opacity-70"><code>#282A36</code> · High-contrast</div>
  </div>
  <div class="bg-white/5 border border-white/15 rounded-lg p-2.5">
    <div class="font-bold mb-0.5 flex items-center gap-1.5"><span class="inline-block w-2.5 h-2.5 rounded-sm border border-white/30" style="background:#FDF6E3"></span>Solarized Light</div>
    <div class="opacity-70 flex items-center gap-1"><code>#FDF6E3</code> · <span class="inline-block w-2.5 h-2.5 rounded-full" style="background:#268BD2"></span></div>
  </div>
  <div class="bg-white/5 border border-white/15 rounded-lg p-2.5">
    <div class="font-bold mb-0.5 flex items-center gap-1.5"><span class="inline-block w-2.5 h-2.5 rounded-sm border border-white/30" style="background:#002B36"></span>Solarized Dark</div>
    <div class="opacity-70 flex items-center gap-1"><code>#002B36</code> · <span class="inline-block w-2.5 h-2.5 rounded-full" style="background:#268BD2"></span></div>
  </div>
  <div class="bg-white/5 border border-white/15 rounded-lg p-2.5">
    <div class="font-bold mb-0.5 flex items-center gap-1.5"><span class="inline-block w-2.5 h-2.5 rounded-sm border border-white/30" style="background:#FBF1C7"></span>Gruvbox Light</div>
    <div class="opacity-70 flex items-center gap-1"><code>#FBF1C7</code> · <span class="inline-block w-2.5 h-2.5 rounded-full" style="background:#D65D0E"></span></div>
  </div>
  <div class="bg-white/5 border border-white/15 rounded-lg p-2.5">
    <div class="font-bold mb-0.5 flex items-center gap-1.5"><span class="inline-block w-2.5 h-2.5 rounded-sm border border-white/30" style="background:#282828"></span>Gruvbox Dark</div>
    <div class="opacity-70 flex items-center gap-1"><code>#282828</code> · <span class="inline-block w-2.5 h-2.5 rounded-full" style="background:#FE8019"></span></div>
  </div>
</div>

<div class="grid grid-cols-2 gap-3.5 mt-3">
  <div class="bg-white/5 border border-blue-400/25 rounded-xl p-3">
    <div class="font-bold text-xs text-blue-300 mb-1">Dashboard UX (<code>MainFrame</code>)</div>
    <div class="text-[11px] opacity-85 leading-snug">6 tabs, 64×64 <code>app_icon.png</code>, table-selection auto-fill, real-time <code>KeyAdapter</code> search filtering, and live DB/BST status bar metrics.</div>
  </div>
  <div class="bg-white/5 border border-emerald-400/25 rounded-xl p-3">
    <div class="font-bold text-xs text-emerald-300 mb-1">Unified Booking Details (<code>BookingPanel</code>)</div>
    <div class="text-[11px] opacity-85 leading-snug"><code>View Details</code> merges Itinerary + Invoice into one themed <code>JDialog</code> with inline <code>.md</code> &amp; <code>.csv</code> exports via <code>ExportUtil</code>.</div>
  </div>
</div>

---

# Live Demo Flow & Summary

<div class="grid grid-cols-2 gap-4 mt-3">
<div class="bg-white/5 border border-blue-400/25 rounded-xl p-4">
  <h3 class="font-bold text-sm text-blue-300 mb-2">Recommended Demo Sequence</h3>
  <ol class="list-decimal list-inside space-y-1.5 text-xs opacity-90 leading-snug">
    <li>Run <code>mysql -u root &lt; database/01_admin.sql</code></li>
    <li>Launch <code>mvn exec:java</code> → trigger 3x failed login (30s lockout)</li>
    <li>Login as <code>admin</code> / <code>admin123</code> → live-seed Flights &amp; Hotels</li>
    <li>Show <code>FlightBST</code> chronological sort &amp; <code>PackageQuickSort</code> toggles</li>
    <li>Switch themes in <strong>Settings</strong> → open themed <code>View Details</code> &amp; <code>System Report</code></li>
  </ol>
</div>

<div class="bg-white/5 border border-emerald-400/25 rounded-xl p-4">
  <h3 class="font-bold text-sm text-emerald-300 mb-2">Engineering Takeaways</h3>
  <ul class="list-disc list-inside space-y-1.5 text-xs opacity-90 leading-snug">
    <li><strong>100% Compliant:</strong> <code>setLayout(null)</code>, JDBC-only <code>pom.xml</code>, live seeding.</li>
    <li><strong>Clean Layers:</strong> <code>CrudService&lt;T, ID&gt;</code> + reflection-decoupled DSA.</li>
    <li><strong>Secure:</strong> Salted SHA-256, constant-time verify, role-gated reports.</li>
    <li><strong>Polished:</strong> 8 persistent themes, friendly validation, unified exports.</li>
  </ul>
</div>
</div>

<div class="mt-5 text-center">
  <span class="px-5 py-2 rounded-full bg-blue-500/15 border border-blue-400/30 text-blue-300 font-semibold text-sm">
    Thank you! Questions &amp; Live Demo
  </span>
</div>