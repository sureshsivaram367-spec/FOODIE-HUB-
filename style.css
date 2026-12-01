/* ============================================
   FoodieHub — script.js
   All frontend interactions, no backend needed
   ============================================ */

// ---------- Food data ----------
const FOOD_ITEMS = [
  {
    id: 1,
    name: "Classic Burger",
    price: 149,
    category: "burgers",
    desc: "Juicy grilled patty with cheese, lettuce and our secret sauce.",
    emoji: "🍔",
    color: "#ffe8cc",
    badge: "Bestseller",
  },
  {
    id: 2,
    name: "Margherita Pizza",
    price: 249,
    category: "pizza",
    desc: "Thin crust topped with fresh mozzarella, tomato and basil.",
    emoji: "🍕",
    color: "#ffe0e0",
    badge: "Popular",
  },
  {
    id: 3,
    name: "Chicken Biryani",
    price: 199,
    category: "indian",
    desc: "Fragrant basmati rice layered with spiced chicken and herbs.",
    emoji: "🍛",
    color: "#fff3d1",
    badge: "Bestseller",
  },
  {
    id: 4,
    name: "French Fries",
    price: 99,
    category: "snacks",
    desc: "Crispy golden fries sprinkled with rock salt. Served hot.",
    emoji: "🍟",
    color: "#fff0c2",
    badge: "",
  },
  {
    id: 5,
    name: "Chocolate Cake",
    price: 129,
    category: "desserts",
    desc: "Rich, moist chocolate sponge with a silky ganache topping.",
    emoji: "🍰",
    color: "#f3e2d9",
    badge: "",
  },
  {
    id: 6,
    name: "Fresh Lemonade",
    price: 69,
    category: "drinks",
    desc: "Chilled lemonade with mint leaves and a zesty twist.",
    emoji: "🥤",
    color: "#e2f7e9",
    badge: "",
  },
  {
    id: 7,
    name: "Cheese Sandwich",
    price: 119,
    category: "snacks",
    desc: "Toasted bread loaded with melted cheese and veggies.",
    emoji: "🥪",
    color: "#fff4d6",
    badge: "",
  },
  {
    id: 8,
    name: "Paneer Pizza",
    price: 279,
    category: "pizza",
    desc: "Tandoori paneer, capsicum and onion on a cheesy base.",
    emoji: "🍕",
    color: "#ffe9d6",
    badge: "Chef's Pick",
  },
];

const CATEGORIES = [
  { key: "burgers", label: "Burgers", emoji: "🍔", count: "2 items" },
  { key: "pizza", label: "Pizza", emoji: "🍕", count: "2 items" },
  { key: "indian", label: "Indian Food", emoji: "🍛", count: "1 item" },
  { key: "snacks", label: "Snacks", emoji: "🍟", count: "2 items" },
  { key: "desserts", label: "Desserts", emoji: "🍰", count: "1 item" },
  { key: "drinks", label: "Drinks", emoji: "🥤", count: "1 item" },
];

// ---------- State ----------
let cart = JSON.parse(localStorage.getItem("foodiehub-cart") || "[]");
let activeFilter = "all";
let searchTerm = "";

// ---------- Helpers ----------
const $ = (id) => document.getElementById(id);

const rupees = (n) => "₹" + n.toLocaleString("en-IN");

function saveCart() {
  localStorage.setItem("foodiehub-cart", JSON.stringify(cart));
}

function toast(message) {
  const el = $("toast");
  el.textContent = message;
  el.classList.add("show");
  clearTimeout(toast._timer);
  toast._timer = setTimeout(() => el.classList.remove("show"), 2200);
}

// ---------- Render: categories ----------
function renderCategories() {
  $("categoryGrid").innerHTML = CATEGORIES.map(
    (c) => `
      <div class="category-card" data-category="${c.key}">
        <span class="category-emoji">${c.emoji}</span>
        <h3>${c.label}</h3>
        <p>${c.count}</p>
      </div>`
  ).join("");

  document.querySelectorAll(".category-card").forEach((card) => {
    card.addEventListener("click", () => {
      setFilter(card.dataset.category);
      document.getElementById("menu").scrollIntoView({ behavior: "smooth" });
    });
  });
}

// ---------- Render: menu ----------
function getVisibleItems() {
  const term = searchTerm.trim().toLowerCase();
  return FOOD_ITEMS.filter((item) => {
    const matchesFilter = activeFilter === "all" || item.category === activeFilter;
    const matchesSearch =
      !term ||
      item.name.toLowerCase().includes(term) ||
      item.desc.toLowerCase().includes(term) ||
      item.category.includes(term);
    return matchesFilter && matchesSearch;
  });
}

