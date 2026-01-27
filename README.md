/***********************
 * AGAP Front-end (Demo)
 * - localStorage only
 * - Front-end only
 ***********************/

/* SERVICES CATALOG */
const SERVICE_CATALOG = {
  "HOUSE REPAIR": [
    "Electrician","Plumber","Carpenter","Painter","Mason","Tile Installer",
    "Roof Repair Specialist","Door & Window Repair","Furniture Repair","Handyman (General Repairs)"
  ],
  "CARE TAKING": [
    "Babysitter","Nanny","Elderly Caregiver","Private Nurse","Home Health Aide",
    "Special Needs Caregiver","Post-Surgery Care Assistant","Companion Care","Child Tutor / Homework Helper"
  ],
  "MAINTENANCE": [
    "House Cleaner","Deep Cleaning Specialist","Office Cleaner","Laundry Service","Pool Cleaner",
    "Pest Control Technician","Gardener / Landscaper","Janitorial Service","Building Maintenance Staff"
  ],
  "BEAUTY CARE": [
    "Hair Stylist","Barber","Makeup Artist","Nail Technician","Lash & Brow Technician",
    "Esthetician / Facial Specialist","Massage Therapist","Bridal Beauty Specialist","Mobile Beauty Professional"
  ],
  "AUTOMOTIVE": [
    "Auto Mechanic","Motorcycle Mechanic","Car Electrician","Tire Repair Specialist","Car Detailer",
    "Auto Aircon Technician","Roadside Assistance","Vehicle Inspector","Car Wash Specialist"
  ],
  "ARTS": [
    "Painter (Artist)","Illustrator","Graphic Designer","Tattoo Artist","Mural Artist",
    "Sculptor","Calligraphy Artist","Digital Artist","Art Restorer"
  ],
  "MUSIC": [
    "Music Teacher (Piano / Guitar / Voice)","Instrument Repair Technician","Music Producer","Sound Engineer",
    "DJ","Live Band Performer","Choir Director","Music Arranger","Recording Studio Assistant"
  ],
  "HEALTH": [
    "General Physician","Dentist","Physical Therapist","Occupational Therapist","Psychologist",
    "Nutritionist / Dietitian","Fitness Trainer","Yoga Instructor","Home Medical Technician"
  ],
  "INDUSTRIAL": [
    "Welder","Machine Operator","CNC Technician","Forklift Operator","Electric Technician",
    "Mechanical Technician","Fabricator","Quality Control Inspector","Safety Officer"
  ],
  "RENTALS (SERVICE-BASED)": [
    "Event Equipment Rental","Sound System Rental","Construction Equipment Rental","Vehicle Rental Service",
    "Generator Rental","Tent & Chair Rental","Camera & Lighting Rental","Tool Rental","Portable Toilet Rental"
  ]
};

/* STORAGE KEYS */
const K = {
  providers: "agap_providers_v3",
  clients: "agap_clients_v3",
  session: "agap_session_v3",
  bookings: "agap_bookings_v3",
  reviews: "agap_reviews_v3",
  blocks: "agap_blocks_v2",
  reports: "agap_reports_v2",
  availability: "agap_availability_v1",
  chats: "agap_chats_v1",
  verifyRequests: "agap_verify_requests_v1",
  theme: "agap_theme_v1",
};

/* STATE */
let providers = loadArray(K.providers);
let clients = loadArray(K.clients);
let bookings = loadArray(K.bookings);
let reviews = loadArray(K.reviews);
let blocks = loadArray(K.blocks);
let reports = loadArray(K.reports);
let availability = loadArray(K.availability);
let chats = loadArray(K.chats);
let verifyRequests = loadArray(K.verifyRequests);

let providerSelectedServices = [];
let bookingDraft = { providerId: null };
let redirectAfterAuth = null;
let reportTargetProviderId = null;
let activeChatBookingIdClient = null;
let activeChatBookingIdProvider = null;

/* moderation */
const BAD_WORDS = ["putangina","tanga","bobo","gago","ulol","punyeta","shit","fuck"];
const REVIEW_FLAG_THRESHOLD = 1;

/* HELPERS */
function byId(id) { return document.getElementById(id); }
function val(id) { return (byId(id)?.value || "").trim(); }
function escapeHTML(str) {
  return String(str)
    .replaceAll("&", "&amp;")
    .replaceAll("<", "&lt;")
    .replaceAll(">", "&gt;")
    .replaceAll('"', "&quot;")
    .replaceAll("'", "&#039;");
}
function escapeQuotes(str) { return String(str).replace(/'/g, "\\'"); }
function makeId() { return "id_" + Math.random().toString(16).slice(2) + "_" + Date.now().toString(16); }
function formatDate(yyyyMmDd) {
  if (!yyyyMmDd) return "";
  try { return new Date(yyyyMmDd + "T00:00:00").toLocaleDateString(); }
  catch { return yyyyMmDd; }
}
function loadArray(key) {
  try {
    const raw = localStorage.getItem(key);
    const parsed = raw ? JSON.parse(raw) : [];
    return Array.isArray(parsed) ? parsed : [];
  } catch { return []; }
}
function saveArray(key, arr) { localStorage.setItem(key, JSON.stringify(arr)); }
function getSession() { try { return JSON.parse(localStorage.getItem(K.session)); } catch { return null; } }
function setSession(sess) { localStorage.setItem(K.session, JSON.stringify(sess)); }
function containsProfanity(text) {
  const t = (text || "").toLowerCase();
  return BAD_WORDS.some(w => t.includes(w));
}
function calcAverage(list) {
  if (!Array.isArray(list) || list.length === 0) return 0;
  const sum = list.reduce((acc, r) => acc + Number(r?.rating || 0), 0);
  return sum / list.length;
}
function fileToDataUrl(file) {
  return new Promise((resolve) => {
    if (!file) return resolve("");
    const reader = new FileReader();
    reader.onload = () => resolve(String(reader.result || ""));
    reader.onerror = () => resolve("");
    reader.readAsDataURL(file);
  });
}

/* PASSWORD HASH (demo) */
async function hashPassword(password) {
  try {
    if (crypto?.subtle?.digest) {
      const enc = new TextEncoder().encode(password);
      const buf = await crypto.subtle.digest("SHA-256", enc);
      const bytes = Array.from(new Uint8Array(buf));
      return bytes.map(b => b.toString(16).padStart(2, "0")).join("");
    }
  } catch {}
  let h = 5381;
  for (let i=0; i<password.length; i++) h = ((h << 5) + h) + password.charCodeAt(i);
  return "fallback_" + (h >>> 0).toString(16);
}

/* ANIMATIONS */
function playPageEnterAnimation(el) {
  if (!el) return;
  el.classList.remove("page-enter");
  void el.offsetWidth;
  el.classList.add("page-enter");
}
function initRevealAnimations() {
  const targets = document.querySelectorAll(
    ".card, .category-card, .result-card, .agap-card, .map-placeholder, .review-item, .chat-item"
  );
  targets.forEach(el => el.classList.add("reveal"));

  if (!("IntersectionObserver" in window)) {
    targets.forEach(el => el.classList.add("is-visible"));
    return;
  }
  const io = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add("is-visible");
        io.unobserve(entry.target);
      }
    });
  }, { threshold: 0.12 });

  targets.forEach(el => io.observe(el));
}

