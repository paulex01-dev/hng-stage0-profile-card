# HNG Stage 0 - Profile Card Component

A simple, clean profile card that shows your information with a beautiful design. Built with HTML, CSS, and vanilla JavaScript.

## 📸 What It Looks Like

The profile card displays:

- Your profile picture (avatar)
- Your name
- A short bio about you
- Current time in Nigeria (updates every second)
- Social media links (Twitter, LinkedIn, GitHub, Portfolio)
- Things you like (Hobbies)
- Things you don't like (Dislikes)

## 🎯 Features

✅ **Clean Design** - Beautiful purple gradient background
✅ **Responsive** - Works on phones, tablets, and computers
✅ **Nigeria Time** - Shows current time in West Africa Time (WAT)
✅ **Live Updates** - Time updates every second
✅ **Social Links** - Connect to your social media
✅ **Accessible** - Easy to use for everyone
✅ **No Dependencies** - Just plain HTML, CSS, and JavaScript

## 📁 Files in This Project

```
hng-stage0-profile-card/
├── index.html      ← The main file (open this in your browser)
├── README.md       ← This file
└── .gitignore      ← Git configuration
```

**That's it! Just 3 files.** Everything you need is in `index.html`.

## 🚀 How to Use It

### Option 1: Open Directly (Easiest)

1. Find the `index.html` file
2. Double-click it
3. Your browser opens and you see the profile card
4. Done! ✅

### Option 2: Open in VS Code

1. Open VS Code
2. Go to File → Open Folder → Select this folder
3. Right-click on `index.html`
4. Click "Open with Live Server" (if you have the extension)
5. Your browser opens automatically

### Option 3: Use Terminal

```bash
# On Windows
start index.html

# On Mac
open index.html

# On Linux
xdg-open index.html
```

## ✏️ How to Customize It

### Change Your Name

Open `index.html` and find this line:

```html
<h1 data-testid="test-user-name">Alex Johnson</h1>
```

Replace `Alex Johnson` with your name.

### Change Your Bio

Find this line:

```html
<p data-testid="test-user-bio">
  Passionate full-stack developer with 5+ years of experience...
</p>
```

Replace the text with your own bio.

### Change Your Picture

Find this line:

```html
<img
  data-testid="test-user-avatar"
  src="https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?w=400&h=400&fit=crop"
  alt="Profile picture"
/>
```

Change the `src` URL to your picture URL. You can use:

- Images from [Unsplash](https://unsplash.com)
- Images from [Pexels](https://pexels.com)
- Your own image URL

### Change Your Social Media Links

Find the social links section:

```html
<a data-testid="test-user-social-twitter" href="https://twitter.com">...</a>
<a data-testid="test-user-social-linkedin" href="https://linkedin.com">...</a>
<a data-testid="test-user-social-github" href="https://github.com">...</a>
<a data-testid="test-user-social-portfolio" href="https://example.com">...</a>
```

Replace the URLs with your actual social media profiles:

- Twitter: `https://twitter.com/yourhandle`
- LinkedIn: `https://linkedin.com/in/yourprofile`
- GitHub: `https://github.com/yourprofile`
- Portfolio: `https://yourwebsite.com`

### Change Hobbies

Find this section:

```html
<ul data-testid="test-user-hobbies">
  <li>Coding side projects</li>
  <li>Writing technical blogs</li>
  <li>Contributing to open source</li>
  <li>Reading dev articles</li>
</ul>
```

Replace with your actual hobbies.

### Change Dislikes

Find this section:

```html
<ul data-testid="test-user-dislikes">
  <li>Broken documentation</li>
  <li>Inconsistent naming</li>
  <li>Unreadable code</li>
  <li>Endless meetings</li>
</ul>
```

Replace with things you don't like.

## 🧪 Testing It Out

### On Your Computer

1. Open `index.html` in your browser
2. Check these things:
   - ✅ Your name shows correctly
   - ✅ Your picture loads
   - ✅ Time updates every second at the bottom
   - ✅ Social links are clickable
   - ✅ Everything looks good

### On Your Phone

1. Get the file path: Right-click `index.html` → Copy path
2. Send it to your phone (or upload to a cloud service)
3. Open it in your phone's browser
4. Make sure it looks good on small screens

### Resize Your Browser

1. Open `index.html`
2. Make your browser window smaller
3. Watch how it adapts (this is called "responsive design")
4. It should look good at all sizes

## 🎨 Customizing Colors

The colors are controlled by CSS in the `<style>` section. Here are the main colors:

- **Purple gradient**: `#667eea` and `#764ba2`
- **Text color**: `#333`
- **Background**: white

To change them, find these lines in the CSS and change the color codes:

```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

Use [Color Picker](https://htmlcolorcodes.com) to find new colors!

## 🔧 What's Inside

### HTML (Structure)

The `<article>`, `<section>`, `<nav>` tags organize your content.

### CSS (Styling)

The `<style>` section makes it look beautiful.

### JavaScript (Functionality)

The `<script>` section makes the time update every second.

**All in ONE file** - No complicated setup!

## 📱 Responsive Design

The design works on:

- **Mobile** (phones) - Single column layout
- **Tablet** - Optimized spacing
- **Desktop** - Full width with better spacing

Try opening it on different devices!

## ⌨️ Keyboard Accessibility

- Use **Tab key** to move between links
- Use **Enter key** to click links
- Visual focus indicators show which link you're on
- Screen readers can read all the content

## ❓ Frequently Asked Questions

### Q: Can I add more social media links?

**A:** Yes! Copy one of the `<a>` tags and change the URL and icon.

### Q: Can I change the background color?

**A:** Yes! Find `background: linear-gradient(...)` and change it.

### Q: Can I add more hobbies?

**A:** Yes! Just add `<li>Your hobby</li>` inside the hobbies list.

### Q: Can I use a different timezone?

**A:** Yes! Find `'Africa/Lagos'` in the JavaScript and change it to any timezone.

### Q: Will it work on all browsers?

**A:** Yes! Works on Chrome, Firefox, Safari, Edge, and all modern browsers.

### Q: Do I need to install anything?

**A:** No! Just open `index.html` in your browser. That's it!

### Q: Can I share this with others?

**A:** Yes! Just send them the file or upload it to GitHub.

## 🌍 Timezone Information

The time shown is in **West Africa Time (WAT)** which is:

- **UTC + 1**
- Used in Nigeria, Ghana, and other West African countries
- Updates every second to show current time

To change to a different timezone, edit the JavaScript:

```javascript
timeZone: "Africa/Lagos"; // Change this
```

Available timezones:

- `'America/New_York'` - USA Eastern Time
- `'America/Los_Angeles'` - USA Pacific Time
- `'Europe/London'` - UK Time
- `'Asia/Tokyo'` - Japan Time
- Any standard timezone name

## 📝 Notes

- All code is **vanilla JavaScript** (no frameworks)
- No dependencies to install
- Works offline
- Very lightweight (~20KB)
- Fast loading
- SEO friendly

## ✨ What You Learned

By using this, you learned:
✅ HTML semantics
✅ CSS styling and responsive design
✅ Vanilla JavaScript
✅ DOM manipulation
✅ Accessibility best practices

## 🎓 Next Steps

1. ✅ Customize your profile
2. ✅ Test it on different devices
3. ✅ Share it with friends
4. ✅ Upload to GitHub (optional)
5. ✅ Deploy to Netlify (optional)

## 📞 Need Help?

1. Check the code comments in `index.html`
2. Read the MDN Web Docs: [MDN Web Docs](https://developer.mozilla.org)
3. Use Google to search for issues
4. Ask someone who knows coding

## 📄 License

MIT License - You can use this code for anything!

---

**Made with ❤️ for HNG Internship Stage 0**

**Last Updated:** October 2025

**Enjoy your profile card!** 🎉