function renderMenu() {
  const items = getVisibleItems();
  const grid = $("menuGrid");
  const emptyMsg = $("emptyMsg");

  emptyMsg.hidden = items.length > 0;
  grid.innerHTML = items
    .map(
      (item, i) => `
      <article class="menu-card" style="animation-delay:${i * 0.06}s">
        <div class="card-visual" style="background:${item.color}">
          ${item.badge ? `<span class="card-badge">${item.badge}</span>` : ""}
          <span class="card-emoji">${item.emoji}</span>
        </div>
        <div class="card-body">
          <h3>${item.name}</h3>
          <p class="desc">${item.desc}</p>
          <div class="card-foot">
            <span class="price">${rupees(item.price)}</span>
            <button class="add-btn" data-add="${item.id}">
              <span>+</span> Add
            </button>
          </div>
        </div>
      </article>`
    )
    .join("");

  grid.querySelectorAll("[data-add]").forEach((btn) => {
    btn.addEventListener("click", () => addToCart(Number(btn.dataset.add), btn));
  });
}

// ---------- Filters & search ----------
function setFilter(key) {
  activeFilter = key;
  document.querySelectorAll(".filter-btn").forEach((b) => {
    b.classList.toggle("active", b.dataset.filter === key);
  });
  renderMenu();
}

function initFilters() {
  document.querySelectorAll(".filter-btn").forEach((btn) => {
    btn.addEventListener("click", () => setFilter(btn.dataset.filter));
  });
}

function initSearch() {
  const input = $("searchInput");
  const searchBar = $("searchBar");

  $("searchToggle").addEventListener("click", () => {
    searchBar.classList.toggle("open");
    if (searchBar.classList.contains("open")) input.focus();
  });

  $("searchBtn").addEventListener("click", () => {
    searchTerm = input.value;
    renderMenu();
    closeMobileMenu();
    document.getElementById("menu").scrollIntoView({ behavior: "smooth" });
  });

  input.addEventListener("input", () => {
    searchTerm = input.value;
    renderMenu();
  });

  input.addEventListener("keydown", (e) => {
    if (e.key === "Enter") {
      e.preventDefault();
      closeMobileMenu();
      document.getElementById("menu").scrollIntoView({ behavior: "smooth" });
    }
  });
}

// ---------- Cart ----------
function addToCart(id, btn) {
  const item = FOOD_ITEMS.find((f) => f.id === id);
  const existing = cart.find((c) => c.id === id);

  if (existing) {
    existing.qty += 1;
  } else {
    cart.push({ id, name: item.name, price: item.price, emoji: item.emoji, color: item.color, qty: 1 });
  }

  saveCart();
  renderCart();
  bumpCartCount();
  toast(`${item.name} added to cart`);

  if (btn) {
    btn.classList.add("added");
    btn.innerHTML = "<span>✓</span> Added";
    setTimeout(() => {
      btn.classList.remove("added");
      btn.innerHTML = "<span>+</span> Add";
    }, 1200);
  }
}

function changeQty(id, delta) {
  const entry = cart.find((c) => c.id === id);
  if (!entry) return;
  entry.qty += delta;
  if (entry.qty <= 0) cart = cart.filter((c) => c.id !== id);
  saveCart();
  renderCart();
}

function removeItem(id) {
  cart = cart.filter((c) => c.id !== id);
  saveCart();
  renderCart();
}

function cartTotalQty() {
  return cart.reduce((sum, c) => sum + c.qty, 0);
}

function cartTotalPrice() {
  return cart.reduce((sum, c) => sum + c.qty * c.price, 0);
}

function bumpCartCount() {
  const el = $("cartCount");
  el.classList.remove("bump");
  void el.offsetWidth; // restart animation
  el.classList.add("bump");
}

function renderCart() {
  const count = cartTotalQty();
  $("cartCount").textContent = count;
  $("cartHeadCount").textContent = count ? `(${count} item${count > 1 ? "s" : ""})` : "";

  const hasItems = cart.length > 0;
  $("cartEmpty").classList.toggle("show", !hasItems);
  $("cartFoot").classList.toggle("show", hasItems);

  $("cartItems").innerHTML = cart
    .map(
      (c) => `
      <div class="cart-item">
        <div class="cart-item-emoji" style="background:${c.color}">${c.emoji}</div>
        <div class="cart-item-info">
          <h4>${c.name}</h4>
          <span class="item-price">${rupees(c.price)} each</span>
          <div class="qty-controls">
            <button class="qty-btn" data-dec="${c.id}" aria-label="Decrease quantity">−</button>
            <span class="qty-val">${c.qty}</span>
            <button class="qty-btn" data-inc="${c.id}" aria-label="Increase quantity">+</button>
          </div>
        </div>
        <button class="remove-btn" data-remove="${c.id}">Remove</button>
      </div>`
    )
    .join("");

  $("cartTotal").textContent = rupees(cartTotalPrice());

  $("cartItems").querySelectorAll("[data-inc]").forEach((b) =>
    b.addEventListener("click", () => changeQty(Number(b.dataset.inc), 1))
  );
  $("cartItems").querySelectorAll("[data-dec]").forEach((b) =>
    b.addEventListener("click", () => changeQty(Number(b.dataset.dec), -1))
  );
  $("cartItems").querySelectorAll("[data-remove]").forEach((b) =>
    b.addEventListener("click", () => removeItem(Number(b.dataset.remove)))
  );
}