/* THEME */
function applyTheme() {
  const t = localStorage.getItem(K.theme) || "light";
  document.body.classList.toggle("dark", t === "dark");

  const logo = byId("siteLogo");
  if (logo) {
    logo.src = t === "dark"
      ? "assets/logo/logo-dark.png"
      : "assets/logo/logo-light.png";
  }
}
function toggleTheme() {
  const isDark = document.body.classList.contains("dark");
  localStorage.setItem(K.theme, isDark ? "light" : "dark");
  applyTheme();
}

/* NAV (mobile) */
function setupMobileNav() {
  const toggle = byId("navToggle");
  const menu = byId("navMenu");
  if (!toggle || !menu) return;

  toggle.addEventListener("click", () => {
    const isOpen = menu.classList.toggle("open");
    toggle.setAttribute("aria-expanded", String(isOpen));
    toggle.setAttribute("aria-label", isOpen ? "Close menu" : "Open menu");
  });

  menu.addEventListener("click", (e) => {
    if (e.target && e.target.classList.contains("nav-link")) closeMobileMenu();
  });
}
function closeMobileMenu() {
  const toggle = byId("navToggle");
  const menu = byId("navMenu");
  if (menu?.classList.contains("open")) {
    menu.classList.remove("open");
    toggle?.setAttribute("aria-expanded", "false");
    toggle?.setAttribute("aria-label", "Open menu");
  }
}
function setupAccessibleLogo() {
  const logo = document.querySelector(".logo");
  if (!logo) return;
  logo.addEventListener("keydown", (e) => {
    if (e.key === "Enter" || e.key === " ") goHome();
  });
}

/* ROUTING */
function showOnly(pageId) {
  byId("landing-page")?.classList.add("hidden");
  byId("agap-section")?.classList.add("hidden");
  document.querySelectorAll(".page").forEach(p => p.classList.add("hidden"));

  const el = byId(pageId);
  if (!el) return;

  el.classList.remove("hidden");
  el.setAttribute("tabindex", "-1");
  el.focus();

  playPageEnterAnimation(el);
  setTimeout(() => initRevealAnimations(), 50);
}

function showPage(pageId) {
  closeMobileMenu();

  const sess = getSession();
  const needClient = ["booking-page", "client-dashboard"].includes(pageId);
  const needProvider = ["provider-dashboard"].includes(pageId);
  const needAdmin = ["admin-page"].includes(pageId);

  if (needClient && (!sess || sess.role !== "client")) {
    redirectAfterAuth = pageId;
    showOnly("client-auth");
    return;
  }
  if (needProvider && (!sess || sess.role !== "provider")) {
    redirectAfterAuth = pageId;
    showOnly("provider-login");
    return;
  }
  if (needAdmin && (!sess || sess.role !== "admin")) {
    alert("Admin demo login required. Use admin@agap.com / admin123");
    goHome();
    return;
  }

  if (pageId === "provider-dashboard") {
    providerSetTab("bookings");
    renderProviderDashboard();
    providerLoadProfileForm();
    renderProviderAvailability();
    renderProviderChatBookingList();
  }
  if (pageId === "client-dashboard") {
    clientSetTab("bookings");
    renderClientDashboard();
    renderClientChatBookingList();
  }
  if (pageId === "reviews-page") {
    populateReviewProviders();
    renderReviewsList();
  }
  if (pageId === "categories-page") buildCategoryGrid();
  if (pageId === "admin-page") renderAdmin();

  showOnly(pageId);
}

function goHome() {
  closeMobileMenu();
  document.querySelectorAll(".page").forEach(p => p.classList.add("hidden"));
  byId("landing-page")?.classList.remove("hidden");
  byId("agap-section")?.classList.remove("hidden");
  if (byId("results-list")) byId("results-list").innerHTML = "";
  location.hash = "";
  initRevealAnimations();
}

/* DROPDOWNS */
function populateCategoryDropdown(selectId, includeAny = false) {
  const sel = byId(selectId);
  if (!sel) return;

  sel.innerHTML = "";

  if (includeAny) {
    const optAny = document.createElement("option");
    optAny.value = "";
    optAny.textContent = "All Categories";
    sel.appendChild(optAny);
  }

  for (const cat of Object.keys(SERVICE_CATALOG)) {
    const opt = document.createElement("option");
    opt.value = cat;
    opt.textContent = cat;
    sel.appendChild(opt);
  }

  if (!includeAny) sel.value = Object.keys(SERVICE_CATALOG)[0] || "";
}

function populateServiceDropdown(categorySelectId, serviceSelectId, includeAny = false) {
  const catSel = byId(categorySelectId);
  const svcSel = byId(serviceSelectId);
  if (!catSel || !svcSel) return;

  const cat = catSel.value;
  svcSel.innerHTML = "";

  if (includeAny) {
    const optAny = document.createElement("option");
    optAny.value = "";
    optAny.textContent = "All Services";
    svcSel.appendChild(optAny);
  }

  if (!cat) return;

  (SERVICE_CATALOG[cat] || []).forEach(service => {
    const opt = document.createElement("option");
    opt.value = service;
    opt.textContent = service;
    svcSel.appendChild(opt);
  });

  if (!includeAny) svcSel.value = (SERVICE_CATALOG[cat] || [])[0] || "";
}

/* AUTH */
async function clientSignUp() {
  const name = val("client-signup-name");
  const email = val("client-signup-email").toLowerCase();
  const pass = val("client-signup-password");
  const pass2 = val("client-signup-password2");

  if (!name || !email || !pass || !pass2) return alert("Please fill all fields.");
  if (pass !== pass2) return alert("Passwords do not match.");
  if (clients.some(c => c.email === email)) return alert("Email already exists.");

  const passHash = await hashPassword(pass);
  const client = { id: makeId(), name, email, passHash, createdAt: Date.now() };

  clients.push(client);
  saveArray(K.clients, clients);

  setSession({ role:"client", id: client.id });
  updateNav();
  updateBell();
  alert("Account created. Signed in as client.");
  afterAuthRedirect();
}

async function clientSignIn() {
  const email = val("client-login-email").toLowerCase();
  const pass = val("client-login-password");
  if (!email || !pass) return alert("Enter email and password.");

  // Admin demo login
  if (email === "admin@agap.com" && pass === "admin123") {
    setSession({ role:"admin", id:"admin" });
    updateNav();
    updateBell();
    alert("Admin demo signed in.");
    showPage("admin-page");
    return;
  }

  const client = clients.find(c => c.email === email);
  if (!client) return alert("Account not found.");

  const passHash = await hashPassword(pass);
  if (passHash !== client.passHash) return alert("Wrong password.");

  setSession({ role:"client", id: client.id });
  updateNav();
  updateBell();
  afterAuthRedirect();
}

