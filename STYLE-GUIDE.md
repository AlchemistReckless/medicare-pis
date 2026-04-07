# MediCare PIS — Design Style Guide

> **ALL MEMBERS MUST FOLLOW THIS GUIDE STRICTLY.**  
> Open this file whenever you are coding your page.

---

## 📁 File Names (Do Not Change)

| File | Page | Assigned To |
|------|------|-------------|
| `index.html` | Landing Page | Member 1 |
| `admin-dashboard.html` | Admin Dashboard | Member 2 |
| `reports.html` | Reports & Analytics | Member 2 |
| `staff-dashboard.html` | Staff Dashboard | Member 3 |
| `appointments.html` | Appointments | Member 3 |
| `patient-registration.html` | Patient Registration | Member 4 |
| `consultation.html` | Consultation | Member 4 |
| `patient-records.html` | Patient Records | Member 5 |
| `patient-profile.html` | Patient Profile | Member 5 |
| `settings.html` | Settings | Member 1 |

---

## 🎨 Colors (Only These Are Allowed)

| Name | Hex Code | Tailwind Class | Use For |
|------|----------|----------------|---------|
| Primary Teal | `#0d9488` | `bg-primary` / `text-primary` | Buttons, active links, icons |
| Secondary Teal | `#14b8a6` | `bg-secondary` / `text-secondary` | Accents, badges |
| Dark Teal | `#0f766e` | `bg-dark` / `text-dark` | Hover states |
| Light Teal | `#f0fdfa` | `bg-light` | Card highlights, section backgrounds |
| Page Background | — | `bg-gray-50` | Page body |
| Cards | — | `bg-white` | All cards and panels |
| Heading Text | — | `text-gray-800` | All headings |
| Body Text | — | `text-gray-600` | Paragraphs, table cells |
| Muted Text | — | `text-gray-500` | Labels, placeholders |

---

## 📐 Spacing Rules

| Element | Class |
|---------|-------|
| Page padding | `p-8` |
| Card padding | `p-6` |
| Card border radius | `rounded-xl` |
| Card shadow | `shadow-sm` |
| Grid gap | `gap-6` |
| Form input spacing | `space-y-4` |

---

## 🔤 Typography

| Element | Class |
|---------|-------|
| Page title (h1) | `text-2xl font-bold text-gray-800` |
| Section header (h2) | `text-lg font-semibold text-gray-800` |
| Body text | `text-sm text-gray-600` |
| Labels | `text-sm font-medium text-gray-700` |
| Muted / hints | `text-xs text-gray-500` |

---

## 🧩 Reusable Components

### Stat Card
```html
<div class="bg-white rounded-xl shadow-sm p-6 border-l-4 border-primary">
    <div class="flex justify-between items-start">
        <div>
            <p class="text-gray-500 text-sm">Label</p>
            <h3 class="text-3xl font-bold text-gray-800 mt-1">123</h3>
            <p class="text-xs text-gray-500 mt-1">Sublabel</p>
        </div>
        <div class="w-12 h-12 bg-teal-100 rounded-lg flex items-center justify-center">
            <!-- SVG icon here (w-6 h-6 text-primary) -->
        </div>
    </div>
</div>
```

### Primary Button
```html
<button class="bg-primary text-white px-4 py-2 rounded-lg text-sm font-medium hover:bg-dark transition">
    Button Label
</button>
```

### Secondary / Outline Button
```html
<button class="border border-primary text-primary px-4 py-2 rounded-lg text-sm font-medium hover:bg-light transition">
    Button Label
</button>
```

### Form Input Field
```html
<div>
    <label class="block text-sm font-medium text-gray-700 mb-2">Field Label</label>
    <input type="text" placeholder="Placeholder"
        class="w-full border border-gray-300 rounded-lg px-4 py-3 text-sm focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent">
</div>
```

### Form Select / Dropdown
```html
<div>
    <label class="block text-sm font-medium text-gray-700 mb-2">Select Label</label>
    <select class="w-full border border-gray-300 rounded-lg px-4 py-3 text-sm focus:outline-none focus:ring-2 focus:ring-primary">
        <option>Option 1</option>
    </select>
</div>
```

### Data Table
```html
<div class="bg-white rounded-xl shadow-sm overflow-hidden">
    <table class="w-full">
        <thead class="bg-gray-50">
            <tr class="text-left text-gray-500 text-sm">
                <th class="px-6 py-4 font-medium">Column Header</th>
            </tr>
        </thead>
        <tbody class="divide-y divide-gray-100">
            <tr class="hover:bg-gray-50 transition">
                <td class="px-6 py-4 text-sm text-gray-600">Cell Data</td>
            </tr>
        </tbody>
    </table>
</div>
```

### Status Badge
```html
<!-- Green / Active -->
<span class="px-2 py-1 rounded-full text-xs font-medium bg-green-100 text-green-700">Active</span>

<!-- Yellow / Pending -->
<span class="px-2 py-1 rounded-full text-xs font-medium bg-yellow-100 text-yellow-700">Pending</span>

<!-- Red / Cancelled -->
<span class="px-2 py-1 rounded-full text-xs font-medium bg-red-100 text-red-700">Cancelled</span>

<!-- Blue / Info -->
<span class="px-2 py-1 rounded-full text-xs font-medium bg-blue-100 text-blue-700">Info</span>
```

---

## 🚫 Things You Must NOT Change

1. The `<head>` section (Tailwind CDN, Inter font, color config)
2. The `<aside>` sidebar block — copy it exactly from the template
3. File names — use exactly the names in the table above
4. Links in the sidebar `href` values

---

## ✅ What You CAN Change

1. The `<title>` tag — change it to your page name
2. The `active` class on the correct sidebar link for your page
3. Everything inside `<main>` — your page header and content
4. Text content inside components

---

## 🆘 Common Fixes

| Problem | Fix |
|---------|-----|
| Colors don't match | Find all `bg-` and `text-` classes. Replace with approved classes only. |
| Layout looks broken | Count all `<div>` opening tags and closing `</div>` tags — they must match. |
| Sidebar looks different | Copy the sidebar block fresh from `TEMPLATE-DO-NOT-EDIT.html`. |
| Links don't work | Use `href="pagename.html"` exactly. No spaces, no capital letters in filenames. |
| Buttons look different sizes | All buttons must have at minimum: `px-4 py-2 rounded-lg text-sm` |
