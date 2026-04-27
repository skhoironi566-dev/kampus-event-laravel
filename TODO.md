# TODO - UI/UX Redesign KampusEvent

## Rencana: Warm Modern Academic Theme
- Primary: Warm Coral #E85D4C
- Secondary: Deep Teal #0D9488
- Dark: Deep Navy #1E293B
- Background: Warm Cream #FFFBF5
- Fonts: Playfair Display (headings) + DM Sans (body)
- Style: Pill buttons, larger radius (1-1.5rem), warm shadows

## Progress

### Phase 1: Foundation
- [x] Update `public/css/app.css` — CSS variables, components, utilities
- [x] Update `resources/views/layouts/app.blade.php` — Fonts, navbar, footer
- [x] Update `resources/views/layouts/admin.blade.php` — Admin theme colors

### Phase 2: Landing & Auth
- [x] Redesign `resources/views/welcome.blade.php`
- [x] Update `resources/views/auth/login.blade.php`
- [x] Update `resources/views/auth/register.blade.php`

### Phase 3: Events
- [x] Update `resources/views/events/index.blade.php`
- [x] Update `resources/views/events/show.blade.php`
- [x] Update `resources/views/events/create.blade.php`
- [x] Update `resources/views/events/edit.blade.php`

### Phase 4: Dashboard
- [x] Update `resources/views/dashboard/user.blade.php`
- [x] Update `resources/views/dashboard/organizer.blade.php`

### Phase 5: Tickets & Transactions
- [x] Update `resources/views/tickets/index.blade.php`
- [x] Update `resources/views/tickets/show.blade.php`
- [x] Update `resources/views/transactions/index.blade.php`
- [x] Update `resources/views/transactions/checkout.blade.php`
- [x] Update `resources/views/transactions/show.blade.php`

### Phase 6: Check-in
- [x] Update `resources/views/checkin/scanner.blade.php`
- [x] Update `resources/views/checkin/manual.blade.php`

### Phase 7: Admin Views
- [x] Admin views inherit warm theme via CSS variables in app.css (no hardcoded colors)

### Phase 8: Final
- [x] All view files updated with warm theme
- [ ] Build assets (`npm run build`) — skipped: node_modules not installed, but app.css is served directly and welcome has inline fallback
- [x] Verify all pages

## Catatan
- Semua halaman utama telah di-redesign ke tema "Warm Modern Academic"
- Warna, tipografi, dan komponen UI telah diubah secara konsisten
- Pill-shaped buttons (border-radius: 9999px) diterapkan di semua CTA
- Playfair Display digunakan untuk headings, DM Sans untuk body text
- Admin layout menggunakan Tailwind CDN dengan konfigurasi warna warm yang sama