async function providerSignUp() {
  const email = val("pro-signup-email").toLowerCase();
  const pass = val("pro-signup-password");
  const pass2 = val("pro-signup-password2");

  const name = val("pro-name");
  const city = val("pro-city");
  const date = byId("pro-date").value;
  const time = val("pro-time");
  const phone = val("pro-phone");
  const messenger = val("pro-messenger");

  const priceType = byId("pro-price-type").value;
  const priceAmount = Number(byId("pro-price-amount").value || 0);
  const radiusKm = Number(byId("pro-radius").value || 10);

  if (!email || !pass || !pass2) return alert("Fill provider account fields.");
  if (pass !== pass2) return alert("Passwords do not match.");
  if (providers.some(p => p.email === email)) return alert("Provider email already exists.");

  if (!name || !city || !date || !time) return alert("Fill name/city/date/time.");
  if (providerSelectedServices.length === 0) return alert("Add at least 1 service you offer.");

  const passHash = await hashPassword(pass);

  const provider = {
    id: makeId(),
    email,
    passHash,
    profile: { name, city, date, time, phone, messenger },
    services: [...providerSelectedServices],
    pricing: { type: priceType, amount: priceAmount, currency:"PHP" },
    verified: false,
    featured: false,
    subscription: { plan:"Free", active:true },
    serviceRadiusKm: radiusKm,
    createdAt: Date.now()
  };

  providers.push(provider);
  saveArray(K.providers, providers);

  setSession({ role:"provider", id: provider.id });
  providerSelectedServices = [];
  renderProviderServicesList();

  updateNav();
  updateBell();
  alert("Provider account created. Signed in.");
  showPage("provider-dashboard");
}

async function providerSignIn() {
  const email = val("pro-login-email").toLowerCase();
  const pass = val("pro-login-password");
  if (!email || !pass) return alert("Enter email and password.");

  const provider = providers.find(p => p.email === email);
  if (!provider) return alert("Provider account not found.");

  const passHash = await hashPassword(pass);
  if (passHash !== provider.passHash) return alert("Wrong password.");

  setSession({ role:"provider", id: provider.id });
  updateNav();
  updateBell();
  afterAuthRedirect();
}

function logout() {
  localStorage.removeItem(K.session);
  updateNav();
  updateBell();
  alert("Logged out.");
  goHome();
}

function afterAuthRedirect() {
  if (redirectAfterAuth) {
    const p = redirectAfterAuth;
    redirectAfterAuth = null;
    showPage(p);
  } else {
    goHome();
  }
}

/* NAV VISIBILITY */
function updateNav() {
  const sess = getSession();

  const navClientDash = byId("navClientDash");
  const navProviderDash = byId("navProviderDash");
  const navAdmin = byId("navAdmin");
  const navLogout = byId("navLogout");

  [navClientDash, navProviderDash, navAdmin, navLogout].forEach(x => x?.classList.add("hidden"));

  if (!sess) return;

  navLogout?.classList.remove("hidden");
  if (sess.role === "client") navClientDash?.classList.remove("hidden");
  if (sess.role === "provider") navProviderDash?.classList.remove("hidden");
  if (sess.role === "admin") navAdmin?.classList.remove("hidden");
}

/* NOTIFICATIONS */
function updateBell() {
  const sess = getSession();
  const badge = byId("bellCount");
  if (!badge) return;

  let count = 0;
  if (sess?.role === "provider") {
    count = bookings.filter(b => b.providerId === sess.id && b.status === "Pending").length;
  } else if (sess?.role === "client") {
    count = bookings.filter(b => b.clientId === sess.id && ["Accepted","Ongoing","Completed"].includes(b.status)).length;
  } else if (sess?.role === "admin") {
    count = verifyRequests.filter(v => v.status === "Pending").length;
  }

  if (count > 0) {
    badge.textContent = String(count);
    badge.classList.remove("hidden");
  } else {
    badge.classList.add("hidden");
  }
}
function openNotifications() {
  const sess = getSession();
  if (!sess) return alert("Sign in to see notifications.");
  if (sess.role === "provider") showPage("provider-dashboard");
  if (sess.role === "client") showPage("client-dashboard");
  if (sess.role === "admin") showPage("admin-page");
}

/* PROVIDER SIGNUP SERVICES */
function addProviderService() {
  const category = byId("provider-category")?.value;
  const service = byId("provider-service")?.value;
  if (!category || !service) return;

  const exists = providerSelectedServices.some(s => s.category === category && s.service === service);
  if (exists) return alert("Already added that service.");

  providerSelectedServices.push({ category, service });
  renderProviderServicesList();
}
function removeProviderService(index) {
  providerSelectedServices.splice(index, 1);
  renderProviderServicesList();
}
function renderProviderServicesList() {
  const wrap = byId("provider-services-list");
  if (!wrap) return;
  wrap.innerHTML = "";

  if (providerSelectedServices.length === 0) {
    wrap.innerHTML = `<p class="hint">No services added yet. Pick a category & service, then click “Add”.</p>`;
    return;
  }

  providerSelectedServices.forEach((s, idx) => {
    const chip = document.createElement("div");
    chip.className = "chip";
    chip.innerHTML = `
      <span>${escapeHTML(s.category)} — <b>${escapeHTML(s.service)}</b></span>
      <button class="chip-x" onclick="removeProviderService(${idx})" title="Remove">×</button>
    `;
    wrap.appendChild(chip);
  });
}

/* SEARCH */
function isBlocked(providerId) {
  const sess = getSession();
  if (!sess) return false;
  return blocks.some(b => b.blockerId === sess.id && b.targetProviderId === providerId);
}

function searchService() {
  const keyword = val("search-input").toLowerCase();
  const cityFilter = val("city-filter").toLowerCase();
  const category = byId("client-category").value;
  const service = byId("client-service").value;

  const resultsDiv = byId("results-list");
  resultsDiv.innerHTML = "";

  if (!keyword && !cityFilter && !category && !service) {
    resultsDiv.innerHTML = `<p style="margin-top:20px;">Type a keyword or choose a category/service/city filter.</p>`;
    return;
  }

  const matches = providers.filter(p => {
    if (isBlocked(p.id)) return false;

    const prof = p.profile || {};
    const matchesCity = !cityFilter || (prof.city || "").toLowerCase().includes(cityFilter);

    const matchesService = (p.services || []).some(s => {
      const catOk = !category || s.category === category;
      const svcOk = !service || s.service === service;

      const keywordOk =
        !keyword ||
        (prof.name || "").toLowerCase().includes(keyword) ||
        (s.category || "").toLowerCase().includes(keyword) ||
        (s.service || "").toLowerCase().includes(keyword);

      return catOk && svcOk && keywordOk;
    });

    return matchesCity && matchesService;
  });

  if (matches.length === 0) {
    resultsDiv.innerHTML = `<p style="margin-top:20px;">No matching pros found. Try another filter.</p>`;
    return;
  }

  matches.sort((a,b) => (b.featured === true) - (a.featured === true));
  matches.forEach(p => resultsDiv.appendChild(createProviderCard(p)));
}

function isReviewHidden(r) { return (r.flags || 0) >= REVIEW_FLAG_THRESHOLD; }

function providerAvgText(providerId) {
  const visibleReviews = reviews.filter(r => r.providerId === providerId && !isReviewHidden(r));
  const avg = calcAverage(visibleReviews);
  return avg ? `${avg.toFixed(1)} / 5` : "No reviews yet";
}