// ---------- Cart sidebar open/close ----------
function openCart() {
  $("cartSidebar").classList.add("open");
  $("cartOverlay").classList.add("open");
  document.body.style.overflow = "hidden";
}

function closeCart() {
  $("cartSidebar").classList.remove("open");
  $("cartOverlay").classList.remove("open");
  document.body.style.overflow = "";
}

function initCartUI() {
  $("cartToggle").addEventListener("click", openCart);
  $("cartClose").addEventListener("click", closeCart);
  $("cartOverlay").addEventListener("click", closeCart);
  $("cartEmptyBtn").addEventListener("click", closeCart);
  $("checkoutBtn").addEventListener("click", openCheckout);
}

// ---------- Checkout ----------
function openCheckout() {
  if (cart.length === 0) {
    toast("Your cart is empty — add something tasty first!");
    return;
  }
  closeCart();
  renderOrderSummary();
  $("checkoutOverlay").classList.add("open");
  document.body.style.overflow = "hidden";
}

function closeCheckout() {
  $("checkoutOverlay").classList.remove("open");
  document.body.style.overflow = "";
  // reset back to the form view for next time
  setTimeout(() => {
    $("checkoutConfirm").hidden = true;
    $("checkoutForm").hidden = false;
    $("orderForm").reset();
  }, 300);
}

function renderOrderSummary() {
  $("orderSummary").innerHTML = cart
    .map(
      (c) => `
      <div class="summary-row">
        <span>${c.emoji} ${c.name} × ${c.qty}</span>
        <strong>${rupees(c.price * c.qty)}</strong>
      </div>`
    )
    .join("");
  $("summaryTotal").textContent = rupees(cartTotalPrice());
}

function initCheckout() {
  $("checkoutClose").addEventListener("click", closeCheckout);
  $("checkoutOverlay").addEventListener("click", (e) => {
    if (e.target === $("checkoutOverlay")) closeCheckout();
  });
  $("confirmDone").addEventListener("click", closeCheckout);

  $("orderForm").addEventListener("submit", (e) => {
    e.preventDefault();

    const name = $("custName");
    const phone = $("custPhone");
    const address = $("custAddress");

    const phoneDigits = phone.value.replace(/\D/g, "");
    const valid =
      name.value.trim().length >= 2 &&
      phoneDigits.length >= 10 &&
      address.value.trim().length >= 8;

    [name, phone, address].forEach((f) => f.classList.toggle("invalid", !f.value.trim()));

    if (!valid) {
      $("formError").hidden = false;
      return;
    }
    $("formError").hidden = true;

    // Demo confirmation
    $("confirmName").textContent = name.value.trim().split(" ")[0];
    $("confirmId").textContent = "#FH" + Math.floor(1000 + Math.random() * 9000);

    cart = [];
    saveCart();
    renderCart();

    $("checkoutForm").hidden = true;
    $("checkoutConfirm").hidden = false;
  });
}

// ---------- Navbar / mobile menu / scroll ----------
function closeMobileMenu() {
  $("mobileMenu").classList.remove("open");
  $("hamburger").classList.remove("open");
}

function initNav() {
  const navbar = $("navbar");
  const sections = ["home", "menu", "about", "contact"];

  $("hamburger").addEventListener("click", () => {
    $("mobileMenu").classList.toggle("open");
    $("hamburger").classList.toggle("open");
  });

  document.querySelectorAll(".mobile-link").forEach((link) => {
    link.addEventListener("click", closeMobileMenu);
  });

  window.addEventListener("scroll", () => {
    navbar.classList.toggle("scrolled", window.scrollY > 10);

    // highlight active nav link
    let current = "home";
    sections.forEach((id) => {
      const sec = document.getElementById(id);
      if (sec && window.scrollY >= sec.offsetTop - 120) current = id;
    });
    document.querySelectorAll(".nav-link").forEach((link) => {
      link.classList.toggle("active", link.getAttribute("href") === "#" + current);
    });
  });
}

// ---------- Scroll reveal animation ----------
function initReveal() {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add("visible");
          observer.unobserve(entry.target);
        }
      });
    },
    { threshold: 0.12 }
  );

  document
    .querySelectorAll(".section-head, .category-card, .menu-card, .about-card, .about-text, .contact-card")
    .forEach((el) => el.classList.add("reveal"));

  document.querySelectorAll(".reveal").forEach((el) => observer.observe(el));
}

// ---------- Init ----------
document.addEventListener("DOMContentLoaded", () => {
  renderCategories();
  renderMenu();
  renderCart();
  initFilters();
  initSearch();
  initCartUI();
  initCheckout();
  initNav();
  initReveal();
});