<!-- Save as index.html and open in a browser -->
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Simple Car Shop</title>
  <style>
    /* Basic reset */
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial; line-height: 1.4; color:#222; background: #f5f7fb; padding: 20px; }

    header { display:flex; align-items:center; justify-content:space-between; gap:16px; margin-bottom:18px; }
    .brand { display:flex; gap:12px; align-items:center; }
    .logo { width:48px; height:48px; border-radius:8px; background:linear-gradient(135deg,#0ea5a4,#0369a1); display:flex; align-items:center; justify-content:center; color:white; font-weight:700; font-size:18px; }
    header h1 { font-size:20px; }

    .controls { display:flex; gap:10px; align-items:center; }
    input[type="search"] { padding:8px 12px; border-radius:8px; border:1px solid #d1d5db; width:220px; }
    .cart { background:#111827; color:white; padding:8px 12px; border-radius:8px; display:flex; gap:8px; align-items:center; }

    main { max-width:1100px; margin:0 auto; }
    .hero { background:white; padding:18px; border-radius:12px; margin-bottom:16px; box-shadow:0 6px 18px rgba(12, 20, 32, 0.06); }
    .grid { display:grid; grid-template-columns: repeat(auto-fit,minmax(240px,1fr)); gap:14px; margin-top:14px; }

    .card { background:white; padding:12px; border-radius:10px; box-shadow:0 6px 10px rgba(10,10,10,0.04); display:flex; flex-direction:column; gap:10px; }
    .card img { width:100%; height:140px; object-fit:cover; border-radius:8px; background:#e6eef6; }
    .card h3 { font-size:16px; }
    .card .meta { color:#475569; font-size:13px; }
    .card .price { font-weight:700; color:#0f172a; font-size:15px; }
    .card .actions { margin-top:auto; display:flex; gap:8px; }
    button { cursor:pointer; border:0; padding:8px 10px; border-radius:8px; font-weight:600; }
    .btn-primary { background:#0369a1; color:white; }
    .btn-ghost { background:transparent; border:1px solid #cbd5e1; color:#0f172a; }

    /* Modal */
    .modal-backdrop { position:fixed; inset:0; background:rgba(2,6,23,0.45); display:none; align-items:center; justify-content:center; padding:20px; z-index:40; }
    .modal { background:white; border-radius:10px; max-width:820px; width:100%; padding:18px; box-shadow:0 10px 30px rgba(2,6,23,0.3); display:grid; grid-template-columns: 1fr 1fr; gap:12px; }
    .modal img { width:100%; height:240px; object-fit:cover; border-radius:8px; }
    .close { background:#ef4444; color:white; }

    /* Contact */
    footer { margin-top:20px; display:flex; gap:16px; flex-wrap:wrap; align-items:flex-start; }
    form { background:white; padding:12px; border-radius:10px; min-width:260px; box-shadow:0 6px 18px rgba(12,14,20,0.04); }
    label { display:block; font-size:13px; margin-bottom:6px; color:#334155; }
    input, textarea, select { width:100%; padding:8px; border-radius:8px; border:1px solid #e2e8f0; margin-bottom:10px; }
    .small { font-size:13px; color:#64748b; }

    @media (max-width:680px) {
      .modal { grid-template-columns: 1fr; }
      header { flex-direction:column; align-items:flex-start; gap:8px; }
    }
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <div class="logo">CS</div>
      <div>
        <h1>Car Shop</h1>
        <div class="small">Quality pre-owned & new vehicles</div>
      </div>
    </div>

    <div class="controls">
      <input id="search" type="search" placeholder="Search model, make, year..." aria-label="Search cars" />
      <div class="cart" title="Cart">
        🛒 <span id="cartCount">0</span>
      </div>
    </div>
  </header>

  <main>
    <section class="hero">
      <strong>Find your next ride</strong>
      <p class="small" style="margin-top:8px;">Browse featured cars below. Click "Details" to see more, or "Add to cart" to reserve.</p>
    </section>

    <section id="inventory" class="grid" aria-live="polite">
      <!-- Car card example; more cards follow -->
      <article class="card" data-make="Toyota" data-model="Corolla" data-year="2018" data-price="12000" data-type="sedan">
        <img src="https://images.unsplash.com/photo-1542367597-7a7b1a0b1b1b?auto=format&fit=crop&w=800&q=60" alt="2018 Toyota Corolla">
        <h3>2018 Toyota Corolla</h3>
        <div class="meta">Make: Toyota · Sedan · 45,000 mi</div>
        <div class="price">$12,000</div>
        <div class="actions">
          <button class="btn-ghost details">Details</button>
          <button class="btn-primary add">Add to cart</button>
        </div>
      </article>

      <article class="card" data-make="Honda" data-model="Civic" data-year="2020" data-price="15000" data-type="sedan">
        <img src="https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=800&q=60" alt="2020 Honda Civic">
        <h3>2020 Honda Civic</h3>
        <div class="meta">Make: Honda · Sedan · 30,000 mi</div>
        <div class="price">$15,000</div>
        <div class="actions">
          <button class="btn-ghost details">Details</button>
          <button class="btn-primary add">Add to cart</button>
        </div>
      </article>

      <article class="card" data-make="Ford" data-model="F-150" data-year="2019" data-price="28000" data-type="truck">
        <img src="https://images.unsplash.com/photo-1511919884226-fd3cad34687c?auto=format&fit=crop&w=800&q=60" alt="2019 Ford F-150">
        <h3>2019 Ford F-150</h3>
        <div class="meta">Make: Ford · Truck · 60,000 mi</div>
        <div class="price">$28,000</div>
        <div class="actions">
          <button class="btn-ghost details">Details</button>
          <button class="btn-primary add">Add to cart</button>
        </div>
      </article>

      <article class="card" data-make="Tesla" data-model="Model 3" data-year="2021" data-price="35000" data-type="electric">
        <img src="https://images.unsplash.com/photo-1518779578993-ec3579fee39f?auto=format&fit=crop&w=800&q=60" alt="2021 Tesla Model 3">
        <h3>2021 Tesla Model 3</h3>
        <div class="meta">Make: Tesla · Electric · 20,000 mi</div>
        <div class="price">$35,000</div>
        <div class="actions">
          <button class="btn-ghost details">Details</button>
          <button class="btn-primary add">Add to cart</button>
        </div>
      </article>

      <!-- Add more cards as needed -->
    </section>

    <!-- Modal for details -->
    <div id="modalBackdrop" class="modal-backdrop" role="dialog" aria-modal="true" aria-hidden="true">
      <div class="modal" role="document" aria-labelledby="modalTitle">
        <div>
          <img id="modalImg" src="" alt="Car image">
        </div>
        <div>
          <h2 id="modalTitle">Car title</h2>
          <p id="modalMeta" class="small">Make · Year · Type</p>
          <p id="modalDesc" style="margin-top:10px;">Full description and details about the vehicle go here. Condition, maintenance history, and extras.</p>
          <p style="margin-top:12px;"><strong id="modalPrice">$0</strong></p>
          <div style="display:flex; gap:8px; margin-top:10px;">
            <button id="modalAdd" class="btn-primary">Add to cart</button>
            <button id="modalClose" class="btn-ghost close">Close</button>
          </div>
        </div>
      </div>
    </div>

    <footer>
      <form id="contactForm" aria-label="Contact form">
        <h3>Contact us</h3>
        <label for="name">Name</label>
        <input id="name" required placeholder="Your name" />
        <label for="email">Email</label>
        <input id="email" type="email" required placeholder="you@example.com" />
        <label for="message">Message</label>
        <textarea id="message" rows="4" placeholder="I'm interested in the ..."></textarea>
        <button type="submit" class="btn-primary">Send</button>
      </form>

      <div style="min-width:260px; background:white; padding:12px; border-radius:10px; box-shadow:0 6px 18px rgba(12,14,20,.04);">
        <h3>Store info</h3>
        <p class="small">Open Mon–Sat · 9am–6pm</p>
        <p class="small">Phone: +234 800 000 0000</p>
        <p class="small">Address: 123 Motor Lane, Your City</p>
      </div>
    </footer>
  </main>

  <script>
    // Simple JS: search/filter, modal details, cart counter, form handler
    (function () {
      const search = document.getElementById('search');
      const inventory = document.getElementById('inventory');
      const cards = Array.from(inventory.querySelectorAll('.card'));
      const cartCountEl = document.getElementById('cartCount');
      let cartCount = 0;

      // Filtering by search input (searches make, model, year)
      search.addEventListener('input', () => {
        const q = search.value.trim().toLowerCase();
        cards.forEach(card => {
          const make = card.dataset.make.toLowerCase();
          const model = card.dataset.model.toLowerCase();
          const year = card.dataset.year.toLowerCase();
          const text = `${make} ${model} ${year}`;
          card.style.display = text.includes(q) ? '' : 'none';
        });
      });

      // Add to cart buttons
      inventory.addEventListener('click', (e) => {
        if (e.target.matches('button.add')) {
          cartCount++;
          cartCountEl.textContent = cartCount;
          e.target.textContent = 'Added ✓';
          e.target.disabled = true;
        }
        // Details button opens modal
        if (e.target.matches('button.details')) {
          openModalFromCard(e.target.closest('.card'));
        }
      });

      // Modal logic
      const backdrop = document.getElementById('modalBackdrop');
      const modalImg = document.getElementById('modalImg');
      const modalTitle = document.getElementById('modalTitle');
      const modalMeta = document.getElementById('modalMeta');
      const modalDesc = document.getElementById('modalDesc');
      const modalPrice = document.getElementById('modalPrice');
      const modalAdd = document.getElementById('modalAdd');
      const modalClose = document.getElementById('modalClose');

      function openModalFromCard(card) {
        const make = card.dataset.make;
        const model = card.dataset.model;
        const year = card.dataset.year;
        const price = Number(card.dataset.price);
        const img = card.querySelector('img').src;
        modalImg.src = img;
        modalImg.alt = `${year} ${make} ${model}`;
        modalTitle.textContent = `${year} ${make} ${model}`;
        modalMeta.textContent = `${make} · ${year} · ${card.dataset.type}`;
        modalDesc.textContent = `Well-maintained ${make} ${model} (${year}). Contact us to schedule a test drive or request more photos.`;
        modalPrice.textContent = `$${price.toLocaleString()}`;
        backdrop.style.display = 'flex';
        backdrop.setAttribute('aria-hidden', 'false');

        // Prepare modal add action
        modalAdd.onclick = () => {
          cartCount++;
          cartCountEl.textContent = cartCount;
          modalAdd.textContent = 'Added ✓';
          modalAdd.disabled = true;
          // Also disable corresponding card add button if present
          const cardAdd = card.querySelector('button.add');
          if (cardAdd) { cardAdd.textContent = 'Added ✓'; cardAdd.disabled = true; }
        };
      }

      function closeModal() {
        backdrop.style.display = 'none';
        backdrop.setAttribute('aria-hidden', 'true');
        modalAdd.disabled = false;
        modalAdd.textContent = 'Add to cart';
      }

      modalClose.addEventListener('click', closeModal);
      backdrop.addEventListener('click', (e) => {
        if (e.target === backdrop) closeModal();
      });
      document.addEventListener('keydown', (e) => {
        if (e.key === 'Escape' && backdrop.style.display === 'flex') closeModal();
      });

      // Contact form basic handler (no server - just feedback)
      const contactForm = document.getElementById('contactForm');
      contactForm.addEventListener('submit', (e) => {
        e.preventDefault();
        const name = document.getElementById('name').value.trim();
        const email = document.getElementById('email').value.trim();
        const message = document.getElementById('message').value.trim();
        if (!name || !email) {
          alert('Please fill name and email.');
          return;
        }
        // In a real app you'd send this to server; here we just show a message.
        alert('Thanks ' + name + '! We received your message and will contact you at ' + email + '.');
        contactForm.reset();
      });

      // Accessibility: focus trap could be added if needed
    })();
  </script>
</body>
</html>