function createProviderCard(provider) {
  const card = document.createElement("div");
  card.className = "card result-card";

  const prof = provider.profile || {};
  const avgText = providerAvgText(provider.id);

  const servicesHtml = (provider.services || []).slice(0, 6)
    .map(s => `<li><b>${escapeHTML(s.service)}</b> <span class="muted">(${escapeHTML(s.category)})</span></li>`)
    .join("");

  const more = (provider.services || []).length - 6;
  const moreLine = more > 0 ? `<li class="muted">+ ${more} more…</li>` : "";

  const price = provider.pricing?.amount
    ? `${provider.pricing.amount} ${provider.pricing.currency || "PHP"} (${provider.pricing.type})`
    : "Price not set";

  const badges = [
    provider.verified ? "✅ Verified" : "",
    provider.featured ? "⭐ Featured" : "",
    provider.subscription?.plan && provider.subscription.plan !== "Free" ? `💎 ${provider.subscription.plan}` : ""
  ].filter(Boolean).join(" • ");

  card.innerHTML = `
    <div class="result-inner">
      <h3 class="result-name">${escapeHTML(prof.name || "Provider")}</h3>
      <p class="result-meta">
        📍 ${escapeHTML(prof.city || "")} •
        📅 ${escapeHTML(formatDate(prof.date))} •
        ⏰ ${escapeHTML(prof.time || "")}
      </p>
      ${badges ? `<p class="muted" style="margin:0 0 10px;">${escapeHTML(badges)}</p>` : ""}

      <div class="rating-pill">⭐ ${escapeHTML(avgText)}</div>
      <p class="muted" style="margin:0 0 10px;">
        💰 ${escapeHTML(price)} • 📍 Radius: ${escapeHTML(String(provider.serviceRadiusKm || 10))} km
      </p>

      <div class="service-box">
        <p class="service-title">Services:</p>
        <ul class="service-list">${servicesHtml}${moreLine}</ul>
      </div>

      <div class="actions">
        <button class="primary-btn" onclick="openBooking('${provider.id}')">Book this Pro</button>
        <div class="action-row">
          <button class="action-btn" onclick="openPublicProfile('${provider.id}')">👤 Profile</button>
          <button class="action-btn" onclick="openReviewForProvider('${provider.id}')">✍️ Review</button>
          <button class="action-btn" onclick="openReportModal('${provider.id}')">🚩 Report/Block</button>
        </div>
      </div>
    </div>
  `;
  return card;
}

/* BOOKING */
function providerIsUnavailable(providerId, date) {
  return availability.some(a => a.providerId === providerId && a.date === date);
}

function openBooking(providerId) {
  bookingDraft.providerId = providerId;
  const sess = getSession();
  if (!sess || sess.role !== "client") {
    redirectAfterAuth = "booking-page";
    showOnly("client-auth");
    return;
  }
  loadBookingPage(providerId);
  showPage("booking-page");
}

function loadBookingPage(providerId) {
  const provider = providers.find(p => p.id === providerId);
  if (!provider) return alert("Provider not found.");

  const prof = provider.profile || {};
  byId("booking-provider-line").textContent = `Provider: ${prof.name || "Provider"} (${prof.city || ""})`;

  const sel = byId("booking-service");
  sel.innerHTML = "";
  (provider.services || []).forEach(s => {
    const opt = document.createElement("option");
    opt.value = s.service;
    opt.textContent = `${s.service} — ${s.category}`;
    sel.appendChild(opt);
  });

  byId("booking-date").value = prof.date || "";
  byId("booking-time").value = prof.time || "";
  byId("booking-address").value = "";
  byId("booking-notes").value = "";
  byId("booking-photo").value = "";
}

async function submitBooking() {
  const sess = getSession();
  if (!sess || sess.role !== "client") return alert("Please sign in as a client.");

  const providerId = bookingDraft.providerId;
  const provider = providers.find(p => p.id === providerId);
  if (!provider) return alert("Provider not found.");

  const client = clients.find(c => c.id === sess.id);
  if (!client) return alert("Client not found.");

  const service = byId("booking-service").value;
  const date = byId("booking-date").value;
  const time = val("booking-time");
  const address = val("booking-address");
  const notes = val("booking-notes");

  if (!service || !date || !time) return alert("Please fill service, date, and time.");
  if (providerIsUnavailable(providerId, date)) return alert("Provider is unavailable on this date.");

  const photoFile = byId("booking-photo")?.files?.[0];
  const photoDataUrl = await fileToDataUrl(photoFile);

  const booking = {
    id: makeId(),
    providerId,
    providerName: provider.profile?.name || "",
    clientId: client.id,
    clientName: client.name,
    service,
    date,
    time,
    address,
    notes,
    photo: photoDataUrl || "",
    status: "Pending",
    createdAt: Date.now()
  };

  bookings.push(booking);
  saveArray(K.bookings, bookings);

  if (!chats.some(t => t.bookingId === booking.id)) {
    chats.push({ bookingId: booking.id, messages: [] });
    saveArray(K.chats, chats);
  }

  updateBell();
  alert("Booking request sent! Please wait for provider confirmation.");
  showPage("client-dashboard");
}

/* CLIENT DASHBOARD */
function clientSetTab(tab) {
  const btnB = byId("clientTabBookings");
  const btnC = byId("clientTabChat");
  const tabB = byId("client-tab-bookings");
  const tabC = byId("client-tab-chat");

  if (tab === "bookings") {
    btnB?.classList.add("tab-active");
    btnC?.classList.remove("tab-active");
    tabB?.classList.remove("hidden");
    tabC?.classList.add("hidden");
  } else {
    btnB?.classList.remove("tab-active");
    btnC?.classList.add("tab-active");
    tabB?.classList.add("hidden");
    tabC?.classList.remove("hidden");
    renderClientChatBookingList();
    renderChatThreadClient();
  }
}

function renderClientDashboard() {
  const sess = getSession();
  const wrap = byId("client-bookings");
  if (!wrap) return;
  wrap.innerHTML = "";

  if (!sess || sess.role !== "client") {
    wrap.innerHTML = `<p class="muted">Please sign in.</p>`;
    return;
  }

  const my = bookings.filter(b => b.clientId === sess.id).sort((a,b) => b.createdAt - a.createdAt);
  if (my.length === 0) {
    wrap.innerHTML = `<p class="muted">No bookings yet.</p>`;
    return;
  }

  my.forEach(b => {
    const item = document.createElement("div");
    item.className = "card soft";

    let actions = "";
    if (b.status === "Pending") actions += `<button class="action-btn" onclick="clientCancelBooking('${b.id}')">Cancel</button>`;
    if (b.status === "Completed") actions += `<button class="action-btn" onclick="clientConfirmCompleted('${b.id}')">Confirm Completed</button>`;
    actions += `<button class="action-btn" onclick="clientOpenChat('${b.id}')">Chat</button>`;
    actions = `<div class="action-row">${actions}</div>`;

    item.innerHTML = `
      <h3>${escapeHTML(b.service)}</h3>
      <p class="muted">Provider: ${escapeHTML(b.providerName)}</p>
      <p class="muted">📅 ${escapeHTML(formatDate(b.date))} • ⏰ ${escapeHTML(b.time)}</p>
      <p>Status: <b>${escapeHTML(b.status)}</b></p>
      ${actions}
    `;
    wrap.appendChild(item);
  });
}

function clientCancelBooking(bookingId) {
  const sess = getSession();
  if (!sess || sess.role !== "client") return;

  const b = bookings.find(x => x.id === bookingId);
  if (!b || b.clientId !== sess.id) return;

  if (b.status !== "Pending") return alert("You can only cancel pending bookings.");
  b.status = "Cancelled";

  saveArray(K.bookings, bookings);
  updateBell();
  renderClientDashboard();
}

function clientConfirmCompleted(bookingId) {
  const sess = getSession();
  if (!sess || sess.role !== "client") return;

  const b = bookings.find(x => x.id === bookingId);
  if (!b || b.clientId !== sess.id) return;

  if (b.status !== "Completed") return alert("Not ready for confirmation.");
  b.status = "Closed";

  saveArray(K.bookings, bookings);
  updateBell();
  renderClientDashboard();
}

