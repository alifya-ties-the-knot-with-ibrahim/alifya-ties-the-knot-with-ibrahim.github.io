# Floral Pastel Wedding Invitation Website

A responsive, lightweight single-page wedding website created with a **Blush Pink, Sage Green & Champagne Gold** floral pastel aesthetic. Inspired by elegant wedding cards, it features an ornate floral frame, couple crest, live countdown timer, blessing quote, event timeline cards, and Google Maps venue links.

---

## 🌸 Key Features Included

- **No Framework/Build Steps Needed**: Works out of the box — pure HTML, CSS, and modern JavaScript.
- **Easy 1-Place Customization**: All wedding information (names, dates, countdown target, functions, venues, map links, and blessing quotes) is organized in a single `WEDDING_DATA` config object at the top of the `<script>` tag.
- **Floral Pastel Palette**: Soft blush pinks, eucalyptus sage green, warm cream porcelain background, and champagne gold ornaments.
- **Live Countdown Timer**: Automatically counts down days, hours, minutes, and seconds to the main wedding ceremony.
- **Function / Event Cards**: Clearly displayed cards for each function with:
  - Event title & badge
  - Date & time
  - Venue name & address
  - **"Open in Google Maps"** button for 1-tap navigation on guests' mobile phones
  - Optional dress code guide
- **Blessing & Prayer Space**: Elegant Quranic verse or custom heartfelt blessings at the top and in a dedicated quote card.
- **Delicate Floating Petals**: Lightweight CSS drifting rose petals animation in the background.

---

## 🚀 How to Preview & Test Locally

1. Open Finder on your Mac and navigate to:
   `/Users/zohervohra/Downloads/wedding-invitation-website`
2. Double-click **`index.html`** to open it immediately in Safari, Chrome, or any browser.
3. Resize the window or use mobile view (Inspect -> Device mode) to preview how it looks on smartphones.

---

## ✏️ How to Modify Your Wedding Details

Open `index.html` in any text editor (VS Code, Cursor, TextEdit, etc.) and scroll to line ~320 to find `const WEDDING_DATA`:

```javascript
const WEDDING_DATA = {
  // 1. Monogram & Couple details
  monogram: "S & A",
  brideName: "Sakina",
  groomName: "Abbas",

  // 2. Top blessing & Family note
  arabicBlessing: "بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ",
  headerSubtitle: "In the Name of Allah, the Most Beneficent, the Most Merciful",
  familyGreeting: "Together with their beloved families<br>warmly invite you to celebrate the wedding of",

  // 3. Hero Date & Location
  mainDateText: "Sunday, 15th December 2026",
  weddingCity: "Mumbai, Maharashtra",

  // 4. Target Date for Countdown (Format: YYYY-MM-DDTHH:MM:SS)
  targetDate: "2026-12-15T18:00:00",

  // 5. Blessing Quote Card
  blessingQuote: "“And among His signs is that He created for you mates from among yourselves that you may find tranquility in them; and He placed between you affection and mercy.”",
  blessingSource: "— Surah Ar-Rum (30:21)",

  // 6. Functions / Events (Add, remove, or modify as many as you want!)
  events: [
    {
      badge: "Pre-Wedding",
      badgeTheme: "theme-sage", // Options: 'theme-sage', 'theme-gold', '' (blush)
      name: "Mehndi & Haldi Celebration",
      dateTime: "Friday, 13th December 2026 • 5:00 PM onwards",
      venueName: "The Royal Orchid Banquet Hall",
      venueAddress: "Juhu Tara Road, Juhu, Mumbai, Maharashtra 400049",
      dressCode: "Traditional Pastel or Floral Yellow & Green",
      mapsUrl: "https://maps.google.com" // Replace with your exact Google Maps link
    },
    ...
  ],

  // 7. Footer
  footerNote: "Your gracious presence and prayers will make this auspicious occasion truly memorable for both our families.",
  footerFamily: "The Vohra & Merchant Families"
};
```

---

## 🌐 How to Publish & Share for Free (In 2 Minutes)

Since this is a clean single-file site, you have several free zero-cost hosting options:

### Option 1: Netlify Drop (Easiest - Drag & Drop, No Terminal)
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop).
2. Drag and drop the `wedding-invitation-website` folder right onto the page.
3. Netlify will instantly give you a live URL (e.g. `sister-wedding.netlify.app`), ready to share on WhatsApp!

### Option 2: GitHub Pages
1. Push this folder to a GitHub repository.
2. Go to repository **Settings** -> **Pages**.
3. Under **Branch**, select `main` and root `/`, then click **Save**.
4. Your website is live at `https://<your-username>.github.io/<repo-name>/`.

### Option 3: Vercel
1. Run `npx vercel` in this folder or import the GitHub repo to [vercel.com](https://vercel.com).
# wedding-invitation