/* PROVIDER DASHBOARD */
function providerSetTab(tab) {
  const tabs = ["bookings","profile","availability","chat"];
  tabs.forEach(t => {
    byId(`provider-tab-${t}`)?.classList.add("hidden");
    byId(`tab${t.charAt(0).toUpperCase()+t.slice(1)}`)?.classList.remove("tab-active");
  });

  byId(`provider-tab-${tab}`)?.classList.remove("hidden");
  byId(`tab${tab.charAt(0).toUpperCase()+tab.slice(1)}`)?.classList.add("tab-active");

  if (tab === "availability") renderProviderAvailability();
  if (tab === "chat") { renderProviderChatBookingList(); renderChatThreadProvider(); }
}

function currentProvider() {
  const sess = getSession();
  if (!sess || sess.role !== "provider") return null;
  return providers.find(p => p.id === sess.id) || null;
}

function renderProviderDashboard() {
  const sess = getSession();
  const wrap = byId("provider-bookings");
  if (!wrap) return;
  wrap.innerHTML = "";

  if (!sess || sess.role !== "provider") {
    wrap.innerHTML = `<p class="muted">Please sign in as a provider.</p>`;
    return;
  }

  const my = bookings.filter(b => b.providerId === sess.id).sort((a,b) => b.createdAt - a.createdAt);
  if (my.length === 0) {
    wrap.innerHTML = `<p class="muted">No booking requests yet.</p>`;
    return;
  }

  my.forEach(b => {
    const item = document.createElement("div");
    item.className = "card soft";

    item.innerHTML = `
      <h3>${escapeHTML(b.service)}</h3>
      <p class="muted">Client: ${escapeHTML(b.clientName)}</p>
      <p class="muted">📅 ${escapeHTML(formatDate(b.date))} • ⏰ ${escapeHTML(b.time)}</p>
      ${b.address ? `<p class="muted">📍 ${escapeHTML(b.address)}</p>` : ""}
      ${b.notes ? `<p class="muted">📝 ${escapeHTML(b.notes)}</p>` : ""}
      ${b.photo ? `<img src="${b.photo}" alt="Booking photo" class="booking-photo" />` : ""}
      <p>Status: <b>${escapeHTML(b.status)}</b></p>
      <div class="action-row">${providerBookingControls(b)}</div>
    `;
    wrap.appendChild(item);
  });

  updateBell();
}

function providerBookingControls(b) {
  if (b.status === "Pending") {
    return `
      <button class="action-btn" onclick="updateBookingStatus('${b.id}','Accepted')">Accept</button>
      <button class="action-btn" onclick="updateBookingStatus('${b.id}','Rejected')">Reject</button>
      <button class="action-btn" onclick="providerOpenChat('${b.id}')">Chat</button>
      <span class="muted tiny">Respond ASAP</span>
    `;
  }
  if (b.status === "Accepted") {
    return `
      <button class="action-btn" onclick="updateBookingStatus('${b.id}','Ongoing')">Mark Ongoing</button>
      <button class="action-btn" onclick="providerOpenChat('${b.id}')">Chat</button>
      <span class="muted tiny">Client will confirm later</span>
    `;
  }
  if (b.status === "Ongoing") {
    return `
      <button class="action-btn" onclick="updateBookingStatus('${b.id}','Completed')">Mark Completed</button>
      <button class="action-btn" onclick="providerOpenChat('${b.id}')">Chat</button>
      <span class="muted tiny">Client confirms completion</span>
    `;
  }
  return `
    <button class="action-btn" onclick="providerOpenChat('${b.id}')">Chat</button>
    <span class="muted tiny">No actions</span>
  `;
}

function updateBookingStatus(bookingId, status) {
  const sess = getSession();
  if (!sess || sess.role !== "provider") return alert("Provider login required.");

  const b = bookings.find(x => x.id === bookingId);
  if (!b) return;
  if (b.providerId !== sess.id) return alert("Not allowed.");
  if (["Cancelled","Closed"].includes(b.status)) return alert("This booking is already finished.");

  b.status = status;
  saveArray(K.bookings, bookings);

  updateBell();
  renderProviderDashboard();
}

/* PROVIDER PROFILE */
function providerLoadProfileForm() {
  const p = currentProvider();
  if (!p) return;

  byId("pro-edit-name").value = p.profile?.name || "";
  byId("pro-edit-city").value = p.profile?.city || "";
  byId("pro-edit-date").value = p.profile?.date || "";
  byId("pro-edit-time").value = p.profile?.time || "";
  byId("pro-edit-phone").value = p.profile?.phone || "";
  byId("pro-edit-messenger").value = p.profile?.messenger || "";

  byId("pro-edit-price-type").value = p.pricing?.type || "Fixed";
  byId("pro-edit-price-amount").value = String(p.pricing?.amount ?? "");
  byId("pro-edit-radius").value = String(p.serviceRadiusKm ?? 10);

  byId("plan-status").textContent =
    `Plan: ${p.subscription?.plan || "Free"} • Featured: ${p.featured ? "Yes" : "No"} • Verified: ${p.verified ? "Yes" : "No"}`;

  byId("verify-status").textContent =
    p.verified ? "✅ Verified (approved by admin)" : "Not verified yet";

  renderProviderProfileServices();
}

function providerSaveProfile() {
  const p = currentProvider();
  if (!p) return;

  p.profile.name = val("pro-edit-name");
  p.profile.city = val("pro-edit-city");
  p.profile.date = byId("pro-edit-date").value;
  p.profile.time = val("pro-edit-time");
  p.profile.phone = val("pro-edit-phone");
  p.profile.messenger = val("pro-edit-messenger");

  p.pricing.type = byId("pro-edit-price-type").value;
  p.pricing.amount = Number(byId("pro-edit-price-amount").value || 0);
  p.serviceRadiusKm = Number(byId("pro-edit-radius").value || 10);

  saveArray(K.providers, providers);
  alert("Profile saved.");
  providerLoadProfileForm();
}

function providerAddServiceFromProfile() {
  const p = currentProvider();
  if (!p) return;

  const category = byId("pro-edit-category").value;
  const service = byId("pro-edit-service").value;

  const exists = (p.services || []).some(s => s.category === category && s.service === service);
  if (exists) return alert("Service already added.");

  p.services.push({ category, service });
  saveArray(K.providers, providers);
  renderProviderProfileServices();
}

function providerRemoveService(idx) {
  const p = currentProvider();
  if (!p) return;

  p.services.splice(idx, 1);
  saveArray(K.providers, providers);
  renderProviderProfileServices();
}

function renderProviderProfileServices() {
  const p = currentProvider();
  if (!p) return;

  const wrap = byId("pro-edit-services-list");
  wrap.innerHTML = "";

  if (!p.services || p.services.length === 0) {
    wrap.innerHTML = `<p class="hint">No services yet.</p>`;
    return;
  }

  p.services.forEach((s, idx) => {
    const chip = document.createElement("div");
    chip.className = "chip";
    chip.innerHTML = `
      <span>${escapeHTML(s.category)} — <b>${escapeHTML(s.service)}</b></span>
      <button class="chip-x" onclick="providerRemoveService(${idx})" title="Remove">×</button>
    `;
    wrap.appendChild(chip);
  });
}

async function providerChangePassword() {
  const p = currentProvider();
  if (!p) return;

  const oldPass = val("pro-old-pass");
  const newPass = val("pro-new-pass");
  const newPass2 = val("pro-new-pass2");

  if (!oldPass || !newPass || !newPass2) return alert("Fill all password fields.");
  if (newPass !== newPass2) return alert("New passwords do not match.");

  const oldHash = await hashPassword(oldPass);
  if (oldHash !== p.passHash) return alert("Old password is wrong.");

  p.passHash = await hashPassword(newPass);
  saveArray(K.providers, providers);

  byId("pro-old-pass").value = "";
  byId("pro-new-pass").value = "";
  byId("pro-new-pass2").value = "";
  alert("Password updated.");
}

/* PROVIDER VERIFICATION */
async function providerRequestVerification() {
  const p = currentProvider();
  if (!p) return;

  const file = byId("verify-file")?.files?.[0];
  if (!file) return alert("Please upload an ID/selfie image for verification.");

  const dataUrl = await fileToDataUrl(file);

  verifyRequests.push({
    id: makeId(),
    providerId: p.id,
    providerName: p.profile?.name || "Provider",
    image: dataUrl,
    status: "Pending",
    createdAt: Date.now()
  });
  saveArray(K.verifyRequests, verifyRequests);

  updateBell();
  alert("Verification request submitted. Admin will approve (demo).");
}

/* AVAILABILITY */
function providerAddUnavailable() {
  const p = currentProvider();
  if (!p) return;

  const date = byId("avail-date").value;
  const note = val("avail-note");
  if (!date) return alert("Choose a date.");

  if (availability.some(a => a.providerId === p.id && a.date === date)) {
    return alert("That date is already blocked.");
  }

  availability.push({ id: makeId(), providerId: p.id, date, note, createdAt: Date.now() });
  saveArray(K.availability, availability);

  byId("avail-date").value = "";
  byId("avail-note").value = "";
  renderProviderAvailability();
}

function providerRemoveUnavailable(id) {
  const p = currentProvider();
  if (!p) return;
  availability = availability.filter(a => !(a.id === id && a.providerId === p.id));
  saveArray(K.availability, availability);
  renderProviderAvailability();
}

function renderProviderAvailability() {
  const p = currentProvider();
  const wrap = byId("avail-list");
  if (!wrap) return;
  wrap.innerHTML = "";

  if (!p) return;

  const mine = availability
    .filter(a => a.providerId === p.id)
    .sort((a,b) => (a.date > b.date ? 1 : -1));

  if (mine.length === 0) {
    wrap.innerHTML = `<p class="muted">No blocked dates yet.</p>`;
    return;
  }

  mine.forEach(a => {
    const div = document.createElement("div");
    div.className = "card soft";
    div.innerHTML = `
      <h3>${escapeHTML(formatDate(a.date))}</h3>
      <p class="muted">${escapeHTML(a.note || "Unavailable")}</p>
      <div class="action-row">
        <button class="action-btn" onclick="providerRemoveUnavailable('${a.id}')">Remove</button>
      </div>
    `;
    wrap.appendChild(div);
  });
}

/* PUBLIC PROFILE */
function openPublicProfile(providerId) {
  location.hash = `#provider=${encodeURIComponent(providerId)}`;
  renderPublicProfile(providerId);
  showPage("provider-public");
}

function renderPublicProfile(providerId) {
  const wrap = byId("public-profile-view");
  const p = providers.find(x => x.id === providerId);
  if (!p) {
    wrap.innerHTML = `<p class="muted">Provider not found.</p>`;
    return;
  }

  const prof = p.profile || {};
  const avgText = providerAvgText(p.id);
  const price = p.pricing?.amount ? `${p.pricing.amount} ${p.pricing.currency || "PHP"} (${p.pricing.type})` : "Price not set";
  const badges = [
    p.verified ? "✅ Verified" : "",
    p.featured ? "⭐ Featured" : "",
    p.subscription?.plan && p.subscription.plan !== "Free" ? `💎 ${p.subscription.plan}` : ""
  ].filter(Boolean).join(" • ");

  const servicesHtml = (p.services || [])
    .map(s => `<li><b>${escapeHTML(s.service)}</b> <span class="muted">(${escapeHTML(s.category)})</span></li>`)
    .join("");

  wrap.innerHTML = `
    <h2>${escapeHTML(prof.name || "Provider")}</h2>
    <p class="muted">📍 ${escapeHTML(prof.city || "")}</p>
    <p class="muted">📅 ${escapeHTML(formatDate(prof.date))} • ⏰ ${escapeHTML(prof.time || "")}</p>
    ${badges ? `<p class="muted">${escapeHTML(badges)}</p>` : ""}
    <div class="rating-pill">⭐ ${escapeHTML(avgText)}</div>
    <p class="muted">💰 ${escapeHTML(price)} • Radius: ${escapeHTML(String(p.serviceRadiusKm || 10))} km</p>

    <div class="card soft" style="margin-top:12px;">
      <h3>Services</h3>
      <ul class="service-list">${servicesHtml}</ul>
    </div>
  `;
}

function setupHashRoutes() {
  window.addEventListener("hashchange", () => {
    const m = location.hash.match(/#provider=([^&]+)/);
    if (m) {
      const id = decodeURIComponent(m[1]);
      renderPublicProfile(id);
      showPage("provider-public");
    }
  });
}

/* REPORT / BLOCK */
function openReportModal(providerId) {
  reportTargetProviderId = providerId;
  const p = providers.find(x => x.id === providerId);
  byId("reportTargetLine").textContent = `Target: ${p?.profile?.name || "Provider"}`;
  byId("reportDetails").value = "";
  byId("reportModal").classList.remove("hidden");
}
function closeReportModal() {
  reportTargetProviderId = null;
  byId("reportModal").classList.add("hidden");
}
function submitReport() {
  const sess = getSession();
  if (!sess) return alert("Please sign in first.");
  if (!reportTargetProviderId) return;

  const reason = byId("reportReason").value;
  const details = byId("reportDetails").value.trim();

  reports.push({
    id: makeId(),
    reporterId: sess.id,
    targetProviderId: reportTargetProviderId,
    reason,
    details,
    createdAt: Date.now()
  });
  saveArray(K.reports, reports);

  alert("Report submitted.");
  closeReportModal();
}
function blockTarget() {
  const sess = getSession();
  if (!sess) return alert("Please sign in first.");
  if (!reportTargetProviderId) return;

  if (!blocks.some(b => b.blockerId === sess.id && b.targetProviderId === reportTargetProviderId)) {
    blocks.push({ id: makeId(), blockerId: sess.id, targetProviderId: reportTargetProviderId, createdAt: Date.now() });
    saveArray(K.blocks, blocks);
  }

  alert("Provider blocked. They won’t appear in search.");
  closeReportModal();
  if (!byId("client-search")?.classList.contains("hidden")) searchService();
}

/* REVIEWS */
function populateReviewProviders() {
  const sel = byId("review-provider");
  if (!sel) return;

  sel.innerHTML = "";
  if (providers.length === 0) {
    const opt = document.createElement("option");
    opt.value = "";
    opt.textContent = "No providers yet";
    sel.appendChild(opt);
    return;
  }

  providers.forEach(p => {
    const opt = document.createElement("option");
    opt.value = p.id;
    opt.textContent = `${p.profile?.name || "Provider"} (${p.profile?.city || ""})`;
    sel.appendChild(opt);
  });
}

function openReviewForProvider(providerId) {
  showPage("reviews-page");
  byId("review-provider").value = providerId;
  byId("review-text").focus();
}

function submitReview() {
  const providerId = byId("review-provider").value;
  const rating = Number(byId("review-rating").value);
  const name = val("review-name") || "Anonymous";
  const text = val("review-text");

  if (!providerId) return alert("Select a provider.");
  if (!text) return alert("Write a review.");
  if (containsProfanity(text)) return alert("Please remove profanity from your review.");

  const provider = providers.find(p => p.id === providerId);
  if (!provider) return alert("Provider not found.");

  reviews.push({
    id: makeId(),
    providerId,
    providerName: provider.profile?.name || "Provider",
    rating,
    name,
    text,
    flags: 0,
    createdAt: Date.now()
  });

  saveArray(K.reviews, reviews);
  renderReviewsList();

  byId("review-name").value = "";
  byId("review-text").value = "";
  byId("review-rating").value = "5";

  alert("Thanks! Review submitted.");
}

function flagReview(reviewId) {
  const r = reviews.find(x => x.id === reviewId);
  if (!r) return;
  r.flags = (r.flags || 0) + 1;
  saveArray(K.reviews, reviews);
  renderReviewsList();
}

function renderReviewsList() {
  const wrap = byId("reviews-list");
  if (!wrap) return;
  wrap.innerHTML = "";

  if (reviews.length === 0) {
    wrap.innerHTML = `<p class="muted">No reviews yet.</p>`;
    return;
  }

  const sorted = reviews.slice().sort((a,b) => b.createdAt - a.createdAt).slice(0, 20);
  sorted.forEach(r => {
    if (isReviewHidden(r)) return;

    const item = document.createElement("div");
    item.className = "review-item";
    const date = new Date(r.createdAt).toLocaleString();

    item.innerHTML = `
      <div class="review-provider">${escapeHTML(r.providerName)}</div>
      <div class="review-meta">★ ${r.rating} • by ${escapeHTML(r.name)} • ${escapeHTML(date)}</div>
      <div class="review-text">${escapeHTML(r.text)}</div>
      <div class="action-row" style="margin-top:10px;">
        <button class="action-btn" onclick="flagReview('${r.id}')">Flag</button>
      </div>
    `;
    wrap.appendChild(item);
  });
}

function resetReviews() {
  if (!confirm("Reset reviews?")) return;
  reviews = [];
  saveArray(K.reviews, reviews);
  renderReviewsList();
  alert("Reviews reset.");
}

/* CATEGORIES */
function buildCategoryGrid() {
  const grid = byId("category-grid");
  if (!grid) return;
  grid.innerHTML = "";

  Object.keys(SERVICE_CATALOG).forEach(cat => {
    const div = document.createElement("div");
    div.className = "category-card";
    div.innerHTML = `
      <h3>${escapeHTML(cat)}</h3>
      <p class="muted">${SERVICE_CATALOG[cat].length} services</p>
      <button class="primary-btn" onclick="selectCategory('${escapeQuotes(cat)}')">View Providers</button>
    `;
    grid.appendChild(div);
  });
}

function selectCategory(category) {
  byId("category-selected-title").textContent = category;
  const wrap = byId("category-selected-results");
  wrap.innerHTML = "";

  const matches = providers.filter(p => {
    if (isBlocked(p.id)) return false;
    return (p.services || []).some(s => s.category === category);
  });

  if (matches.length === 0) {
    wrap.innerHTML = `<p class="muted">No providers in this category yet.</p>`;
    return;
  }

  matches.sort((a,b) => (b.featured === true) - (a.featured === true));
  matches.forEach(p => wrap.appendChild(createProviderCard(p)));
}

/* CHAT */
function getThread(bookingId) {
  let thread = chats.find(t => t.bookingId === bookingId);
  if (!thread) {
    thread = { bookingId, messages: [] };
    chats.push(thread);
    saveArray(K.chats, chats);
  }
  return thread;
}
function addMessage(bookingId, senderRole, senderId, text) {
  const thread = getThread(bookingId);
  thread.messages.push({ id: makeId(), senderRole, senderId, text, createdAt: Date.now() });
  saveArray(K.chats, chats);
}
function renderThread(bookingId, containerId, meRole, meId) {
  const el = byId(containerId);
  if (!el) return;
  el.innerHTML = "";

  if (!bookingId) {
    el.innerHTML = `<p class="muted">Select a booking to view chat.</p>`;
    return;
  }

  const thread = getThread(bookingId);
  if (thread.messages.length === 0) {
    el.innerHTML = `<p class="muted">No messages yet.</p>`;
    return;
  }

  thread.messages.forEach(m => {
    const bubble = document.createElement("div");
    bubble.className = "chat-bubble " + ((m.senderRole === meRole && m.senderId === meId) ? "chat-me" : "chat-them");
    bubble.innerHTML = `
      <div class="muted tiny">${escapeHTML(m.senderRole)}</div>
      <div>${escapeHTML(m.text)}</div>
    `;
    el.appendChild(bubble);
  });

  el.scrollTop = el.scrollHeight;
}

function renderClientChatBookingList() {
  const sess = getSession();
  const list = byId("client-chat-booking-list");
  if (!list) return;
  list.innerHTML = "";
  if (!sess || sess.role !== "client") return;

  const my = bookings.filter(b => b.clientId === sess.id).sort((a,b) => b.createdAt - a.createdAt);
  if (my.length === 0) {
    list.innerHTML = `<p class="muted">No bookings yet.</p>`;
    return;
  }

  my.forEach(b => {
    const div = document.createElement("div");
    div.className = "chat-item";
    div.innerHTML = `
      <div><b>${escapeHTML(b.service)}</b></div>
      <div class="muted tiny">${escapeHTML(b.providerName)} • ${escapeHTML(b.status)}</div>
      <button class="action-btn" style="margin-top:10px;" onclick="clientOpenChat('${b.id}')">Open</button>
    `;
    list.appendChild(div);
  });
}

function clientOpenChat(bookingId) {
  activeChatBookingIdClient = bookingId;
  clientSetTab("chat");
  renderChatThreadClient();
}

function renderChatThreadClient() {
  const sess = getSession();
  if (!sess || sess.role !== "client") return;
  renderThread(activeChatBookingIdClient, "chat-thread", "client", sess.id);
}

function sendChatMessage() {
  const sess = getSession();
  if (!sess || sess.role !== "client") return alert("Client login required.");
  if (!activeChatBookingIdClient) return alert("Select a booking first.");

  const msg = val("chat-message");
  if (!msg) return;

  addMessage(activeChatBookingIdClient, "client", sess.id, msg);
  byId("chat-message").value = "";
  renderChatThreadClient();
}

function renderProviderChatBookingList() {
  const sess = getSession();
  const list = byId("provider-chat-booking-list");
  if (!list) return;
  list.innerHTML = "";
  if (!sess || sess.role !== "provider") return;

  const my = bookings.filter(b => b.providerId === sess.id).sort((a,b) => b.createdAt - a.createdAt);
  if (my.length === 0) {
    list.innerHTML = `<p class="muted">No bookings yet.</p>`;
    return;
  }

  my.forEach(b => {
    const div = document.createElement("div");
    div.className = "chat-item";
    div.innerHTML = `
      <div><b>${escapeHTML(b.service)}</b></div>
      <div class="muted tiny">${escapeHTML(b.clientName)} • ${escapeHTML(b.status)}</div>
      <button class="action-btn" style="margin-top:10px;" onclick="providerOpenChat('${b.id}')">Open</button>
    `;
    list.appendChild(div);
  });
}

function providerOpenChat(bookingId) {
  activeChatBookingIdProvider = bookingId;
  providerSetTab("chat");
  renderChatThreadProvider();
}

function renderChatThreadProvider() {
  const sess = getSession();
  if (!sess || sess.role !== "provider") return;
  renderThread(activeChatBookingIdProvider, "chat-thread-provider", "provider", sess.id);
}

function sendChatMessageProvider() {
  const sess = getSession();
  if (!sess || sess.role !== "provider") return alert("Provider login required.");
  if (!activeChatBookingIdProvider) return alert("Select a booking first.");

  const msg = val("chat-message-provider");
  if (!msg) return;

  addMessage(activeChatBookingIdProvider, "provider", sess.id, msg);
  byId("chat-message-provider").value = "";
  renderChatThreadProvider();
}

/* ADMIN */
function renderAdmin() {
  renderAdminVerifyList();
  renderAdminProviderList();
  renderAdminReports();
  updateBell();
}

function renderAdminVerifyList() {
  const wrap = byId("admin-verify-list");
  if (!wrap) return;
  wrap.innerHTML = "";

  const pending = verifyRequests.slice().sort((a,b) => b.createdAt - a.createdAt);
  if (pending.length === 0) {
    wrap.innerHTML = `<p class="muted">No verification requests.</p>`;
    return;
  }

  pending.forEach(v => {
    const div = document.createElement("div");
    div.className = "card soft";
    div.innerHTML = `
      <h3>${escapeHTML(v.providerName)}</h3>
      <p class="muted">Status: <b>${escapeHTML(v.status)}</b></p>
      ${v.image ? `<img src="${v.image}" alt="Verification upload" class="booking-photo" />` : ""}
      <div class="action-row">
        <button class="action-btn" onclick="adminSetVerify('${v.id}','Approved')">Approve</button>
        <button class="action-btn" onclick="adminSetVerify('${v.id}','Rejected')">Reject</button>
      </div>
    `;
    wrap.appendChild(div);
  });
}

function adminSetVerify(reqId, status) {
  const req = verifyRequests.find(r => r.id === reqId);
  if (!req) return;
  req.status = status;
  saveArray(K.verifyRequests, verifyRequests);

  if (status === "Approved") {
    const p = providers.find(x => x.id === req.providerId);
    if (p) {
      p.verified = true;
      saveArray(K.providers, providers);
    }
  }
  renderAdmin();
}

function renderAdminProviderList() {
  const wrap = byId("admin-provider-list");
  if (!wrap) return;
  wrap.innerHTML = "";

  if (providers.length === 0) {
    wrap.innerHTML = `<p class="muted">No providers.</p>`;
    return;
  }

  providers.slice().sort((a,b) => (b.createdAt - a.createdAt)).forEach(p => {
    const div = document.createElement("div");
    div.className = "card soft";
    div.innerHTML = `
      <h3>${escapeHTML(p.profile?.name || "Provider")}</h3>
      <p class="muted">Verified: ${p.verified ? "Yes" : "No"} • Featured: ${p.featured ? "Yes" : "No"} • Plan: ${escapeHTML(p.subscription?.plan || "Free")}</p>
      <div class="action-row">
        <button class="action-btn" onclick="adminToggleFeatured('${p.id}')">${p.featured ? "Unfeature" : "Feature"}</button>
        <button class="action-btn" onclick="adminSetPlan('${p.id}','Free')">Free</button>
        <button class="action-btn" onclick="adminSetPlan('${p.id}','Pro')">Pro</button>
        <button class="action-btn" onclick="adminSetPlan('${p.id}','Premium')">Premium</button>
      </div>
    `;
    wrap.appendChild(div);
  });
}

function adminToggleFeatured(providerId) {
  const p = providers.find(x => x.id === providerId);
  if (!p) return;
  p.featured = !p.featured;
  saveArray(K.providers, providers);
  renderAdminProviderList();
}

function adminSetPlan(providerId, plan) {
  const p = providers.find(x => x.id === providerId);
  if (!p) return;
  p.subscription = { plan, active:true };
  saveArray(K.providers, providers);
  renderAdminProviderList();
}

function renderAdminReports() {
  const wrap = byId("admin-report-list");
  if (!wrap) return;
  wrap.innerHTML = "";

  if (reports.length === 0) {
    wrap.innerHTML = `<p class="muted">No reports yet.</p>`;
    return;
  }

  reports.slice().sort((a,b) => b.createdAt - a.createdAt).slice(0, 20).forEach(r => {
    const target = providers.find(p => p.id === r.targetProviderId);
    const div = document.createElement("div");
    div.className = "card soft";
    div.innerHTML = `
      <h3>Report: ${escapeHTML(target?.profile?.name || "Provider")}</h3>
      <p class="muted">Reason: <b>${escapeHTML(r.reason)}</b></p>
      <p class="muted">${escapeHTML(r.details || "")}</p>
    `;
    wrap.appendChild(div);
  });
}

/* SEED DEMO */
async function seedDemo() {
  const demoClient = {
    id: makeId(),
    name: "Demo Client",
    email: "client@demo.com",
    passHash: await hashPassword("demo1234"),
    createdAt: Date.now()
  };
  clients.push(demoClient);
  saveArray(K.clients, clients);

  const demoProvider = {
    id: makeId(),
    email: "pro@demo.com",
    passHash: await hashPassword("demo1234"),
    profile: {
      name: "Demo Plumber",
      city: "Manila",
      date: new Date(Date.now()+86400000).toISOString().slice(0,10),
      time: "8am-5pm",
      phone: "",
      messenger: ""
    },
    services: [{ category: "HOUSE REPAIR", service: "Plumber" }],
    pricing: { type: "Fixed", amount: 500, currency: "PHP" },
    verified: true,
    featured: true,
    subscription: { plan: "Pro", active: true },
    serviceRadiusKm: 10,
    createdAt: Date.now()
  };
  providers.push(demoProvider);
  saveArray(K.providers, providers);
}

/* INIT */
document.addEventListener("DOMContentLoaded", async () => {
  applyTheme();
  setupMobileNav();
  setupAccessibleLogo();
  setupHashRoutes();

  // Seed once
  if (providers.length === 0 && clients.length === 0) {
    await seedDemo();
    providers = loadArray(K.providers);
    clients = loadArray(K.clients);
  }

  // dropdowns
  populateCategoryDropdown("provider-category");
  populateServiceDropdown("provider-category", "provider-service");
  byId("provider-category")?.addEventListener("change", () =>
    populateServiceDropdown("provider-category","provider-service")
  );

  populateCategoryDropdown("client-category", true);
  populateServiceDropdown("client-category", "client-service", true);
  byId("client-category")?.addEventListener("change", () =>
    populateServiceDropdown("client-category","client-service", true)
  );

  populateCategoryDropdown("pro-edit-category");
  populateServiceDropdown("pro-edit-category", "pro-edit-service");
  byId("pro-edit-category")?.addEventListener("change", () =>
    populateServiceDropdown("pro-edit-category","pro-edit-service")
  );

  buildCategoryGrid();
  renderProviderServicesList();
  populateReviewProviders();
  renderReviewsList();

  updateNav();
  updateBell();
  initRevealAnimations();

  if ("serviceWorker" in navigator) {
    navigator.serviceWorker.register("./sw.js").catch(()=>{});
  }
});
